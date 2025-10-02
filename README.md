
# Kodla Fullstack Project 🚀

این پکیج شامل دو بخش است:
- Frontend (Next.js + Tailwind + Framer Motion)
- Backend (Strapi CMS با دیتای نمونه)

## مراحل دیپلوی

### 1. آپلود روی GitHub
- یک Repository جدید در GitHub بساز (مثلاً kodla).
- فایل‌های این زیپ رو Extract کن و آپلود کن.

### 2. دیپلوی Frontend (Vercel)
- وارد [Vercel](https://vercel.com) شو و با GitHub لاگین کن.
- New Project → ریپوی kodla → پوشه frontend رو Deploy کن.

### 3. دیپلوی Backend (Render)
- وارد [Render](https://render.com) شو و با GitHub لاگین کن.
- New → Web Service → ریپوی kodla → پوشه backend رو Deploy کن.
- تنظیمات:
  - Build Command: yarn install && yarn build
  - Start Command: yarn start
  - Port: 1337

### 4. ورود به پنل مدیریت
- بعد از دیپلوی بک‌اند:
  https://your-backend.onrender.com/admin
- کاربر ادمین بساز و وارد شو.

### 5. تست سایت
- بعد از دیپلوی فرانت:
  https://your-frontend.vercel.app
- صفحات آماده و دیتای نمونه قابل مشاهده است.
