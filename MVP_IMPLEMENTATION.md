# MVP Implementation Guide - TienThinh Landing Backend

## Phần 1: Checklist Tổng Quan

### Bootstrap & Setup
- [ ] Bước 1: Bootstrap NestJS (main.ts config, HealthController)
- [ ] Bước 2: Prisma setup (schema, migrate, PrismaService)

### Authentication
- [ ] Bước 3: Auth (login, JWT, guards, seed admin)

### CRUD Operations
- [ ] Bước 4: Categories CRUD + translations
- [ ] Bước 5: Subcategories CRUD + translations
- [ ] Bước 6: Products CRUD + translations

### Media & Public API
- [ ] Bước 7: Uploads (Cloudinary signature)
- [ ] Bước 8: Public API (locale fallback, pagination)

### Polish & Testing
- [ ] Bước 9: Swagger + Error handling
- [ ] Bước 10: Testing (E2E smoke)

---

## Phần 2: Chi Tiết Từng Bước

### Bước 1: Bootstrap NestJS

#### Checklist
- [ ] Cài dependencies: `@nestjs/config`, `@nestjs/swagger`, `helmet`, `class-validator`, `class-transformer`
- [ ] Cấu hình `main.ts`: ValidationPipe, Helmet, CORS, Swagger
- [ ] Tạo `HealthController` với `GET /health`
- [ ] Tạo `.env.example` với tất cả keys

#### Lệnh Terminal
```bash
cd /Users/xuanhaj/Dev/TienThinhWeb/tien-thinh-landing-be
npm install @nestjs/config @nestjs/swagger helmet class-validator class-transformer
```

#### File Cần Tạo/Sửa

**1. `src/main.ts`**
```typescript
import { NestFactory } from '@nestjs/core';
import { ValidationPipe } from '@nestjs/common';
import { SwaggerModule, DocumentBuilder } from '@nestjs/swagger';
import helmet from 'helmet';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Security
  app.use(helmet());
  app.enableCors({
    origin: process.env.FRONTEND_URL || 'http://localhost:5173',
    credentials: true,
  });

  // Validation
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );

  // Swagger
  const config = new DocumentBuilder()
    .setTitle('TienThinh Landing API')
    .setVersion('1.0')
    .addBearerAuth()
    .build();
  const document = SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('docs', app, document);

  const port = process.env.PORT || 3000;
  await app.listen(port);
  console.log(`🚀 Application is running on: http://localhost:${port}`);
  console.log(`📚 Swagger docs: http://localhost:${port}/docs`);
}
bootstrap();
```

**2. `src/health.controller.ts`**
```typescript
import { Controller, Get } from '@nestjs/common';
import { ApiTags } from '@nestjs/swagger';

@ApiTags('health')
@Controller('health')
export class HealthController {
  @Get()
  check() {
    return {
      status: 'ok',
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
    };
  }
}
```

**3. `src/app.module.ts`** (sửa)
```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { HealthController } from './health.controller';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: '.env',
    }),
  ],
  controllers: [HealthController],
})
export class AppModule {}
```

**4. `.env.example`**
```env
# Database
DATABASE_URL="postgresql://postgres.qkmjrghbvrrwnktmbleh:[YOUR-PASSWORD]@aws-1-ap-northeast-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
DIRECT_URL="postgresql://postgres.qkmjrghbvrrwnktmbleh:[YOUR-PASSWORD]@aws-1-ap-northeast-1.pooler.supabase.com:5432/postgres"

# Auth
JWT_SECRET="change-me"
JWT_EXPIRES_IN="7d"
BCRYPT_SALT_ROUNDS=10

# Cloudinary
CLOUDINARY_CLOUD_NAME="xxx"
CLOUDINARY_API_KEY="xxx"
CLOUDINARY_API_SECRET="xxx"
CLOUDINARY_ROOT_FOLDER="tienthinh/products"

