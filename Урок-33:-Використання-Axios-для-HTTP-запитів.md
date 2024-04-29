#### Мета Уроку
Ознайомитися з Axios, потужною JavaScript бібліотекою для виконання HTTP-запитів, і зрозуміти, як вона може спростити роботу з асинхронними запитами та обробкою відповідей.

#### Вступ
Axios — це обіцянка-базована бібліотека, яка пропонує простий та чистий API для виконання HTTP-запитів з браузера та Node.js. Вона дозволяє легко відправляти асинхронні HTTP-запити до REST-кінцевих точок та обробляти відповіді.

#### Основні Характеристики Axios:
- **З Axios можна легко відправляти GET, POST, PUT, DELETE та інші типи HTTP запитів.**
- **Вона автоматично перетворює відповіді JSON у JavaScript об'єкти.**
- **Підтримка перехоплення запитів та відповідей, що дозволяє легко реалізувати середнічки для логування, аутентифікації тощо.**
- **Обробка помилок через єдиний механізм.**
- **Підтримка промісів для асинхронних операцій.**

#### Встановлення Axios
Для веб-браузерів:
```html
<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
```
Для Node.js, встановіть за допомогою npm:
```bash
npm install axios
```

#### Основи Роботи з Axios
1. **Виконання GET запиту**:
   ```javascript
   axios.get('https://jsonplaceholder.typicode.com/todos/1')
       .then(response => console.log(response.data))
       .catch(error => console.error('Error:', error));
   ```

2. **Виконання POST запиту**:
   ```javascript
   axios.post('https://jsonplaceholder.typicode.com/posts', {
       title: 'foo',
       body: 'bar',
       userId: 1
   })
   .then(response => console.log(response.data))
   .catch(error => console.error('Error:', error));
   ```

3. **Перехоплення запитів і відповідей**:
   ```javascript
   // Додавання перехоплювача запитів
   axios.interceptors.request.use(request => {
       console.log('Starting Request', request);
       return request;
   });

   // Додавання перехоплювача відповідей
   axios.interceptors.response.use(response => {
       console.log('Response:', response);
       return response;
   });
   ```

#### Обробка Помилок
Використання Axios дозволяє легко обробляти помилки за допомогою блоку `catch`:
```javascript
axios.get('https://jsonplaceholder.typicode.com/invalid-url')
    .then(response => console.log(response.data))
    .catch(error => {
        if (error.response) {
            // Запит був зроблений і сервер відповів кодом помилки
            console.error('Error status:', error.response.status);
        } else if (error.request) {
            // Запит був зроблений але не отримано відповіді
            console.error('Error request:', error.request);
        } else {
            // Щось інше, що спричинило помилку
            console.error('Error', error.message);
        }
    });
```


#### Висновок
Axios є потужним та гнучким інструментом для роботи з HTTP-запитами в JavaScript. Вона пропонує багато функцій, що спрощують роботу з мережевими запитами, включаючи автоматичне перетворення даних, легке оброблення помилок, і підтримку асинхронних операцій.