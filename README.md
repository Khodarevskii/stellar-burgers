# Космическая бургерная

Конструктор бургеров на React + TypeScript: собирайте заказ из ингредиентов, оформляйте его и следите за статусом — с авторизацией и личным кабинетом.

## Возможности

- Конструктор бургера с перетаскиванием ингредиентов
- Оформление заказа с расчётом стоимости
- Авторизация: вход, регистрация, восстановление пароля
- Защищённые маршруты и личный кабинет
- Глобальное состояние на Redux Toolkit

## Стек

- React 18, TypeScript
- Redux Toolkit + redux-thunk
- React Router
- Storybook, Jest + React Testing Library
- Webpack

## Запуск

```bash
cp .env.example .env   # укажите BURGER_API_URL
npm install
npm start              # дев-сервер
npm run storybook      # витрина компонентов
```
