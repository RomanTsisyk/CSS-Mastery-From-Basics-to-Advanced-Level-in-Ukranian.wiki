#### Мета Уроку
Дізнатися про IndexedDB, потужну клієнтську базу даних, яка дозволяє зберігати значні обсяги структурованих даних в браузері, включаючи файли/блоби.

#### Вступ
IndexedDB — це низькорівневий API для клієнтського сховища великих масивів даних у веб-браузері. Він підтримує транзакції для високої надійності та має потужні можливості для пошуку даних за допомогою індексів.

#### Основні характеристики IndexedDB:
- **Асинхронність**: IndexedDB операції виконуються асинхронно, щоб не блокувати основний потік.
- **Транзакції**: Підтримка транзакцій забезпечує консистентність даних.
- **Масштабованість**: Можливість зберігати великі обсяги даних.

#### Основні концепції:
- **База даних**: Контейнер для зберігання записів. Можна мати багато баз даних у одному додатку.
- **Об'єктне сховище**: Місце зберігання записів у базі даних. Відповідає таблиці в реляційній базі даних.
- **Індекс**: Структура, яка полегшує пошук по об'єктному сховищу.
- **Транзакції**: Забезпечують атомарність та ізоляцію декількох операцій.

#### Робота з IndexedDB:
1. **Відкриття/Створення бази даних**:
   ```javascript
   let db;
   const request = window.indexedDB.open('MyDatabase', 1);

   request.onerror = function(event) {
     console.error('Database error:', event.target.error);
   };

   request.onsuccess = function(event) {
     db = event.target.result;
   };

   request.onupgradeneeded = function(event) {
     db = event.target.result;
     db.createObjectStore('books', { keyPath: 'id' });
   };
   ```

2. **Додавання даних**:
   ```javascript
   const transaction = db.transaction(['books'], 'readwrite');
   const store = transaction.objectStore('books');
   const book = {id: 1, title: 'JavaScript for Beginners', author: 'John Doe'};

   const request = store.add(book);
   request.onsuccess = function() {
     console.log('Book added to the database');
   };
   ```

3. **Читання даних**:
   ```javascript
   const transaction = db.transaction(['books']);
   const store = transaction.objectStore('books');
   const request = store.get(1);

   request.onsuccess = function() {
     console.log('Book:', request.result);
   };
   ```

4. **Оновлення та видалення даних**:
   ```javascript
   // Оновлення
   book.title = 'Advanced JavaScript';
   store.put(book);

   // Видалення
   store.delete(1);
   ```

#### Висновок
IndexedDB є міцним фундаментом для зберігання великих масивів даних в браузері, що може значно підвищити продуктивність веб-додатків за рахунок локального кешування та зменшення звернень до сервера. Використання IndexedDB є ідеальним для складних веб-додатків, що потребують роботи з великими обсягами даних або повноцінної роботи в офлайн-режимі.