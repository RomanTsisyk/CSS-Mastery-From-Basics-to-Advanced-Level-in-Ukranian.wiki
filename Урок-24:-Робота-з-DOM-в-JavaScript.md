#### Мета Уроку
Ознайомитися з методами доступу та маніпулювання Document Object Model (DOM) у JavaScript, зрозуміти, як взаємодіяти з HTML та CSS через JavaScript.

#### Вступ
DOM (Document Object Model) є програмним інтерфейсом для HTML та XML документів. Він представляє структуру документа як дерево об'єктів, що дозволяє розробникам читати та змінювати сторінку динамічно.

#### Основні Концепції
- **DOM Nodes**: Кожний елемент на веб-сторінці є вузлом (node). DOM API дозволяє маніпулювати цими вузлами.
- **Доступ до елементів**: Є багато способів вибору елементів з DOM, включно з використанням `getElementById`, `getElementsByClassName`, `getElementsByTagName`, `querySelector` та `querySelectorAll`.

#### Вибір Елементів
- **getElementById**: Найшвидший спосіб отримати елемент за його ID.
  ```javascript
  const element = document.getElementById('myElement');
  ```
- **querySelector**: Вибирає перший елемент, який відповідає заданому CSS-селектору.
  ```javascript
  const firstButton = document.querySelector('button');
  ```
- **querySelectorAll**: Вибирає всі елементи, які відповідають заданому CSS-селектору.
  ```javascript
  const allButtons = document.querySelectorAll('button');
  ```

#### Маніпуляція з Елементами
- **Зміна вмісту**: Використання `innerText` або `innerHTML` для зміни текстового або HTML вмісту в елементі.
  ```javascript
  element.innerText = "Новий текст";
  element.innerHTML = "<span>Новий HTML</span>";
  ```
- **Зміна стилів**: Доступ та зміна стилів через `style` властивість.
  ```javascript
  element.style.color = "red";
  ```
- **Керування класами**: Використання `classList` для додавання, видалення та перевірки класів.
  ```javascript
  element.classList.add('new-class');
  element.classList.remove('old-class');
  element.classList.toggle('active');
  ```

#### Створення та Видалення Вузлів
- **Створення елементів**: Використання `createElement` для створення нових вузлів.
  ```javascript
  const newDiv = document.createElement('div');
  ```
- **Додавання вузлів**: Вставка нових вузлів у DOM через методи, такі як `appendChild` або `insertBefore`.
  ```javascript
  document.body.appendChild(newDiv);
  ```
- **Видалення вузлів**: Видалення вузлів з DOM.
  ```javascript
  const parent = newDiv.parentNode;
  parent.removeChild(newDiv);
  ```

#### Висновок
Взаємодія з DOM є фундаментальною для розробки на стороні клієнта веб-додатків. Знання того, як читати, змінювати, додавати або видаляти елементи з документа, дозволяє розробникам створювати динамічні та ін

терактивні веб-сайти.