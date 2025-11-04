## TienThinh Landing Backend Plan (NestJS + Prisma + Supabase + Cloudinary)

### 1) Mục tiêu
- API quản trị: tạo/sửa/xoá mềm Category, Subcategory, Product.
- Hỗ trợ 5 ngôn ngữ: vi (mặc định), en, zh, ko, ja với cơ chế translations tách bảng.
- Media: Cloudinary; mỗi product bắt buộc `mainImage` + mảng `images` (mở rộng sau).
- Không dùng giá/tồn kho (landing giới thiệu sản phẩm).
- Auth: 1 role admin với JWT.

---

### 2) Tech stack
- NestJS (TypeScript)
- Prisma ORM
- PostgreSQL (Supabase)
- JWT + bcrypt + Passport
- Class-validator, Class-transformer
- Swagger (OpenAPI)
- Cloudinary SDK
- Helmet, CORS, Rate limiting

---

### 3) Biến môi trường (.env)
```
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
```

---

### 4) Prisma schema (đa ngôn ngữ + soft delete + brandName)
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
  category    Category @relation(fields: [categoryId], references: [id])
  locale      String   // "vi" | "en" | "zh" | "ko" | "ja"
  name        String
  description String?

  @@unique([categoryId, locale])
  @@index([locale])
}

model Subcategory {
  id            String       @id @default(cuid())
  categoryId    String
  category      Category     @relation(fields: [categoryId], references: [id])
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
  subcategory   Subcategory @relation(fields: [subcategoryId], references: [id])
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
  category         Category     @relation(fields: [categoryId], references: [id])
  subcategoryId    String?
  subcategory      Subcategory? @relation(fields: [subcategoryId], references: [id])

  brandName        String?

  // Media (Cloudinary URLs)
  mainImage        String
  images           String[]     @default([])

  // Hiển thị & SEO
  active           Boolean      @default(true)
  featured         Boolean      @default(false)
  publishedAt      DateTime?
  metaTitle        String?
  metaDescription  String?
  ogImage          String?

  // Linh hoạt
  specifications   Json?
  features         String[]     @default([])
  extraAttributes  Json?

  // Soft delete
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
  product          Product  @relation(fields: [productId], references: [id])
  locale           String   // "vi" | "en" | "zh" | "ko" | "ja"
  name             String
  shortDescription String?  @db.Text
  description      String?  @db.Text

  @@unique([productId, locale])
  @@index([locale])
}
```

Ghi chú:
- Soft delete: dùng `deletedAt`; API public luôn lọc `active = true AND deletedAt IS NULL`.
- i18n: translation tách bảng; bắt buộc `vi` khi tạo, auto-stub các locale còn lại.

---

### 5) API design

Auth
- POST `/auth/login` — trả JWT
- GET `/auth/me`
- PUT `/auth/change-password`

Category
- GET `/categories?locale=xx` — public
- GET `/categories/:id?locale=xx` — public
- POST `/admin/categories` — tạo + translations
- PUT `/admin/categories/:id` — cập nhật
- DELETE `/admin/categories/:id` — soft delete
- POST `/admin/categories/:id/translations` — thêm 1 locale
- PUT `/admin/categories/:id/translations/:locale` — upsert 1 locale

Subcategory (tương tự Category)
- GET `/subcategories?categoryId=...&locale=xx`
- Các route admin tương tự + translations

Product
- GET `/products?categoryId=...&subcategoryId=...&featured=...&locale=xx`
- GET `/products/:id?locale=xx` hoặc `/products/slug/:slug?locale=xx`
- POST `/admin/products` — tạo + translations
- PUT `/admin/products/:id` — cập nhật
- DELETE `/admin/products/:id` — soft delete
- POST `/admin/products/:id/translations`
- PUT `/admin/products/:id/translations/:locale`

Media
- POST `/admin/uploads/image` — upload Cloudinary, trả URL; hoặc ký/preset và client upload trực tiếp.

---

### 6) DTOs (class-validator) — trích đoạn

CreateCategoryDto
```ts
class CategoryTranslationDto {
  locale: 'vi' | 'en' | 'zh' | 'ko' | 'ja';
  name: string;
  description?: string;
}