# App
PORT=3000
NODE_ENV=development
FRONTEND_URL="http://localhost:5173"
```

#### Kiểm Tra
```bash
npm run start:dev
# Truy cập: http://localhost:3000/health
# Kỳ vọng: { "status": "ok", "timestamp": "...", "uptime": ... }
```

---

### Bước 2: Prisma Setup

#### Checklist
- [ ] Cài Prisma: `prisma @prisma/client`
- [ ] Tạo `prisma/schema.prisma` với schema từ BACKEND_PLAN.md
- [ ] Tạo `PrismaModule` + `PrismaService`
- [ ] Chạy migrate: `npx prisma migrate dev -n init_schema`
- [ ] Thêm scripts npm: `prisma:generate`, `prisma:migrate`, `prisma:studio`

#### Lệnh Terminal
```bash
npm install prisma @prisma/client
npm install -D @types/node ts-node
npx prisma init
```

#### File Cần Tạo/Sửa

**1. `prisma/schema.prisma`** (copy từ BACKEND_PLAN.md section 4)
```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")
  directUrl = env("DIRECT_URL")
}

model Admin {
  id        String   @id @default(cuid())
  username  String   @unique
  email     String   @unique
  password  String
  fullName  String
  role      String   @default("admin")
  active    Boolean  @default(true)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Category {
  id            String        @id @default(cuid())
  slug          String        @unique
  order         Int           @default(0)
  active        Boolean       @default(true)
  deletedAt     DateTime?
  createdAt     DateTime      @default(now())
  updatedAt     DateTime      @updatedAt

  translations  CategoryTranslation[]
  subcategories Subcategory[]
  products      Product[]

  @@index([active])
  @@index([deletedAt])
}

model CategoryTranslation {
  id          String   @id @default(cuid())
  categoryId  String
  category    Category @relation(fields: [categoryId], references: [id], onDelete: Cascade)
  locale      String
  name        String
  description String?

  @@unique([categoryId, locale])
  @@index([locale])
}

model Subcategory {
  id            String       @id @default(cuid())
  categoryId    String
  category      Category     @relation(fields: [categoryId], references: [id], onDelete: Cascade)
  slug          String
  order         Int          @default(0)
  active        Boolean      @default(true)
  deletedAt     DateTime?
  createdAt     DateTime     @default(now())
  updatedAt     DateTime     @updatedAt

  translations  SubcategoryTranslation[]
  products      Product[]

  @@unique([slug, categoryId])
  @@index([categoryId])
  @@index([active])
  @@index([deletedAt])
}

model SubcategoryTranslation {
  id            String      @id @default(cuid())
  subcategoryId String
  subcategory   Subcategory @relation(fields: [subcategoryId], references: [id], onDelete: Cascade)
  locale        String
  name          String
  description   String?

  @@unique([subcategoryId, locale])
  @@index([locale])
}

model Product {
  id               String       @id @default(cuid())
  slug             String       @unique
  categoryId       String
  category         Category     @relation(fields: [categoryId], references: [id], onDelete: Cascade)
  subcategoryId    String?
  subcategory      Subcategory? @relation(fields: [subcategoryId], references: [id], onDelete: SetNull)

  brandName        String?

  mainImage        String
  images           String[]     @default([])

  active           Boolean      @default(true)
  featured         Boolean      @default(false)
  publishedAt      DateTime?
  metaTitle        String?
  metaDescription  String?
  ogImage          String?

  specifications   Json?
  features         String[]     @default([])
  extraAttributes  Json?

  deletedAt        DateTime?

  createdAt        DateTime     @default(now())
  updatedAt        DateTime     @updatedAt

  translations     ProductTranslation[]

  @@index([categoryId])
  @@index([subcategoryId])
  @@index([active])
  @@index([featured])
  @@index([deletedAt])
}

model ProductTranslation {
  id               String   @id @default(cuid())
  productId        String
  product          Product  @relation(fields: [productId], references: [id], onDelete: Cascade)
  locale           String
  name             String
  shortDescription String?  @db.Text
  description      String?  @db.Text

  @@unique([productId, locale])
  @@index([locale])
}
```

**2. `src/infra/prisma/prisma.service.ts`**
```typescript
import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() {
    await this.$connect();
  }

  async onModuleDestroy() {
    await this.$disconnect();
  }
}
```

**3. `src/infra/prisma/prisma.module.ts`**
```typescript
import { Module, Global } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Global()
@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class PrismaModule {}
```

**4. `src/app.module.ts`** (cập nhật)
```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { PrismaModule } from './infra/prisma/prisma.module';
import { HealthController } from './health.controller';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: '.env',
    }),
    PrismaModule,
  ],
  controllers: [HealthController],
})
export class AppModule {}
```

**5. `package.json`** (thêm scripts)
```json
{
  "scripts": {
    "prisma:generate": "prisma generate",
    "prisma:migrate": "prisma migrate dev",
    "prisma:studio": "prisma studio",
    "prisma:seed": "ts-node prisma/seed.ts"
  },
  "prisma": {
    "seed": "ts-node prisma/seed.ts"
  }
}
```

#### Lệnh Migrate
```bash
# Đảm bảo .env đã có DATABASE_URL và DIRECT_URL
npx prisma migrate dev -n init_schema
npx prisma generate
```

#### Kiểm Tra
```bash
npx prisma studio
# Mở browser: http://localhost:5555
# Kiểm tra schema đã tạo đúng tables
```

---

### Bước 3: Auth (Login, JWT, Guards, Seed Admin)

#### Checklist
- [ ] Cài dependencies: `@nestjs/passport`, `@nestjs/jwt`, `passport`, `passport-jwt`, `bcrypt`
- [ ] Tạo `AuthModule`, `AuthService`, `AuthController`
- [ ] Tạo JWT Strategy
- [ ] Tạo JWT Guard
- [ ] Tạo seed admin script
- [ ] Chạy seed: `npx prisma db seed`

#### Lệnh Terminal
```bash
npm install @nestjs/passport @nestjs/jwt passport passport-jwt bcrypt
npm install -D @types/passport-jwt @types/bcrypt
```

#### File Cần Tạo

**1. `src/modules/auth/dto/login.dto.ts`**
```typescript
import { ApiProperty } from '@nestjs/swagger';
import { IsString, MinLength } from 'class-validator';

