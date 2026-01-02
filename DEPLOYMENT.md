# دليل النشر على Railway

## 📋 المتطلبات الأساسية

1. حساب على [Railway](https://railway.app)
2. حساب GitHub (لربط المستودع)
3. قاعدة بيانات PostgreSQL (يمكن إنشاؤها على Railway)

## 🚀 خطوات النشر

### 1. إعداد قاعدة البيانات

1. سجل الدخول إلى [Railway Dashboard](https://railway.app/dashboard)
2. اضغط على "New Project"
3. اختر "Provision PostgreSQL"
4. بعد إنشاء قاعدة البيانات، اضغط على PostgreSQL service
5. اضغط على "Variables" tab
6. انسخ قيمة `DATABASE_URL`

### 2. إعداد المشروع على Railway

1. في Railway Dashboard، اضغط على "New Project"
2. اختر "Deploy from GitHub repo"
3. اختر المستودع الخاص بك
4. Railway سيقوم ببناء المشروع تلقائياً

### 3. إعداد متغيرات البيئة

في Railway Dashboard، اضغط على المشروع ثم "Variables" وأضف:

```env
DATABASE_URL=postgresql://user:password@host:port/database
NEXTAUTH_URL=https://your-domain.com
NEXTAUTH_SECRET=your-secret-key-here
NODE_ENV=production
```

**ملاحظة مهمة:**
- `NEXTAUTH_SECRET`: يمكنك إنشاؤه باستخدام:
  ```bash
  openssl rand -base64 32
  ```
- `NEXTAUTH_URL`: يجب أن يكون رابط الدومين الخاص بك (بعد ربط الدومين)

### 4. ربط قاعدة البيانات

1. في Railway Dashboard، اضغط على PostgreSQL service
2. اضغط على "Connect" tab
3. انسخ `DATABASE_URL` وأضفه إلى متغيرات البيئة في المشروع الرئيسي

### 5. تشغيل Migrations

بعد النشر الأول، ستحتاج لتشغيل migrations:

1. في Railway Dashboard، اضغط على المشروع
2. اضغط على "Deployments"
3. اضغط على آخر deployment
4. اضغط على "View Logs"
5. أو يمكنك استخدام Railway CLI:

```bash
railway run npx prisma migrate deploy
```

### 6. ربط الدومين

1. في Railway Dashboard، اضغط على المشروع
2. اضغط على "Settings"
3. في قسم "Domains"، اضغط على "Generate Domain" أو أضف دومين مخصص
4. إذا أضفت دومين مخصص:
   - أضف CNAME record في DNS provider يشير إلى Railway domain
   - Railway سيقوم بإعداد SSL تلقائياً

### 7. إعدادات DNS للدومين المخصص

إذا كان لديك دومين مخصص (مثل `example.com`):

1. في DNS provider الخاص بك، أضف:
   - Type: `CNAME`
   - Name: `@` أو `www`
   - Value: Railway domain (مثل `your-app.up.railway.app`)

2. Railway سيقوم بإعداد SSL تلقائياً بعد ربط الدومين

## 🔧 إعدادات إضافية

### Health Check

Railway يقوم بفحص الصحة تلقائياً على `/` endpoint

### Environment Variables

تأكد من إضافة جميع متغيرات البيئة المطلوبة في Railway Dashboard

### Database Migrations

بعد أي تغيير في Prisma schema:

```bash
# محلياً
npx prisma migrate dev --name migration-name

# على Railway (بعد push الكود)
railway run npx prisma migrate deploy
```

## 📊 Monitoring

- Railway يوفر logs مباشرة في Dashboard
- يمكنك مراقبة الأداء والاستخدام في "Metrics" tab

## 🔄 التحديثات

عند push أي تغييرات إلى GitHub:
- Railway سيقوم ببناء ونشر التحديثات تلقائياً
- تأكد من أن جميع migrations تم تشغيلها

## ⚠️ ملاحظات مهمة

1. **النسخ الاحتياطي**: قم بإعداد نسخ احتياطية دورية لقاعدة البيانات
2. **الأمان**: لا تشارك `NEXTAUTH_SECRET` أو `DATABASE_URL` علناً
3. **الأداء**: Railway يوفر خطة مجانية محدودة، فكر في الترقية للاستخدام الكبير
4. **SSL**: Railway يوفر SSL تلقائياً لجميع الدومينات

## 🆘 حل المشاكل

### المشروع لا يعمل

1. تحقق من Logs في Railway Dashboard
2. تأكد من أن جميع Environment Variables موجودة
3. تأكد من أن قاعدة البيانات متصلة

### Database Connection Error

1. تحقق من `DATABASE_URL` في Environment Variables
2. تأكد من أن PostgreSQL service يعمل
3. تحقق من أن migrations تم تشغيلها

### Build Failed

1. تحقق من Logs في Railway Dashboard
2. تأكد من أن جميع dependencies موجودة في `package.json`
3. تأكد من أن `next.config.js` صحيح

## 📞 الدعم

للمزيد من المساعدة:
- [Railway Documentation](https://docs.railway.app)
- [Railway Discord](https://discord.gg/railway)

