# Центр лазерной медицины

## Используемые технологии

- React 19
- TypeScript
- React Router v7
- React Redux
- React Hook Form
- Vite
- Vitest
- ESLint
- Prettier
- Husky

## Установка и настройка

### Предварительные условия

- [Node.js](https://nodejs.org/) (версия 18.x или выше)
- `npm`

### Installing dependencies

Клонирование репозитория и установка всех зависимостей:

```bash
git clone https://github.com/cherkasovaa/laser-medicine-center.git
```

```bash
cd laser-medicine-center
```

```bash
npm install
```

#### Запуск в режиме разработки:

```bash
npm run dev
```

Приложение будет доступно по адресу `http://localhost:5173`.

#### Продакшн сборка:

```bash
npm run build
```

Файлы для деплоя размещаются в директории `dist`.

#### Предпросмотр сборки для продакшена:

```bash
npm run preview
```

#### Проверка кода:

```bash
# Запуск ESLint для поиска ошибок
npm run lint
```

```bash
# Автоматическое исправление с помощью Prettier
npm run format:fix
```