export class LoginDto {
  @ApiProperty()
  @IsString()
  username: string;

  @ApiProperty()
  @IsString()
  @MinLength(6)
  password: string;
}
```

**2. `src/modules/auth/dto/change-password.dto.ts`**
```typescript
import { ApiProperty } from '@nestjs/swagger';
import { IsString, MinLength } from 'class-validator';

export class ChangePasswordDto {
  @ApiProperty()
  @IsString()
  @MinLength(6)
  currentPassword: string;

  @ApiProperty()
  @IsString()
  @MinLength(6)
  newPassword: string;
}
```

**3. `src/modules/auth/auth.service.ts`**
```typescript
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import { ConfigService } from '@nestjs/config';
import * as bcrypt from 'bcrypt';
import { PrismaService } from '../../infra/prisma/prisma.service';
import { LoginDto } from './dto/login.dto';
import { ChangePasswordDto } from './dto/change-password.dto';

@Injectable()
export class AuthService {
  constructor(
    private prisma: PrismaService,
    private jwtService: JwtService,
    private config: ConfigService,
  ) {}

  async login(dto: LoginDto) {
    const admin = await this.prisma.admin.findUnique({
      where: { username: dto.username },
    });

    if (!admin || !admin.active) {
      throw new UnauthorizedException('Invalid credentials');
    }

    const isValid = await bcrypt.compare(dto.password, admin.password);
    if (!isValid) {
      throw new UnauthorizedException('Invalid credentials');
    }

    const payload = { sub: admin.id, username: admin.username, role: admin.role };
    return {
      access_token: this.jwtService.sign(payload),
      admin: {
        id: admin.id,
        username: admin.username,
        email: admin.email,
        fullName: admin.fullName,
      },
    };
  }

  async me(adminId: string) {
    const admin = await this.prisma.admin.findUnique({
      where: { id: adminId },
      select: { id: true, username: true, email: true, fullName: true, role: true },
    });

    if (!admin || !admin.active) {
      throw new UnauthorizedException('Admin not found');
    }

    return admin;
  }

  async changePassword(adminId: string, dto: ChangePasswordDto) {
    const admin = await this.prisma.admin.findUnique({
      where: { id: adminId },
    });

    if (!admin) {
      throw new UnauthorizedException('Admin not found');
    }

    const isValid = await bcrypt.compare(dto.currentPassword, admin.password);
    if (!isValid) {
      throw new UnauthorizedException('Current password is incorrect');
    }

    const saltRounds = this.config.get<number>('BCRYPT_SALT_ROUNDS', 10);
    const hashedPassword = await bcrypt.hash(dto.newPassword, saltRounds);

    await this.prisma.admin.update({
      where: { id: adminId },
      data: { password: hashedPassword },
    });

    return { message: 'Password changed successfully' };
  }
}
```

**4. `src/modules/auth/jwt.strategy.ts`**
```typescript
import { Injectable } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(private config: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: config.get<string>('JWT_SECRET'),
    });
  }

  async validate(payload: any) {
    return { id: payload.sub, username: payload.username, role: payload.role };
  }
}
```

**5. `src/modules/auth/jwt-auth.guard.ts`**
```typescript
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

