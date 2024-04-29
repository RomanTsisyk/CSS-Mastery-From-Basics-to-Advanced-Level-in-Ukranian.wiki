#### Мета Уроку
Зрозуміти, що таке Progressive Web Apps (PWA), які переваги вони надають, і як розробляти PWA за допомогою стандартних веб-технологій.

#### Вступ
Progressive Web Apps (PWA) — це тип додатків, створених за допомогою веб-технологій, таких як HTML, CSS, та JavaScript, які пропонують користувачам досвід, схожий на рідні мобільні додатки. PWAs можуть працювати в офлайн-режимі, приймати push-нотифікації та доступати до апаратного забезпечення пристрою, завдяки чому вони стають все більш популярним вибором для розробників.

#### Основні характеристики PWA
1. **Надійність**: Робота в офлайн-режимі або при низькій якості мережевого з'єднання.
2. **Швидкість**: Швидке реагування на взаємодії користувача з плавними анімаціями.
3. **Залученість**: Поведінка схожа на рідні додатки, з можливістю встановлення на головний екран і отримання push-нотифікацій.

#### Основні Компоненти PWA
- **Web App Manifest**: JSON файл, який описує первинні метадані додатку (наприклад, назва, автор, іконка, та опис), дозволяючи користувачам "встановлювати" веб-додаток на їхні пристрої.
- **Service Workers**: Скрипти, які працюють у фоновому режимі, незалежно від веб-сторінки, і забезпечують контроль над кешуванням та мережевими запитами, що дозволяє додаткам працювати в офлайн-режимі.

#### Розробка PWA
1. **Створення Web App Manifest**
   ```json
   {
     "short_name": "Example",
     "name": "Example Progressive Web App",
     "icons": [
       {
         "src": "/images/icons-192.png",
         "type": "image/png",
         "sizes": "192x192"
       }
     ],
     "start_url": "/",
     "background_color": "#FFFFFF",
     "display": "standalone",
     "scope": "/",
     "theme_color": "#FFFFFF"
   }
   ```
   Збережіть цей файл як `manifest.json` і підключіть його до вашої HTML-сторінки:
   ```html
   <link rel="manifest" href="/manifest.json">
   ```

2. **Реєстрація Service Worker**
   ```javascript
   if ('serviceWorker' in navigator) {
     window.addEventListener('load', () => {
       navigator.serviceWorker.register('/service-worker.js').then(registration => {
         console.log('ServiceWorker registration successful with scope: ', registration.scope);
       }, err => {
         console.log('ServiceWorker registration failed: ', err);
       });
     });
   }
   ```

3. **Кешування та офлайн робота**
   У вашому service worker файлі, ви можете визначити поді

ї для кешування ресурсів:
   ```javascript
   self.addEventListener('install', event => {
     event.waitUntil(
       caches.open('v1').then(cache => {
         return cache.addAll([
           '/',
           '/index.html',
           '/styles/main.css',
           '/scripts/main.js',
           '/images/logo.png'
         ]);
       })
     );
   });
   ```

#### Висновок
Progressive Web Apps надають веб-розробникам можливість створювати додатки, які ефективно взаємодіють з користувачем навіть в умовах обмеженої мережі. Вони відкривають нові можливості для підвищення залученості користувачів та покращення загальної продуктивності додатків.