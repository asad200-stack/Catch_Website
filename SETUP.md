# دليل الإعداد والتشغيل

## 📋 المتطلبات الأساسية

- Node.js 18 أو أحدث
- PostgreSQL Database
- npm أو yarn

## 🚀 خطوات الإعداد

### 1. تثبيت الحزم

```bash
npm install
```

### 2. إعداد قاعدة البيانات

1. أنشئ قاعدة بيانات PostgreSQL جديدة
2. أنشئ ملف `.env` في المجلد الرئيسي:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/catchweb"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret-key-here"
NODE_ENV="development"
```

**ملاحظة:** لإنشاء `NEXTAUTH_SECRET`:
```bash
openssl rand -base64 32
```

### 3. إعداد Prisma

```bash
# توليد Prisma Client
npm run db:generate

# إنشاء الجداول في قاعدة البيانات
npm run db:push

# أو استخدام migrations
npm run db:migrate
```

### 4. إنشاء مستخدم إداري

```bash
npm run create-admin
```

أو يدوياً من خلال Prisma Studio:
```bash
npm run db:studio
```

### 5. تشغيل المشروع

```bash
# وضع التطوير
npm run dev

# وضع الإنتاج
npm run build
npm start
```

## 🔐 إنشاء مستخدم إداري يدوياً

يمكنك إنشاء مستخدم إداري من خلال:

1. استخدام Prisma Studio:
```bash
npm run db:studio
```

2. أو استخدام SQL مباشرة:
```sql
INSERT INTO "User" (id, email, name, password, role, "createdAt", "updatedAt")
VALUES (
  'clx...', -- generate cuid
  'admin@example.com',
  'Admin User',
  '$2a$10$...', -- bcrypt hash of password
  'ADMIN',
  NOW(),
  NOW()
);
```

## 📁 بنية المشروع

```
├── app/                    # Next.js App Router
│   ├── (auth)/            # صفحات المصادقة
│   ├── (dashboard)/       # لوحة التحكم
│   ├── api/               # API Routes
│   ├── [slug]/            # صفحات ديناميكية
│   └── layout.tsx         # Layout الرئيسي
├── components/            # المكونات
│   ├── ui/                # مكونات UI أساسية
│   └── dashboard/         # مكونات لوحة التحكم
├── lib/                   # Utilities
│   ├── auth.ts            # إعدادات NextAuth
│   ├── prisma.ts          # Prisma Client
│   └── validations.ts     # Zod Schemas
├── prisma/                # Prisma
│   └── schema.prisma      # Database Schema
└── public/                # الملفات الثابتة
```

## 🎨 المميزات

- ✅ Next.js 14 مع App Router
- ✅ TypeScript
- ✅ Tailwind CSS
- ✅ Prisma ORM
- ✅ NextAuth.js
- ✅ نظام صلاحيات (Admin/Staff/User)
- ✅ لوحة تحكم كاملة
- ✅ إدارة الصفحات
- ✅ إدارة المنتجات
- ✅ إدارة الطلبات
- ✅ إدارة المستخدمين
- ✅ SEO محسّن
- ✅ Responsive Design
- ✅ Dark Mode

## 🔧 الأوامر المتاحة

```bash
# التطوير
npm run dev              # تشغيل في وضع التطوير

# البناء
npm run build            # بناء المشروع
npm start                # تشغيل في وضع الإنتاج

# قاعدة البيانات
npm run db:generate      # توليد Prisma Client
npm run db:push          # دفع Schema إلى قاعدة البيانات
npm run db:migrate       # إنشاء migration جديد
npm run db:studio        # فتح Prisma Studio

# الأدوات
npm run lint             # فحص الكود
npm run create-admin     # إنشاء مستخدم إداري
```

## 🌐 النشر على Railway

راجع ملف `DEPLOYMENT.md` للحصول على دليل شامل للنشر على Railway.

## 📝 ملاحظات

- تأكد من أن جميع متغيرات البيئة موجودة في `.env`
- قم بإنشاء مستخدم إداري قبل البدء
- في الإنتاج، استخدم `npm run db:migrate` بدلاً من `db:push`

## 🆘 حل المشاكل

### خطأ في الاتصال بقاعدة البيانات

- تأكد من أن PostgreSQL يعمل
- تحقق من `DATABASE_URL` في `.env`
- تأكد من أن قاعدة البيانات موجودة

### خطأ في Prisma

```bash
# إعادة توليد Prisma Client
npm run db:generate

# إعادة دفع Schema
npm run db:push
```

### خطأ في البناء

```bash
# حذف node_modules وإعادة التثبيت
rm -rf node_modules package-lock.json
npm install
```

## 📞 الدعم

للمزيد من المساعدة، راجع:
- [Next.js Documentation](https://nextjs.org/docs)
- [Prisma Documentation](https://www.prisma.io/docs)
- [Railway Documentation](https://docs.railway.app)