**6. `src/modules/auth/auth.controller.ts`**
```typescript
import { Controller, Post, Get, Put, Body, UseGuards, Request } from '@nestjs/common';
import { ApiTags, ApiOperation, ApiBearerAuth } from '@nestjs/swagger';
import { AuthService } from './auth.service';
import { LoginDto } from './dto/login.dto';
import { ChangePasswordDto } from './dto/change-password.dto';
import { JwtAuthGuard } from './jwt-auth.guard';

@ApiTags('auth')
@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  @Post('login')
  @ApiOperation({ summary: 'Login admin' })
  async login(@Body() dto: LoginDto) {
    return this.authService.login(dto);
  }

  @Get('me')
  @UseGuards(JwtAuthGuard)
  @ApiBearerAuth()
  @ApiOperation({ summary: 'Get current admin' })
  async me(@Request() req) {
    return this.authService.me(req.user.id);
  }

  @Put('change-password')
  @UseGuards(JwtAuthGuard)
  @ApiBearerAuth()
  @ApiOperation({ summary: 'Change password' })
  async changePassword(@Request() req, @Body() dto: ChangePasswordDto) {
    return this.authService.changePassword(req.user.id, dto);
  }
}
```

**7. `src/modules/auth/auth.module.ts`**
```typescript
import { Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';
import { PassportModule } from '@nestjs/passport';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { AuthService } from './auth.service';
import { AuthController } from './auth.controller';
import { JwtStrategy } from './jwt.strategy';

@Module({
  imports: [
    PassportModule,
    JwtModule.registerAsync({
      imports: [ConfigModule],
      useFactory: async (config: ConfigService) => ({
        secret: config.get<string>('JWT_SECRET'),
        signOptions: {
          expiresIn: config.get<string>('JWT_EXPIRES_IN', '7d'),
        },
      }),
      inject: [ConfigService],
    }),
  ],
  providers: [AuthService, JwtStrategy],
  controllers: [AuthController],
  exports: [AuthService],
})
export class AuthModule {}
```

**8. `prisma/seed.ts`**
```typescript
import { PrismaClient } from '@prisma/client';
import * as bcrypt from 'bcrypt';

const prisma = new PrismaClient();

async function main() {
  const saltRounds = parseInt(process.env.BCRYPT_SALT_ROUNDS || '10');
  const hashedPassword = await bcrypt.hash('admin123', saltRounds);

  await prisma.admin.upsert({
    where: { username: 'admin' },
    update: {},
    create: {
      username: 'admin',
      email: 'admin@tienthinh.com',
      password: hashedPassword,
      fullName: 'Admin User',
      role: 'admin',
      active: true,
    },
  });

  console.log('✅ Admin seeded: username=admin, password=admin123');
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

**9. `src/app.module.ts`** (cập nhật)
```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { PrismaModule } from './infra/prisma/prisma.module';
import { AuthModule } from './modules/auth/auth.module';
import { HealthController } from './health.controller';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: '.env',
    }),
    PrismaModule,
    AuthModule,
  ],
  controllers: [HealthController],
})
export class AppModule {}
```

#### Lệnh Seed
```bash
npx prisma db seed
```

#### Kiểm Tra
```bash
# Test login
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}'

# Kỳ vọng: { "access_token": "...", "admin": {...} }
```

---

### Bước 4: Categories CRUD + Translations

#### Checklist
- [ ] Tạo `CategoriesModule`, `CategoriesService`, `CategoriesController`
- [ ] Tạo DTOs: `CreateCategoryDto`, `UpdateCategoryDto`, `CategoryTranslationDto`, `UpsertCategoryTranslationDto`
- [ ] Implement CRUD: create, update, delete (soft), list, get by id
- [ ] Implement translations: create, upsert
- [ ] Public routes: GET `/categories`, GET `/categories/:id`
- [ ] Admin routes: POST/PUT/DELETE `/admin/categories`, POST/PUT `/admin/categories/:id/translations`

#### File Cần Tạo

**1. `src/modules/categories/dto/category-translation.dto.ts`**
```typescript
import { ApiProperty } from '@nestjs/swagger';
import { IsEnum, IsString, IsOptional } from 'class-validator';

export enum Locale {
  VI = 'vi',
  EN = 'en',
  ZH = 'zh',
  KO = 'ko',
  JA = 'ja',
}

