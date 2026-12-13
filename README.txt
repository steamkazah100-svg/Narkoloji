НАРКОЛОГИЯ — Сборка мобильного приложения

В архиве:
- index.html — полная игра (один самодостаточный файл)
- manifest.json — манифест для установки как мобильное приложение (PWA)

Способ 1 (быстрый, без программирования — на Android и iPhone):
1. Загрузите папку с index.html и manifest.json на любой бесплатный хостинг (например, Netlify Drop или GitHub Pages).
2. Откройте ссылку на телефоне в Chrome (Android) или Safari (iPhone).
3. Нажмите «Поделиться / Меню» -> «На экран Домой» (или «Установить приложение»).
Игра установится как отдельная иконка и будет открываться на весь экран без браузера.

Способ 2 (настоящий .apk файл для Android через Capacitor):
1. Установите Node.js и Android Studio.
2. В папке проекта выполните:
   npm init -y
   npm install @capacitor/core @capacitor/cli @capacitor/android
   npx cap init "Narcology" "com.clinic4.narcology" --web-dir .
   npx cap add android
   npx cap open android
3. В Android Studio нажмите Build -> Build APK(s).
