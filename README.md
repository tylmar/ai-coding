# AGENTS.md — проект «СИОТ» (Справочник инженера по охране труда)

## 1. Стек и ключевые пути

- **Рантайм и сборка**: Bun 1.4+ (автоматически читает `.env`), TypeScript strict (`@/*` → `src/*`), Vite 8, TanStack Start + TanStack Router (SSR, файловые роуты), Nitro 3 (`preset: "bun"`, выход в `.output/`).
- **UI**: React 19, Tailwind CSS 4, shadcn/ui + Base UI (стиль `base-nova`, `src/components/ui/`), шрифты Inter Variable и Source Serif 4 Variable.
- **БД и валидация**: `bun:sqlite` + FTS5 (`data/catalog.db`, путь через `DATABASE_PATH`), Zod 4 (`src/lib/schemas.ts`). Подробная схема БД, связи и FTS-индексы вынесены в `docs/database.md`.
- **Ключевые файлы**:
  - `scripts/build-db.ts` — сборка SQLite из `source-data/CIOT/` и `source-data/PPE/`.
  - `src/server/db.server.ts` и `src/server/fns.ts` — SQL/FTS5-запросы и `createServerFn`.
  - `src/routes/__root.tsx` — каркас, тема, CSS, префикс `BASE_PATH` (по умолчанию `/ref-books-ai-v2/`).
  - `src/router.tsx` — роутер и сериализация search-параметров.
  - `tests/` — тесты Bun (`fts-search.test.ts`, `schemas.test.ts`, `ssr-routes.test.ts`).

## 2. Команды

```bash
bun run dev          # dev-сервер SSR (PORT=3009, BASE_PATH=/ref-books-ai-v2/)
bun run db:build     # пересборка SQLite из source-data/ в DATABASE_PATH (только по согласованию)
bun run typecheck    # tsc --noEmit && bun check --no-script
bun run lint         # bun lint --no-script
bun run fmt:check    # проверка форматирования (bun fmt для записи)
bun run test         # bun test: FTS, схемы, SSR/Base Path (сам пересоберёт .output, если устарел)
bun run check        # typecheck + fmt:check + lint + test
bun run build        # production-сборка в .output/
bun run preview      # запуск .output/server/index.mjs через Bun
```

## 3. Жёсткие инварианты и запреты

- **Сборка и SSR**:
  - Отдельного `server.ts` нет, точка входа — `.output/server/index.mjs`. Не создавать `server.ts` и не возвращать `environments.ssr.build.rollupOptions.input` в `vite.config.ts`.
  - CSS в `src/routes/__root.tsx` подключать только прямым `import "@/styles/app.css"`, не менять на `?url` (ломает хэши ассетов в связке Vite + Nitro).
  - `BASE_PATH` задаётся через окружение и должен начинаться и заканчиваться `/`. Все внутренние ссылки и `import.meta.env.BASE_URL` должны его учитывать.
  - Не править `src/routeTree.gen.ts` вручную — файл генерируется автоматически.
- **База данных и поиск (SQLite + FTS5)**:
  - В рантайме БД открывается строго `readonly: true` + `PRAGMA query_only = ON`. Не писать в рабочую базу из приложения.
  - Путь к БД задаётся только через `DATABASE_PATH` (не возвращать `CATALOG_DB_PATH`). Файл `data/catalog.db` генерируется скриптом, вручную не редактировать.
  - Не удалять таблицы и колонки из схемы и `scripts/build-db.ts` (включая `dob_contents`), даже если они временно не выводятся в UI. При изменении схемы или логики сборки обновляй `docs/database.md`.
  - В SQLite `COUNT(*) OVER()` не работает вместе с `bm25` — общее число записей считать отдельным `COUNT(*)`.
  - При правках поиска (`buildFtsExpression` в `src/server/db.server.ts`) сохранять экранирование спецсимволов FTS/`LIKE` (`%`, `_`, `\`) и префиксный поиск. Проверять на запросах: `медсестра`, `сварщик`, `1111-001`, `перчатки`, `%`, `_`, `AND OR NOT` и пустой строке.
- **Роутинг, валидация и UI**:
  - Все URL-параметры и входы `createServerFn` валидировать только через Zod-схемы в `src/lib/schemas.ts`. В `src/router.tsx` не менять `parseSearchWith`/`stringifySearchWith` (числа вроде `cat=2` или `q=1111` должны оставаться строками без лишних кавычек).
  - Не применять виртуализацию на `/ciot/groups` — нужен полный SSR DOM для индексации и `Ctrl+F`.
  - Не ломать светлую/тёмную темы, переключатель темы, адаптивность и компоненты Base UI / shadcn. Все тексты интерфейса — на русском языке.
- **Неприкосновенность тестов**:
  - Запрещено удалять, пропускать (`test.skip` / `.todo`) или ослаблять `expect` в `tests/*.test.ts`. Если поведение меняется осознанно по задаче и тест устарел — сначала согласуй его изменение с объяснением причины. Для новой логики поиска, схем или роутов добавляй тесты.

## 4. Протокол работы агента

### 1. Режим «Сначала план»

Перед изменением кода по любой задаче, затрагивающей более 1 файла, `src/server/db.server.ts`, `scripts/build-db.ts` или роутинг, **сначала выведи краткий план** (до 15 строк):

- Какие файлы и функции будут изменены.
- Какие крайние случаи (`BASE_PATH`, SSR, FTS-спецсимволы, пустые состояния) учтены.
- Как результат будет проверен.
  Переходи к правкам только после подтверждения плана (если в промпте не указано «выполняй сразу без плана»).

### 2. Проверка перед сдачей

- Полная проверка: `bun run check && bun run build` (для точечных правок UI без логики — минимум `bun run typecheck && bun run build`).
- После рефакторинга, переноса хелперов или удаления компонентов запускай `bun knip` и `bun doctor` (если скрипты есть в `package.json`).
- При правках UI/роутов проверяй (через Browser/Playwright MCP, если доступен, или фиксируй для ручной проверки):
  - Светлую и тёмную темы (`src/styles/app.css`).
  - Брейкпоинты `375px`, `768px`, `1280px+` (нет горизонтального скролла и наложения колонок).
  - Интерактив Base UI (поповеры, тултипы, селекты, sticky-навигацию) и отсутствие утечки `bun:sqlite` в клиентский бандл при сборке.

### 3. Финальный отчёт («Доказательства»)

Завершай работу структурированным отчётом:

1. **Что изменено:** список файлов (1 строка на файл с сутью правки).
2. **Результаты проверок:** статус прогона `bun run check`, `bun run build` и `knip`/`doctor`.
3. **Проверенные сценарии:** что подтверждено тестами или в браузере.
4. **Зоны ручной проверки:** что требует визуальной проверки глазами (темы, брейкпоинты, интерактив под `BASE_PATH`).