export class CategoryTranslationDto {
  @ApiProperty({ enum: Locale })
  @IsEnum(Locale)
  locale: Locale;

  @ApiProperty()
  @IsString()
  name: string;

  @ApiProperty({ required: false })
  @IsOptional()
  @IsString()
  description?: string;
}
```

**2. `src/modules/categories/dto/create-category.dto.ts`**
```typescript
import { ApiProperty } from '@nestjs/swagger';
import { IsString, IsArray, ValidateNested, IsOptional, IsBoolean, IsNumber, ArrayMinSize } from 'class-validator';
import { Type } from 'class-transformer';
import { CategoryTranslationDto, Locale } from './category-translation.dto';

export class CreateCategoryDto {
  @ApiProperty()
  @IsString()
  slug: string;

  @ApiProperty({ required: false, default: 0 })
  @IsOptional()
  @IsNumber()
  order?: number;

  @ApiProperty({ required: false, default: true })
  @IsOptional()
  @IsBoolean()
  active?: boolean;

  @ApiProperty({ type: [CategoryTranslationDto] })
  @IsArray()
  @ValidateNested({ each: true })
  @Type(() => CategoryTranslationDto)
  @ArrayMinSize(1)
  translations: CategoryTranslationDto[];
}
```

**3. `src/modules/categories/dto/update-category.dto.ts`**
```typescript
import { PartialType } from '@nestjs/swagger';
import { CreateCategoryDto } from './create-category.dto';

export class UpdateCategoryDto extends PartialType(CreateCategoryDto) {}
```

**4. `src/modules/categories/dto/upsert-category-translation.dto.ts`**
```typescript
import { ApiProperty } from '@nestjs/swagger';
import { IsString, IsOptional } from 'class-validator';

export class UpsertCategoryTranslationDto {
  @ApiProperty()
  @IsString()
  name: string;

  @ApiProperty({ required: false })
  @IsOptional()
  @IsString()
  description?: string;
}
```

**5. `src/modules/categories/categories.service.ts`**
```typescript
import { Injectable, NotFoundException, BadRequestException } from '@nestjs/common';
import { PrismaService } from '../../infra/prisma/prisma.service';
import { CreateCategoryDto } from './dto/create-category.dto';
import { UpdateCategoryDto } from './dto/update-category.dto';
import { UpsertCategoryTranslationDto } from './dto/upsert-category-translation.dto';
import { Locale } from './dto/category-translation.dto';

@Injectable()
export class CategoriesService {
  constructor(private prisma: PrismaService) {}

  async create(dto: CreateCategoryDto) {
    // Validate must have 'vi' translation
    const hasVi = dto.translations.some((t) => t.locale === Locale.VI);
    if (!hasVi) {
      throw new BadRequestException('Translation with locale "vi" is required');
    }

    const locales = [Locale.VI, Locale.EN, Locale.ZH, Locale.KO, Locale.JA];
    const requested = new Map(dto.translations.map((t) => [t.locale, t]));

    return this.prisma.$transaction(async (tx) => {
      const category = await tx.category.create({
        data: {
          slug: dto.slug,
          order: dto.order ?? 0,
          active: dto.active ?? true,
        },
      });

      // Upsert all locales
      for (const locale of locales) {
        const translation = requested.get(locale);
        await tx.categoryTranslation.upsert({
          where: {
            categoryId_locale: {
              categoryId: category.id,
              locale,
            },
          },
          update: translation ? { name: translation.name, description: translation.description } : {},
          create: translation
            ? {
                categoryId: category.id,
                locale,
                name: translation.name,
                description: translation.description,
              }
            : {
                categoryId: category.id,
                locale,
                name: '',
              },
        });
      }

      return this.findById(category.id, Locale.VI);
    });
  }

  async findAll(locale: Locale = Locale.VI) {
    return this.prisma.category.findMany({
      where: {
        active: true,
        deletedAt: null,
      },
      include: {
        translations: {
          where: { locale },
        },
      },
      orderBy: { order: 'asc' },
    });
  }

  async findById(id: string, locale: Locale = Locale.VI) {
    const category = await this.prisma.category.findFirst({
      where: {
        id,
        active: true,
        deletedAt: null,
      },
      include: {
        translations: {
          where: { locale: { in: [locale, Locale.VI] } },
        },
      },
    });

    if (!category) {
      throw new NotFoundException('Category not found');
    }

    return category;
  }

