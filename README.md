# dotfiles25

Личные шаблоны для фронтенд-проектов: ESLint, Prettier, Stylelint и базовые dotfiles.

Репозиторий больше не используется как npm-пакет, CLI или зависимость проекта-потребителя. Это актуальный набор файлов-эталонов, которые Codex копирует в новый проект.

## Контракт

`dotfiles25` хранит:

- базовый ESLint-конфиг: `eslint.js`;
- React ESLint-конфиг: `eslint-react.js`;
- Prettier-конфиг: `prettier.js`;
- Stylelint-конфиг: `stylelint.js`;
- шаблоны `.editorconfig`, `.gitignore`, `.browserslistrc`;
- служебный `package.json` со списком зависимостей для `ncu`;
- `.ncurc.json` с исключениями для сопровождения этого репозитория; в проекты-потребители его копировать не нужно.

Не входит в ответственность репозитория:

- публикация npm-пакета;
- CLI для инициализации проекта;
- lockfile и обязательное локальное дерево зависимостей;
- автоматическое обновление проектов-потребителей;
- настройка TypeScript;
- framework-специфичные правила кроме базового React-пресета.

## Как применять

### Базовый JS-проект

Скопировать в проект:

- `eslint.js` -> `eslint.config.cjs`
- `prettier.js` -> `prettier.config.cjs`
- `stylelint.js` -> `.stylelintrc.cjs`
- `.editorconfig` -> `.editorconfig`
- `.gitignore` -> `.gitignore`
- `.browserslistrc` -> `.browserslistrc`

Зависимости для проекта-потребителя:

```bash
npm i -D eslint@^9.39.5 @eslint/js@^9.39.5 globals@^17.14.0 prettier@^3.10.1 eslint-plugin-prettier@^5.5.7 eslint-config-prettier@^10.1.9 stylelint@^17.16.0 stylelint-config-standard@^40.0.0 stylelint-config-recess-order@^7.10.2 stylelint-order@^8.1.3
```

### React-проект

Скопировать в проект:

- `eslint-react.js` -> `eslint.config.cjs`
- `prettier.js` -> `prettier.config.cjs`
- `stylelint.js` -> `.stylelintrc.cjs`
- `.editorconfig` -> `.editorconfig`
- `.gitignore` -> `.gitignore`
- `.browserslistrc` -> `.browserslistrc`

Зависимости для проекта-потребителя:

```bash
npm i -D eslint@^9.39.5 @eslint/js@^9.39.5 globals@^17.14.0 prettier@^3.10.1 eslint-plugin-prettier@^5.5.7 eslint-config-prettier@^10.1.9 eslint-plugin-react@^7.37.5 stylelint@^17.16.0 stylelint-config-standard@^40.0.0 stylelint-config-recess-order@^7.10.2 stylelint-order@^8.1.3
```

React-пресет явно включает `.js`, `.mjs`, `.cjs` и `.jsx`; TypeScript/TSX требует отдельного парсера и настроек проекта.

## Поддерживаемый стек

- Node.js: `>=20.19.0`
- ESLint: `^9.39.5`
- `@eslint/js`: `^9.39.5`
- `eslint-plugin-react`: `^7.37.5`
- Prettier: `^3.10.1`
- Stylelint: `^17.16.0`
- `stylelint-config-standard`: `^40.0.0`
- `stylelint-config-recess-order`: `^7.10.2`
- `stylelint-order`: `^8.1.3`

Для совместимости с Node.js 20.19 используем Stylelint 17, стандартный конфиг 40 и stylelint-order 8. Стандартный конфиг 41 требует Stylelint 18. [Требования Stylelint 18 к Node.js](https://stylelint.io/migration-guide/to-18/#removed-support-for-end-of-life-and-older-versions-of-nodejs), [изменения stylelint-order 9](https://github.com/hudochenkov/stylelint-order/releases/tag/9.0.0).

## Почему ESLint остаётся на 9

- `eslint@10` пока не поддерживается в React-конфиге: [eslint-plugin-react@7.37.5](https://github.com/jsx-eslint/eslint-plugin-react/blob/v7.37.5/package.json) объявляет поддержку только до `eslint@9`. Оба пресета используют общую совместимую ветку `9.39.5`; установка с `--force` или `--legacy-peer-deps` не нужна.
- ESLint 9 [достиг конца поддержки 2026-08-06](https://eslint.org/version-support/); до обновления или замены React-плагина это осознанное ограничение стека.

`.ncurc.json` исключает только `eslint` и `@eslint/js` из обычных проверок и обновлений через `ncu`, включая patch/minor. Остальные зависимости, в том числе `eslint-plugin-react`, проверяются как обычно. После выхода совместимого React-плагина нужно перепроверить его peer-зависимости, удалить оба исключения и обновить ESLint вместе с `@eslint/js`.

Что откладываем без ESLint 10:

- Поддержку upstream и новые исправления: ветка 9 больше не получает обновления, включая исправления безопасности.
- Встроенный анализ JSX-ссылок в ядре: в 10 компонент в `<Card />` учитывают `no-unused-vars` и `no-undef`. В нашем React-пресете значительную часть этого уже покрывают `react/jsx-uses-vars` и `react/jsx-no-undef`.
- Более строгий `recommended`: `no-unassigned-vars`, `no-useless-assignment`, `preserve-caught-error`. Все три правила уже есть в установленном ESLint 9.39.5, и при необходимости их можно включить отдельно; в текущих пресетах они выключены.
- Последующие улучшения правил. Например, в 10.13 расширены проверки `no-obj-calls` для `globalThis` и `no-unsafe-optional-chaining` для `yield*`; оба правила включены в наших пресетах.

Flat config у нас уже используется. Базовый JS-пресет можно было бы перевести на 10 отдельно, но сейчас оба пресета намеренно используют одну совместимую версию ESLint.

Источники: [миграция на ESLint 10](https://eslint.org/docs/latest/use/migrate-to-10.0.0), [изменения 10.13](https://github.com/eslint/eslint/releases/tag/v10.13.0).

## Обновление

1. Запустить `ncu` в корне репозитория. Дополнительно запустить `ncu --target minor`, чтобы увидеть обновления внутри текущих major-веток.
2. Обновить `devDependencies` в `package.json` совместимыми группами.
3. Обновить версии в этом README.
4. Проверить, нужны ли изменения в `eslint.js`, `eslint-react.js`, `prettier.js`, `stylelint.js`.
5. Зафиксировать выводы в `CHANGELOG.md`.

`package.json` нужен для версии релиза и сопровождения зависимостей через `ncu`. Пакет остаётся `private`, поэтому проекты-потребители не должны устанавливать этот репозиторий как зависимость.
