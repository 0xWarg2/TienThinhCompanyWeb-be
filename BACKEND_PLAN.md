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
- Admin UI: tab “Translations”, upsert theo locale.
- Public: `?locale=xx`, fallback `vi` nếu thiếu.