  async update(id: string, dto: UpdateCategoryDto) {
    const category = await this.prisma.category.findUnique({
      where: { id },
    });

    if (!category || category.deletedAt) {
      throw new NotFoundException('Category not found');
    }

    if (dto.translations) {
      const hasVi = dto.translations.some((t) => t.locale === Locale.VI);
      if (!hasVi) {
        throw new BadRequestException('Translation with locale "vi" is required');
      }
    }

    return this.prisma.$transaction(async (tx) => {
      const updated = await tx.category.update({
        where: { id },
        data: {
          slug: dto.slug,
          order: dto.order,
          active: dto.active,
        },
      });

      if (dto.translations) {
        const requested = new Map(dto.translations.map((t) => [t.locale, t]));
        const locales = [Locale.VI, Locale.EN, Locale.ZH, Locale.KO, Locale.JA];

        for (const locale of locales) {
          const translation = requested.get(locale);
          await tx.categoryTranslation.upsert({
            where: {
              categoryId_locale: {
                categoryId: id,
                locale,
              },
            },
            update: translation ? { name: translation.name, description: translation.description } : {},
            create: translation
              ? {
                  categoryId: id,
                  locale,
                  name: translation.name,
                  description: translation.description,
                }
              : {
                  categoryId: id,
                  locale,
                  name: '',
                },
          });
        }
      }

      return this.findById(updated.id, Locale.VI);
    });
  }

  async delete(id: string) {
    const category = await this.prisma.category.findUnique({
      where: { id },
    });

    if (!category || category.deletedAt) {
      throw new NotFoundException('Category not found');
    }

    await this.prisma.category.update({
      where: { id },
      data: { deletedAt: new Date() },
    });

    return { message: 'Category deleted successfully' };
  }

  async upsertTranslation(id: string, locale: Locale, dto: UpsertCategoryTranslationDto) {
    const category = await this.prisma.category.findUnique({
      where: { id },
    });

    if (!category || category.deletedAt) {
      throw new NotFoundException('Category not found');
    }

    await this.prisma.categoryTranslation.upsert({
      where: {
        categoryId_locale: {
          categoryId: id,
          locale,
        },
      },
      update: {
        name: dto.name,
        description: dto.description,
      },
      create: {
        categoryId: id,
        locale,
        name: dto.name,
        description: dto.description,
      },
    });

    return this.findById(id, locale);
  }
}
```

**6. `src/modules/categories/categories.controller.ts`**
```typescript
import { Controller, Get, Post, Put, Delete, Body, Param, Query, UseGuards } from '@nestjs/common';
import { ApiTags, ApiOperation, ApiBearerAuth, ApiQuery } from '@nestjs/swagger';
import { CategoriesService } from './categories.service';
import { CreateCategoryDto } from './dto/create-category.dto';
import { UpdateCategoryDto } from './dto/update-category.dto';
import { UpsertCategoryTranslationDto } from './dto/upsert-category-translation.dto';
import { Locale } from './dto/category-translation.dto';
import { JwtAuthGuard } from '../auth/jwt-auth.guard';

@ApiTags('categories')
@Controller('categories')
export class CategoriesController {
  constructor(private readonly categoriesService: CategoriesService) {}

  @Get()
  @ApiOperation({ summary: 'Get all categories (public)' })
  @ApiQuery({ name: 'locale', enum: Locale, required: false, default: Locale.VI })
  async findAll(@Query('locale') locale?: Locale) {
    return this.categoriesService.findAll(locale || Locale.VI);
  }

  @Get(':id')
  @ApiOperation({ summary: 'Get category by id (public)' })
  @ApiQuery({ name: 'locale', enum: Locale, required: false, default: Locale.VI })
  async findById(@Param('id') id: string, @Query('locale') locale?: Locale) {
    return this.categoriesService.findById(id, locale || Locale.VI);
  }

  @Post()
  @UseGuards(JwtAuthGuard)
  @ApiBearerAuth()
  @ApiOperation({ summary: 'Create category (admin)' })
  async create(@Body() dto: CreateCategoryDto) {
    return this.categoriesService.create(dto);
  }

  @Put(':id')
  @UseGuards(JwtAuthGuard)
  @ApiBearerAuth()
  @ApiOperation({ summary: 'Update category (admin)' })
  async update(@Param('id') id: string, @Body() dto: UpdateCategoryDto) {
    return this.categoriesService.update(id, dto);
  }

