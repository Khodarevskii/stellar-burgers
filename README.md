# Космическая бургерная

Учебный проект Яндекс Практикума на React 18 и TypeScript. Пользователь собирает бургер, видит стоимость заказа и после оформления следит за его статусом. Готовая реализация находится в ветке [`review`](https://github.com/Khodarevskii/stellar-burgers/tree/review).

## Как работает приложение

- **Конструктор.** Пользователь добавляет булку и начинку кнопками, меняет порядок ингредиентов и удаляет лишнее. Redux Toolkit хранит состав заказа, по которому интерфейс пересчитывает цену. [Логика конструктора](https://github.com/Khodarevskii/stellar-burgers/blob/review/src/services/slices/burgerConstructorSlice.ts)
- **Заказы и личный кабинет.** Лента показывает заказы, а после входа пользователь может открыть свой профиль и историю покупок. Регистрация, восстановление пароля и защищённые страницы связаны через React Router. [Маршруты приложения](https://github.com/Khodarevskii/stellar-burgers/blob/review/src/components/app/app.tsx)

## Локальный запуск

Понадобятся Git, Node.js и npm. Склонируйте ветку с готовым приложением и установите зависимости.

```sh
git clone --branch review --single-branch https://github.com/Khodarevskii/stellar-burgers.git
cd stellar-burgers
npm ci
```

Скопируйте `.env.example` в `.env` в корне проекта. Образец уже содержит адрес учебного API в переменной `BURGER_API_URL`. Запустите `npm start` и откройте [приложение на localhost:4000](http://localhost:4000). Подборку UI-компонентов можно открыть отдельно командой `npm run storybook` на [localhost:6006](http://localhost:6006).

## Проверки

- `npm test` запускает Jest. Тесты проверяют обработку действий в Redux, в том числе добавление и перестановку ингредиентов. [Тесты конструктора](https://github.com/Khodarevskii/stellar-burgers/blob/review/src/services/slices/burgerConstructorSlice.test.ts)
- При работающем `npm start` запустите в другом терминале `npm run cypress:run`. Сквозные тесты Cypress проходят путь от выбора ингредиентов до оформления заказа и очистки конструктора. [Пользовательские сценарии](https://github.com/Khodarevskii/stellar-burgers/blob/review/cypress/e2e/constructor.cy.tsx)
