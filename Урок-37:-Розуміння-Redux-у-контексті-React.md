#### Мета Уроку
Навчитися використовувати Redux для управління станом у великих React додатках, розуміючи його основні принципи та інтеграцію.

#### Вступ
Redux — це бібліотека для управління станом додатків, яка часто використовується разом з React для створення великих та складних інтерфейсів. Redux допомагає управляти станом відділено від UI компонентів, що забезпечує більшу передбачуваність та легкість управління кодом.

#### Основні Концепції Redux
- **Store**: Централізоване сховище для всього стану додатку.
- **Actions**: Об'єкти, які представляють зміну стану і визначаються типом та даними.
- **Reducers**: Чисті функції, які приймають попередній стан і дію, повертаючи новий стан.

#### Створення Redux Store
Для створення store в Redux, використовується функція `createStore` з Redux бібліотеки. Цей store буде вміщувати стан додатку.

```javascript
import { createStore } from 'redux';

// Reducer
function counter(state = 0, action) {
    switch (action.type) {
        case 'INCREMENT':
            return state + 1;
        case 'DECREMENT':
            return state - 1;
        default:
            return state;
    }
}

// Create Redux store
const store = createStore(counter);
```

#### Використання Redux з React
Для інтеграції Redux з React, зазвичай використовується бібліотека `react-redux`. Основним компонентом в `react-redux` є `<Provider>`, який дозволяє React компонентам доступати до Redux store.

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import store from './store';
import App from './App';

ReactDOM.render(
    <Provider store={store}>
        <App />
    </Provider>,
    document.getElementById('root')
);
```

#### Підключення React Компонентів до Redux
За допомогою `connect` функції з `react-redux`, компоненти React можуть відправляти дії до store і читати з нього потрібні частини стану.

```jsx
import React from 'react';
import { connect } from 'react-redux';

function Counter({ count, dispatch }) {
    return (
        <div>
            <h1>{count}</h1>
            <button onClick={() => dispatch({ type: 'INCREMENT' })}>Increment</button>
            <button onClick={() => dispatch({ type: 'DECREMENT' })}>Decrement</button>
        </div>
    );
}

const mapStateToProps = (state) => ({
    count: state
});

export default connect(mapStateToProps)(Counter);
```

#### Висновок
Redux додає додатковий рівень абстракції для управління станом у React додатках, що може значно спростити управління складними інтеракціями та даними. Використання Redux допомагає підтримувати код чистим, організованим і легким для тестування, особливо у великих застосунках.