  @Delete(':id')
  @UseGuards(JwtAuthGuard)
  @ApiBearerAuth()
  @ApiOperation({ summary: 'Delete category (soft delete, admin)' })
  async delete(@Param('id') id: string) {
    return this.categoriesService.delete(id);
  }
}

@ApiTags('admin')
@Controller('admin/categories')
@UseGuards(JwtAuthGuard)
@ApiBearerAuth()
export class AdminCategoriesController {
  constructor(private readonly categoriesService: CategoriesService) {}

  @Post(':id/translations')
  @ApiOperation({ summary: 'Add translation (admin)' })
  async addTranslation(
    @Param('id') id: string,
    @Body() body: { locale: Locale; translation: UpsertCategoryTranslationDto },
  ) {
    return this.categoriesService.upsertTranslation(id, body.locale, body.translation);
  }

  @Put(':id/translations/:locale')
  @ApiOperation({ summary: 'Upsert translation (admin)' })
  async upsertTranslation(
    @Param('id') id: string,
    @Param('locale') locale: Locale,
    @Body() dto: UpsertCategoryTranslationDto,
  ) {
    return this.categoriesService.upsertTranslation(id, locale, dto);
  }
}
```

**7. `src/modules/categories/categories.module.ts`**
```typescript
import { Module } from '@nestjs/common';
import { CategoriesService } from './categories.service';
import { CategoriesController, AdminCategoriesController } from './categories.controller';

@Module({
  controllers: [CategoriesController, AdminCategoriesController],
  providers: [CategoriesService],
  exports: [CategoriesService],
})
export class CategoriesModule {}
```

**8. `src/app.module.ts`** (cập nhật)
```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { PrismaModule } from './infra/prisma/prisma.module';
import { AuthModule } from './modules/auth/auth.module';
import { CategoriesModule } from './modules/categories/categories.module';
import { HealthController } from './health.controller';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: '.env',
    }),
    PrismaModule,
    AuthModule,
    CategoriesModule,
  ],
  controllers: [HealthController],
})
export class AppModule {}
```

#### Kiểm Tra
```bash
# Public: Get all categories
curl http://localhost:3000/categories?locale=vi

# Admin: Create category (cần token từ login)
curl -X POST http://localhost:3000/admin/categories \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "slug": "khăn",
    "order": 1,
    "translations": [
      {"locale": "vi", "name": "Khăn", "description": "Sản phẩm khăn"}
    ]
  }'
```

---

### Bước 5: Subcategories CRUD + Translations

#### Checklist
- [ ] Tạo `SubcategoriesModule`, `SubcategoriesService`, `SubcategoriesController`
- [ ] Tạo DTOs tương tự Categories
- [ ] Implement CRUD tương tự Categories
- [ ] Filter theo `categoryId`

#### File Cần Tạo
(Tương tự Categories, thay `Category` → `Subcategory`, thêm filter `categoryId`)

**Lưu ý**: Cấu trúc tương tự Bước 4, chỉ cần:
- Copy `categories` → `subcategories`
- Thêm `categoryId` vào DTOs và service
- Filter `categoryId` trong `findAll`

---

### Bước 6: Products CRUD + Translations

#### Checklist
- [ ] Tạo `ProductsModule`, `ProductsService`, `ProductsController`
- [ ] Tạo DTOs: `CreateProductDto`, `ProductTranslationDto`
- [ ] Implement CRUD với media (mainImage, images)
- [ ] Filter: categoryId, subcategoryId, featured, locale
- [ ] Public routes: GET `/products`, GET `/products/:id`, GET `/products/slug/:slug`

#### File Cần Tạo
(Tương tự Categories, nhưng phức tạp hơn với media và filters)

---

### Bước 7: Uploads (Cloudinary Signature)

#### Checklist
- [ ] Cài `cloudinary`, `multer` (nếu cần)
- [ ] Tạo `UploadsModule`, `UploadsService`, `UploadsController`
- [ ] Endpoint: `POST /admin/uploads/signature` trả về signature để FE upload

#### File Cần Tạo

**1. `src/modules/uploads/uploads.service.ts`**
```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import * as cloudinary from 'cloudinary';

@Injectable()
export class UploadsService {
  constructor(private config: ConfigService) {
    cloudinary.v2.config({
      cloud_name: this.config.get<string>('CLOUDINARY_CLOUD_NAME'),
      api_key: this.config.get<string>('CLOUDINARY_API_KEY'),
      api_secret: this.config.get<string>('CLOUDINARY_API_SECRET'),
    });
  }

