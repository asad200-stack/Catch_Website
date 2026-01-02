# دليل البدء السريع - Catch Web

## 🚀 البدء السريع (5 دقائق)

### 1. تثبيت الحزم
```bash
npm install
```

### 2. إعداد قاعدة البيانات

أنشئ ملف `.env`:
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
npm run db:generate
npm run db:push
```

### 4. إنشاء مستخدم إداري
```bash
npm run create-admin
```

### 5. تشغيل المشروع
```bash
npm run dev
```

افتح [http://localhost:3000](http://localhost:3000)

---

## 📚 الملفات المهمة

- **README.md** - دليل شامل للمشروع
- **SETUP.md** - دليل الإعداد المفصل
- **DEPLOYMENT.md** - دليل النشر على Railway
- **PROJECT_SUMMARY.md** - ملخص المشروع

## 🔑 معلومات الدخول

بعد إنشاء المستخدم الإداري، يمكنك تسجيل الدخول باستخدام:
- البريد الإلكتروني الذي أدخلته
- كلمة المرور التي أدخلتها

## 🎯 الخطوات التالية

1. سجل الدخول إلى لوحة التحكم
2. ابدأ بإنشاء صفحات جديدة
3. أضف منتجات إذا لزم الأمر
4. راجع الإحصائيات في الصفحة الرئيسية

## 🚢 النشر على Railway

راجع ملف **DEPLOYMENT.md** للحصول على دليل مفصل.

---

**جاهز للاستخدام! 🎉**

