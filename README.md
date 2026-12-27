# NoteHub

Застосунок для нотаток на Next.js. Нотатки можна відібрати за тегом, а нотатка, відкрита зі списку, показується в модальному вікні.

**Виконав:** Зеркалов Олексій Олегович

## Запуск

```bash
npm install
cp .env.example .env.local   # вписати токен
npm run dev
```

Застосунок відкриється на http://localhost:3000.

## Змінна оточення

| Змінна | Опис |
|---|---|
| `NEXT_PUBLIC_NOTEHUB_TOKEN` | персональний токен з https://notehub-public.goit.study/api/docs (маршрут `/auth`). Префікс `NEXT_PUBLIC_` робить токен видимим у коді браузера, цього вимагає завдання |

Файл із токеном не потрапляє в репозиторій. На Vercel змінну треба додати в Settings → Environment Variables.

## Маршрути

| Маршрут | Сторінка |
|---|---|
| `/` | головна |
| `/notes/filter/all` | усі нотатки |
| `/notes/filter/[tag]` | нотатки з тегом |
| `/notes/[id]` | деталі нотатки; зі списку відкриваються в модальному вікні |

## Технології

Next.js (App Router), TypeScript, TanStack Query, Formik, Yup, axios, CSS Modules.
