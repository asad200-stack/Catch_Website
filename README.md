# Catch Web - موقع ويب متكامل

موقع ويب احترافي متكامل مبني على Next.js 14 مع لوحة تحكم كاملة ونظام صلاحيات متقدم.

## 🚀 المميزات الرئيسية

### التقنيات المستخدمة
- ✅ **Next.js 14** مع App Router و Server Components
- ✅ **TypeScript** للكود الآمن والموثوق
- ✅ **Tailwind CSS** للتصميم الحديث والمرن
- ✅ **PostgreSQL** + **Prisma ORM** لقاعدة بيانات قوية
- ✅ **NextAuth.js** لنظام مصادقة آمن
- ✅ **React Hook Form** + **Zod** للتحقق من البيانات

### الوظائف الأساسية
- ✅ **لوحة تحكم كاملة** (Admin Dashboard) سهلة الاستخدام
- ✅ **نظام صلاحيات متعدد المستويات** (Admin / Staff / User)
- ✅ **إدارة الصفحات** (CMS) - إنشاء وتعديل وحذف الصفحات
- ✅ **إدارة المنتجات** - نظام منتجات كامل
- ✅ **إدارة الطلبات** - تتبع وإدارة الطلبات
- ✅ **إدارة المستخدمين** - عرض وإدارة المستخدمين
- ✅ **صفحات ديناميكية** - صفحات قابلة للتخصيص بالكامل

### الأداء والتحسينات
- ✅ **SEO محسّن** - Meta tags, Sitemap, Robots.txt
- ✅ **Responsive Design** - يعمل على جميع الأجهزة
- ✅ **Dark Mode** - دعم الوضع الداكن
- ✅ **أداء عالي** - محسّن للسرعة والأداء
- ✅ **أمان متقدم** - تشفير كلمات المرور وحماية من الهجمات

### النشر والاستضافة
- ✅ **جاهز للنشر على Railway** - إعدادات كاملة
- ✅ **Docker Support** - Dockerfile جاهز
- ✅ **Environment Variables** - إدارة آمنة للمتغيرات

## 📋 المتطلبات

- **Node.js** 18 أو أحدث
- **PostgreSQL** Database
- **npm** أو **yarn**
- **Railway Account** (للنشر)

## 🛠️ التثبيت والإعداد

### 1. تثبيت الحزم

```bash
npm install
```

### 2. إعداد قاعدة البيانات

أنشئ ملف `.env` في المجلد الرئيسي:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/catchweb"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret-key-here"
NODE_ENV="development"
```

**لإنشاء NEXTAUTH_SECRET:**
```bash
openssl rand -base64 32
```

### 3. إعداد Prisma

```bash
# توليد Prisma Client
npm run db:generate

# إنشاء الجداول في قاعدة البيانات
npm run db:push
```

### 4. إنشاء مستخدم إداري

```bash
npm run create-admin
```

### 5. تشغيل المشروع

```bash
# وضع التطوير
npm run dev

# بناء المشروع
npm run build

# تشغيل في وضع الإنتاج
npm start
```

## 📁 بنية المشروع

```
├── app/                    # Next.js App Router
│   ├── (auth)/            # صفحات المصادقة
│   │   └── auth/          # تسجيل الدخول والتسجيل
│   ├── (dashboard)/       # لوحة التحكم
│   │   └── dashboard/     # صفحات لوحة التحكم
│   ├── api/               # API Routes
│   │   ├── auth/          # NextAuth endpoints
│   │   ├── pages/         # API للصفحات
│   │   ├── products/      # API للمنتجات
│   │   └── orders/        # API للطلبات
│   ├── [slug]/            # صفحات ديناميكية
│   └── layout.tsx         # Layout الرئيسي
├── components/            # المكونات
│   ├── ui/                # مكونات UI أساسية
│   └── dashboard/         # مكونات لوحة التحكم
├── lib/                   # Utilities و Helpers
│   ├── auth.ts            # إعدادات NextAuth
│   ├── prisma.ts          # Prisma Client
│   ├── validations.ts     # Zod Schemas
│   └── utils.ts           # Utility Functions
├── prisma/                # Prisma
│   └── schema.prisma      # Database Schema
├── scripts/               # Scripts مساعدة
│   └── create-admin.ts    # إنشاء مستخدم إداري
├── public/                # الملفات الثابتة
├── railway.json           # إعدادات Railway
├── Dockerfile             # Docker configuration
└── middleware.ts          # Next.js Middleware
```

## 🚢 النشر على Railway

راجع ملف **[DEPLOYMENT.md](./DEPLOYMENT.md)** للحصول على دليل شامل ومفصل للنشر على Railway.

### خطوات سريعة:

1. اربط مستودع GitHub مع Railway
2. أنشئ PostgreSQL Database على Railway
3. أضف Environment Variables في Railway Dashboard
4. Railway سيقوم بالبناء والنشر تلقائياً
5. ربط الدومين وإعداد SSL

## 📚 التوثيق

- **[SETUP.md](./SETUP.md)** - دليل الإعداد والتشغيل المفصل
- **[DEPLOYMENT.md](./DEPLOYMENT.md)** - دليل النشر على Railway

## 🔐 نظام الصلاحيات

- **ADMIN**: صلاحيات كاملة (إدارة كل شيء)
- **STAFF**: صلاحيات محدودة (إدارة المحتوى والطلبات)
- **USER**: مستخدم عادي (عرض فقط)

## 🎨 المميزات الإضافية

- نظام إشعارات (Toast notifications)
- واجهة مستخدم عصرية وسهلة
- دعم اللغة العربية (RTL)
- تحسينات SEO كاملة
- Sitemap تلقائي
- Robots.txt

## 🛠️ الأوامر المتاحة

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

## 📝 ملاحظات مهمة

- تأكد من إعداد جميع متغيرات البيئة قبل التشغيل
- قم بإنشاء مستخدم إداري قبل البدء
- في الإنتاج، استخدم `db:migrate` بدلاً من `db:push`
- Railway يوفر SSL تلقائياً لجميع الدومينات

## 🆘 حل المشاكل

راجع ملف **[SETUP.md](./SETUP.md)** لقسم "حل المشاكل".

## 📞 الدعم

للمزيد من المساعدة:
- [Next.js Documentation](https://nextjs.org/docs)
- [Prisma Documentation](https://www.prisma.io/docs)
- [Railway Documentation](https://docs.railway.app)

## 📝 الرخصة

هذا المشروع خاص ومملوك للعميل.

---

**تم التطوير بواسطة:** Catch Web Team  
**الإصدار:** 1.0.0

