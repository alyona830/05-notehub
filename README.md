# NoteHub

Застосунок для зберігання, створення, видалення та пошуку нотаток.
Бекенд: https://notehub-public.goit.study/api/docs

## Локальний запуск

1. Встановити залежності:

   ```bash
   npm install
   ```

2. Отримати персональний токен у документації бекенда
   (`POST /auth` із вашою поштою) та створити файл `.env.local`
   на основі `.env.example`:

   ```bash
   cp .env.example .env.local
   ```

   ```text
   VITE_NOTEHUB_TOKEN=ваш_токен
   ```

   Токен не комітиться в репозиторій (`.env.*` у `.gitignore`),
   а передається в заголовку `Authorization: Bearer <токен>`.

3. Запустити dev-сервер:

   ```bash
   npm run dev
   ```

## Продакшн на Vercel

Додайте змінну оточення `VITE_NOTEHUB_TOKEN` зі своїм токеном
у налаштуваннях проєкту на Vercel (Settings → Environment Variables),
після чого зробіть редеплой.

## Скрипти

- `npm run dev` — локальна розробка
- `npm run build` — перевірка типів і production-збірка
- `npm run lint` — oxlint
- `npx prettier --write "src/**/*.{ts,tsx,css}"` — форматування

## Структура

- `src/components/App` — контейнер застосунку (query, пошук, пагінація, модалка)
- `src/components/NoteList` — список нотаток, видалення
- `src/components/NoteForm` — форма створення (Formik + Yup)
- `src/components/Modal` — модальне вікно через `createPortal`
- `src/components/Pagination` — пагінація на `react-paginate`
- `src/components/SearchBox` — поле пошуку (debounce у `App`)
- `src/services/noteService.ts` — HTTP-запити (axios): `fetchNotes`, `createNote`, `deleteNote`
- `src/types/note.ts` — типи `Note` та `NoteTag`