  getSignature() {
    const timestamp = Math.round(new Date().getTime() / 1000);
    const folder = `${this.config.get<string>('CLOUDINARY_ROOT_FOLDER')}/${this.config.get<string>('NODE_ENV', 'development')}`;
    
    const signature = cloudinary.v2.utils.api_sign_request(
      {
        timestamp,
        folder,
      },
      this.config.get<string>('CLOUDINARY_API_SECRET'),
    );

    return {
      signature,
      timestamp,
      cloudName: this.config.get<string>('CLOUDINARY_CLOUD_NAME'),
      apiKey: this.config.get<string>('CLOUDINARY_API_KEY'),
      folder,
    };
  }
}
```

**2. `src/modules/uploads/uploads.controller.ts`**
```typescript
import { Controller, Post, UseGuards } from '@nestjs/common';
import { ApiTags, ApiOperation, ApiBearerAuth } from '@nestjs/swagger';
import { UploadsService } from './uploads.service';
import { JwtAuthGuard } from '../auth/jwt-auth.guard';

@ApiTags('uploads')
@Controller('admin/uploads')
@UseGuards(JwtAuthGuard)
@ApiBearerAuth()
export class UploadsController {
  constructor(private readonly uploadsService: UploadsService) {}

  @Post('signature')
  @ApiOperation({ summary: 'Get Cloudinary signature for client upload' })
  getSignature() {
    return this.uploadsService.getSignature();
  }
}
```

---

### Bước 8: Public API (Locale Fallback, Pagination)

#### Checklist
- [ ] Thêm pagination vào tất cả public GET routes
- [ ] Implement locale fallback (vi nếu thiếu)
- [ ] Format response: `{ data, meta: { total, page, limit } }`

#### Code Mẫu (Pagination Helper)
```typescript
// src/common/dto/pagination.dto.ts
export class PaginationDto {
  @IsOptional()
  @IsNumber()
  @Min(1)
  page?: number = 1;

  @IsOptional()
  @IsNumber()
  @Min(1)
  @Max(100)
  limit?: number = 20;
}
```

---

### Bước 9: Swagger + Error Handling

#### Checklist
- [ ] Thêm `@ApiTags`, `@ApiProperty` cho tất cả DTOs
- [ ] Tạo Global Exception Filter
- [ ] Format error response chuẩn

#### File Cần Tạo

**1. `src/common/filters/http-exception.filter.ts`**
```typescript
import { ExceptionFilter, Catch, ArgumentsHost, HttpException } from '@nestjs/common';
import { Request, Response } from 'express';

@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();
    const status = exception.getStatus();

    response.status(status).json({
      statusCode: status,
      timestamp: new Date().toISOString(),
      path: request.url,
      message: exception.message,
    });
  }
}
```

**2. `src/main.ts`** (cập nhật)
```typescript
import { HttpExceptionFilter } from './common/filters/http-exception.filter';
// ...
app.useGlobalFilters(new HttpExceptionFilter());
```

---

### Bước 10: Testing (E2E Smoke)

#### Checklist
- [ ] Tạo E2E test: login → create category
- [ ] Tạo E2E test: public GET categories/products

#### File Cần Tạo

**1. `test/auth.e2e-spec.ts`**
```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { INestApplication } from '@nestjs/common';
import * as request from 'supertest';
import { AppModule } from '../src/app.module';

describe('Auth (e2e)', () => {
  let app: INestApplication;
  let accessToken: string;

  beforeAll(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    await app.init();
  });

  it('/auth/login (POST)', () => {
    return request(app.getHttpServer())
      .post('/auth/login')
      .send({ username: 'admin', password: 'admin123' })
      .expect(200)
      .expect((res) => {
        expect(res.body).toHaveProperty('access_token');
        accessToken = res.body.access_token;
      });
  });

  it('/auth/me (GET)', () => {
    return request(app.getHttpServer())
      .get('/auth/me')
      .set('Authorization', `Bearer ${accessToken}`)
      .expect(200);
  });
});
```

---

## Ghi Chú

- Mỗi bước nên commit riêng để dễ rollback
- Test từng bước trước khi chuyển sang bước tiếp theo
- Swagger docs tại `/docs` để test API
- Seed admin: `username=admin`, `password=admin123` (dev only)

