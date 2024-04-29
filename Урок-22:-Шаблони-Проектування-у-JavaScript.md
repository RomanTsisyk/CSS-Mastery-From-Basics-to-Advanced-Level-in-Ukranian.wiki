#### Мета Уроку
Зрозуміти основні шаблони проектування, які застосовуються в JavaScript для організації коду, покращення його читабельності, тестування та підтримки.

#### Вступ
Шаблони проектування — це перевірені рішення для поширених проблем у програмуванні. Вони можуть допомогти вам писати більш організований і модульний код, що легше підтримувати та розширювати.

#### Основні Шаблони Проектування
1. **Singleton**
   - Цей шаблон обмежує інстанціювання класу одним об'єктом.
   - Приклад у JavaScript:
     ```javascript
     let instance = null;

     class Database {
         constructor(data) {
             if (!instance) {
                 this.data = data;
                 instance = this;
             }
             return instance;
         }
     }

     const db1 = new Database('db1');
     const db2 = new Database('db2');
     console.log(db1 === db2); // true
     ```

2. **Module**
   - Використовується для створення закритих модулів, які можуть мати приватні та публічні члени.
   - Приклад у JavaScript:
     ```javascript
     const Calculator = (function() {
         function add(a, b) {
             return a + b;
         }

         return {
             add
         };
     })();

     console.log(Calculator.add(5, 3)); // 8
     ```

3. **Observer**
   - Дозволяє одному об'єкту спостерігати за змінами в іншому.
   - Приклад у JavaScript:
     ```javascript
     class Subject {
         constructor() {
             this.observers = [];
         }

         subscribe(observer) {
             this.observers.push(observer);
         }

         unsubscribe(observer) {
             this.observers = this.observers.filter(obs => obs !== observer);
         }

         notify(data) {
             this.observers.forEach(observer => observer.update(data));
         }
     }

     class Observer {
         update(data) {
             console.log(`Received data: ${data}`);
         }
     }

     const subject = new Subject();
     const observer = new Observer();
     subject.subscribe(observer);
     subject.notify('Hello'); // Received data: Hello
     ```

#### Переваги Використання Шаблонів
- **Відокремлення Відповідальностей**: Код стає більш організованим і легшим для розуміння.
- **Підвищення Модульності**: Шаблони допомагають створювати код, який легше перевикористовувати та тестувати.
- **Полегшення Співпраці та Підтримки**: Шаблони створюють загальноприйнятний підхід до рішення типових задач.

#### Висновок
Знання та вміння застосовувати шаблони проектування у JavaScript може значно покращити якість вашого коду. Вони допомагають структурувати програму так, що вона стає більш читабельною, ефективною та легкою для підтримки.