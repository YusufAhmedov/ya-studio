# Онбординг: YA Studio + alif-ui (для нового члена команды)

Что получишь: Claude Code с командой дизайн-агентов (`/design`, `/review`, `/code` …),
которые собирают экраны в Figma из нашей ДС и пишут React-код на **alif-ui**.

Два независимых слоя — не путай:

| Слой | Что это | Как ставится |
|---|---|---|
| **Плагин `ya-design`** | агенты и команды (/design, /review…) | через маркетплейс Claude Code, один раз |
| **`alif-ui`** | ДС в коде (React) | `npm install` внутри каждого проекта с кодом |
| **Шаблон проекта** | CLAUDE.md, docs, ds-index | копируется под каждую новую задачу |

## 0. Что нужно заранее

- [ ] Claude Code (desktop-приложение или CLI) и вход в аккаунт
- [ ] Node.js 18+ (`node -v`) — нужен только для кода на alif-ui
- [ ] Доступ к GitHub-репозиторию `YusufAhmedov/ya-studio` (если он приватный — попроси Юсуфа добавить, и войди через `gh auth login`)
- [ ] Доступ в Figma к трём библиотекам команды **alif tech**: Tokens 2.0, Components 2.0, Organism 2.0
- [ ] Figma MCP подключён в Claude Code (коннектор Figma → войти своим аккаунтом)

## 1. Установка плагина (один раз)

В Claude Code выполни по очереди:

```
/plugin marketplace add YusufAhmedov/ya-studio
/plugin install ya-design@ya-studio
```

Затем перезапусти сессию (или `/reload-plugins`). Проверка: в списке команд появились
`/design`, `/review`, `/wireframe`, `/copy`, `/code`, `/lint`, `/tz`, `/retro`, `/ds-sync`.

Обновление плагина (когда Юсуф выпустил новую версию):

```
/plugin marketplace update ya-studio
/plugin update ya-design
```

⚠️ Папку `plugin/` из репозитория **не копировать** — только установка через маркетплейс,
иначе у всех разъедутся версии агентов.

## 2. Новый проект

```bash
git clone https://github.com/YusufAhmedov/ya-studio.git ~/ya-studio   # один раз
cp -R ~/ya-studio/project-template ~/Desktop/my-project              # на каждую задачу
cd ~/Desktop/my-project
claude
```

Дальше в Claude Code: `/start` — он спросит, что строим, что на входе и что нужно на выходе.
Идею или ТЗ положи в `inputs/`. Все результаты лягут в `outputs/<project-slug>/`.

## 3. alif-ui в коде (если нужен React, а не только Figma)

Внутри папки, где будет код (Vite/Next/CRA):

```bash
npm install alif-ui@alpha      # ветка 2.0 — совпадает с Figma-библиотеками 2.0
```

> Актуальные теги: `alpha` = 2.0.0-alpha.x, `latest` = 2.0.x, `legacy` = 1.x.
> Для новых проектов берём 2.0 (`@alpha` или `@latest` — смотри `npm view alif-ui dist-tags`).

Подключение стилей и бренда (в корне приложения):

```tsx
import 'alif-ui/styles.css';
import { AlifProvider } from 'alif-ui';

<AlifProvider brand="...">  {/* бренд — см. docs на ui.alif.tj */}
  <App />
</AlifProvider>
```

- Документация и Storybook: **ui.alif.tj**
- Источник правды по props — файлы `.d.ts` в `node_modules/alif-ui/`, а не Storybook
- Соответствие Figma → код: `docs/design-system/figma-to-code-map.md` (в шаблоне проекта)
- Правило: не писать свой элемент там, где есть компонент alif-ui

Если у вас приватный npm-реестр — добавь в проект `.npmrc` с адресом реестра (токен
не коммитить и не вставлять в чат).

## 4. Как работать (типовые сценарии)

| Хочу | Команды |
|---|---|
| Из идеи сделать wireframe | `/start` → `/brief` → `/wireframe` |
| Из wireframe собрать Hi-Fi в Figma | `/design` → `/lint` → `/review` |
| Проверить готовые экраны на ДС | `/lint`, затем `/review` |
| Улучшить тексты | `/copy` |
| Превратить принятый экран в React | `/code` (только после вердикта «Принято») |

Правила, которые агенты соблюдают сами: только три библиотеки alif tech, токены вместо
хардкода, без теней (подложки surface-1/2/3), fix-loop не более 2 раундов, решения —
в `docs/project/decision-log.md`.

## 5. Если что-то не работает

| Симптом | Что делать |
|---|---|
| `/design` и др. не видны | плагин не установлен или нет перезапуска → шаг 1 |
| `marketplace add` даёт ошибку доступа | нет прав на репозиторий → попроси Юсуфа, `gh auth login` |
| Агент не находит компоненты в Figma | не подключён Figma MCP или нет доступа к библиотекам alif tech |
| Старые ключи/файлы ДС | использовать только Tokens 2.0 / Components 2.0 / Organism 2.0 (ключи в `docs/design-system/ds-index.md`) |
| Нужно поправить агента | не править локально — написать Юсуфу, он обновит плагин |