class CreateCategoryDto {
  slug: string;
  order?: number;
  active?: boolean;
  translations: CategoryTranslationDto[]; // bắt buộc chứa 'vi'
}
```

UpsertCategoryTranslationDto
```ts
class UpsertCategoryTranslationDto {
  name: string;
  description?: string;
}
```

CreateProductDto
```ts
class ProductTranslationDto {
  locale: 'vi' | 'en' | 'zh' | 'ko' | 'ja';
  name: string;
  shortDescription?: string;
  description?: string;
}

class CreateProductDto {
  slug: string;
  categoryId: string;
  subcategoryId?: string;
  brandName?: string;

  mainImage: string; // Cloudinary URL
  images: string[];

  active?: boolean;
  featured?: boolean;
  metaTitle?: string;
  metaDescription?: string;
  ogImage?: string;

  specifications?: Record<string, unknown>;
  features?: string[];
  extraAttributes?: Record<string, unknown>;

  translations: ProductTranslationDto[]; // bắt buộc chứa 'vi'
}
```

---

### 7) Service patterns (Prisma upsert translations)

Tạo Product + auto-stub translations:
```ts
await prisma.$transaction(async (tx) => {
  const product = await tx.product.create({ data: { /* fields */ } });

  const locales = ['vi', 'en', 'zh', 'ko', 'ja'];
  const requested = new Map(dto.translations.map(t => [t.locale, t]));
  for (const lc of locales) {
    const t = requested.get(lc);
    await tx.productTranslation.upsert({
      where: { productId_locale: { productId: product.id, locale: lc } },
      update: t ? { ...t } : {},
      create: t ? { productId: product.id, ...t } : { productId: product.id, locale: lc, name: '' }
    });
  }
});
```

Lấy product theo locale có fallback `vi` (ý tưởng):
```ts
const product = await prisma.product.findFirst({
  where: { slug, deletedAt: null, active: true },
  include: { translations: { where: { locale: { in: [requestedLocale, 'vi'] } } } }
});
```

---

### 8) Bảo mật & hạ tầng
- Global ValidationPipe: whitelist, forbidNonWhitelisted, transform.
- AuthGuard(JWT) cho `/admin/**`.
- RolesGuard (để sẵn tương lai).
- Helmet, CORS theo domain FE.
- Rate limit cho route write.

---

### 9) Ảnh/Cloudinary
- Upload qua endpoint server hoặc client upload preset.
- Lưu URL vào `mainImage`/`images`.
- Quy ước folder theo env: `${CLOUDINARY_ROOT_FOLDER}/${NODE_ENV}`.

---

### 10) Pagination/Filtering chuẩn
- Query: `?page=1&limit=20&categoryId=...&subcategoryId=...&featured=true&locale=en&search=...`
- Response: `{ data, meta: { total, page, limit } }`.

---

### 11) Roadmap triển khai (14 ngày)
1-2: Bootstrap Nest, Prisma, .env, Cloudinary module; schema + migrations
3-4: Auth (login, guards), Admin module
5-7: Category/Subcategory CRUD + translations endpoints + Swagger
8-10: Product CRUD + translations + upload media API
11: Public endpoints (locale + fallback), pagination/filtering, soft delete
12: Validation, error format, rate limit, CORS, Helmet
13: Swagger hoàn chỉnh, e2e test tối thiểu cho CRUD
14: Deploy (Render/Fly/EC2) + DB Supabase; cấu hình ENV

---

### 12) Quy tắc i18n vận hành
- Tạo bản ghi: bắt buộc `vi`; tự sinh stub `en/zh/ko/ja`.
- Admin UI: tab "Translations", upsert theo locale.
- Public: `?locale=xx`, fallback `vi` nếu thiếu.

---

### 13) Best Practices & Improvements (Cần bổ sung)

#### 13.1) ENV & Secrets Management
- ✅ Tạo `.env.example` với tất cả keys (không có giá trị thật).
- ✅ Không commit `.env` (đã có trong `.gitignore`).
- ⚠️ Di chuyển token Postman/GitHub trong `~/.cursor/mcp.json` ra ENV hoặc secret manager nếu repo shared.

#### 13.2) Bootstrap Chuẩn (Bước 1)
- ✅ `main.ts`: Bật `ValidationPipe` với `whitelist`, `forbidNonWhitelisted`, `transform`.
- ✅ `main.ts`: Bật `Helmet` (security headers).
- ✅ `main.ts`: Cấu hình `CORS` theo domain FE.
- ✅ `main.ts`: Setup Swagger tại `/docs`.
- ✅ Tạo `HealthController` với `GET /health` để smoke test.

#### 13.3) Auth Improvements
- ✅ **Seed Admin**: Tạo script `prisma/seed.ts` để tạo admin mẫu ban đầu.
  - Username: `admin`, Password: `admin123` (dev only).
  - Hash password bằng `bcrypt` với `BCRYPT_SALT_ROUNDS`.
  - Thêm vào `package.json`: `"prisma": { "seed": "ts-node prisma/seed.ts" }`.
  - Chạy: `npx prisma db seed` (sau migrate).
- ✅ Swagger: Cấu hình Bearer Auth toàn cục cho nhóm `/admin/**`.

#### 13.4) Prisma Improvements
- ✅ Tạo `PrismaModule` + `PrismaService` (singleton) để inject vào các module.
- ✅ `PrismaService` extends `PrismaClient`, implement `OnModuleInit` để auto-connect.
- ✅ Thêm scripts npm:
  - `prisma:generate`: `prisma generate`
  - `prisma:migrate`: `prisma migrate dev`
  - `prisma:studio`: `prisma studio`
- ✅ Tạo `prisma/README.md` ngắn về migrate/generate workflow.

#### 13.5) Upload Strategy (Quyết định sớm)
- ✅ **Client Signed Upload** (Khuyến nghị):
  - Endpoint: `POST /admin/uploads/signature` trả về:
    ```json
    {
      "signature": "...",
      "timestamp": 1234567890,
      "cloudName": "xxx",
      "apiKey": "xxx",
      "folder": "tienthinh/products/dev"
    }
    ```
  - FE upload trực tiếp lên Cloudinary với signature này.
  - FE gửi URL về BE để lưu vào DB.
  - **Ưu điểm**: Nhanh, giảm tải BE, tốt cho mobile.
- ❌ **Server Upload** (Không dùng):
  - FE gửi file → BE nhận → BE upload lên Cloudinary → BE lưu URL.
  - **Nhược điểm**: Tốn băng thông BE, chậm hơn khi file lớn.

#### 13.6) Error Handling
- ✅ Tạo Global Exception Filter để format lỗi thống nhất:
  ```json
  {
    "statusCode": 400,
    "message": "Validation failed",
    "error": "Bad Request",
    "timestamp": "2024-01-01T00:00:00.000Z",
    "path": "/admin/categories"
  }
  ```

#### 13.7) Testing
- ✅ **E2E Smoke Test** (tối thiểu):
  - Test login → gọi 1 route admin (POST `/admin/categories`).
  - Test public: GET `/categories` và `/products`.
- ✅ **Unit Test** (tối thiểu):
  - Test service logic upsert translations (transaction pattern).

#### 13.8) CI/CD
- ✅ Tạo GitHub Actions workflow:
  - Jobs: `install` → `prisma generate` → `build` → `lint` → `e2e smoke`.
  - ⚠️ Không chạy migrate against prod DB.

#### 13.9) Documentation
- ✅ Swagger: Thêm `@ApiTags`, `@ApiProperty` cho tất cả DTOs quan trọng.
- ✅ `README.md`: Hướng dẫn:
  - Cách chạy dev (`npm run start:dev`).
  - Biến ENV tối thiểu (reference `.env.example`).
  - Lệnh Prisma (`prisma:generate`, `prisma:migrate`, `prisma:studio`).
  - Cách deploy (Render/Fly/EC2).

#### 13.10) Response Format Chuẩn
- ✅ Pagination response:
  ```json
  {
    "data": [...],
    "meta": {
      "total": 100,
      "page": 1,
      "limit": 20,
      "totalPages": 5
    }
  }
  ```

#### 13.11) Health Check
- ✅ `GET /health` trả về:
  ```json
  {
    "status": "ok",
    "timestamp": "2024-01-01T00:00:00.000Z",
    "uptime": 12345
  }
  ```

---

### 14) Notes
- **Seed Admin**: Chỉ dùng trong dev/staging. Production nên tạo admin bằng migration hoặc script riêng, không commit password vào code.
- **Upload**: Client signed upload là best practice cho Cloudinary, giảm tải BE và nhanh hơn.
- **Testing**: Tối thiểu E2E smoke test cho login + 1 route admin, và unit test cho logic upsert translations.


