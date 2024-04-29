### 

#### Мета Уроку
Опанувати використання `async` та `await` в JavaScript для спрощення роботи з асинхронним кодом та зробити його більш читабельним.

#### Вступ
`Async`/`await` - це синтаксичний цукор у JavaScript для роботи з обіцянками (promises), введений в ES2017. Він дозволяє писати асинхронний код, який виглядає та веде себе як синхронний.

#### Оголошення Async Функції
Функція оголошена з ключовим словом `async`, автоматично повертає проміс.

```javascript
async function fetchData() {
    return 'Дані отримано';
}

fetchData().then(console.log); // Дані отримано
```

#### Використання Await
Ключове слово `await` використовується всередині `async` функцій для очікування вирішення промісу. Воно зупиняє виконання `async` функції до тих пір, поки проміс не буде виконано або відхилено.

```javascript
async function fetchData() {
    let promise = new Promise((resolve, reject) => {
        setTimeout(() => resolve("Дані отримано"), 1000);
    });

    let result = await promise; // Чекає, поки проміс не буде вирішено
    console.log(result); // Дані отримано
}
fetchData();
```

#### Обробка Помилок
Для обробки помилок з `async`/`await`, використовуються звичайні конструкції `try`/`catch`.

```javascript
async function fetchData() {
    try {
        let promise = new Promise((resolve, reject) => {
            setTimeout(() => reject(new Error("Помилка!")), 1000);
        });

        let result = await promise;
    } catch (error) {
        console.log(error); // Error: Помилка!
    }
}
fetchData();
```

#### Паралельне Виконання
З `await` можна виконувати декілька промісів паралельно, використовуючи `Promise.all`.

```javascript
async function fetchAllData() {
    let [result1, result2] = await Promise.all([
        new Promise((resolve) => setTimeout(() => resolve("Дані 1"), 1000)),
        new Promise((resolve) => setTimeout(() => resolve("Дані 2"), 2000)),
    ]);

    console.log(result1); // Дані 1
    console.log(result2); // Дані 2
}
fetchAllData();
```

#### Висновок
`Async`/`await` робить асинхронний код в JavaScript значно більш читабельним і легшим для розуміння. Використання цих конструкцій спрощує роботу з промісами, роблячи асинхронний код візуально схожим на синхронний та забезпечуючи більш чистий та елегантний спосіб обробки асинхронних операцій.