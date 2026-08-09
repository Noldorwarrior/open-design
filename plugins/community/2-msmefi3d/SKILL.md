# ПРОЕКТ – дизайн-система Акта 2

Пакет превращает исходный свод Акта 2 в повторно используемую дизайн-систему Open Design: канонические правила, локальные ассеты и шрифты, CSS-токены, focused previews и работающий UI-kit.

## Product Overview

«Тетраптих распада», часть вторая, Акт 2 – визуальный и повествовательный мир ночного музея античности. Его основная сцена строится вокруг светлого мрамора, тёплого мёда света, золота, тёмной воды, восьми фигур и пустого постамента.

Product type: narrative brand platform. It supports promo, editorial interfaces, presentation and print artifacts, and provides one source-backed visual contract for every surface.

Система обслуживает четыре подтверждённые группы поверхностей:

- промо, обложки, постеры и тизерные страницы;
- деки, документы, каталоги и редакционные лонгриды;
- интерфейсы навигации по сценам и медиаматериалам;
- печатные носители со знаком и буквицей.

Ключевая возможность системы – сохранять красивую и спокойную музейную рамку вокруг внутренне тревожного содержания. Тёмное существует только как кадр внутри светлого макета.

## Product Context and Sources

Источники находятся внутри пакета и не требуют внешнего репозитория:

- `assets/00_DESIGN.md` – исходный свод правил версии 2.1;
- `context/source-context.md` – intake и перечень предоставленных материалов;
- `assets/01_moodboard.jpg` и `assets/02_nastroenie/` – визуальная фактура;
- `assets/03_znak/` – знак, буквицы и правила применения;
- `assets/04_kadry_tizera/` – шесть реальных кадров 1600×900;
- `fonts/manifest.json` и `fonts/*.woff2` – сохранённые шрифтовые файлы и происхождение.

Связанных GitHub-репозиториев, публичных source URL и локальных кодовых папок в intake нет. Поэтому `build/` не создаётся: evidence не содержит runtime-icons. `source_examples/` также не создаётся: substantial app/component snapshots отсутствуют.

## Package Contents

- `DESIGN.md` – канонический документ с контекстом продукта, токенами и правилами.
- `SKILL.md` – agent-usable skill entry для будущих дизайн-задач.
- `colors_and_type.css` – шрифты, цвет, типографика, spacing, motion и базовые компоненты.
- `tokens.css` – совместимый вход, импортирующий канонический CSS.
- `PROVENANCE.md` – карта происхождения решений и ограничений.
- `assets/` – реальные кадры, moodboard, знак и буквицы.
- `fonts/` – сохранённые WOFF2 и манифест.
- `preview/` – focused review cards для вкладки Design System.
- `ui_kits/app/` – runnable интерфейс навигации по сценам.
- `system/` – машинные артефакты исходной экстракции Open Design.

## Preview Manifest

| Preview | Что проверить | Что демонстрирует |
| --- | --- | --- |
| `preview/colors-primary.html` | роли, подписи и пропорцию палитры | основные и расширенные токены цвета |
| `preview/colors-theme-light.html` | отсутствие тёмной темы и рамку вокруг кадра | светлый мрамор, raised/sunk surfaces, image containment |
| `preview/typography-specimens.html` | три слоя и греческий набор | Forum, Gentium Book Plus, Archivo, локальные font bindings |
| `preview/spacing-tokens.html` | базовый шаг и интервалы | шкалу 4–224 px и 8 px vertical rhythm |
| `preview/spacing-radius.html` | раздельные геометрии | sharp 0–2 px и soft 8–12 px |
| `preview/spacing-shadows.html` | глубину без обычных теней | hairline, scrim, ring and halo |
| `preview/components-buttons.html` | все состояния и 44 px target | outline, solid, ghost, icon, inscription |
| `preview/components-inputs.html` | фокус, таблицу и цитату | input, service label, editorial table, blockquote |
| `preview/brand-assets.html` | реальные сохранённые файлы и ориентацию знака | SVG-знаки, буквицы и moodboard из `assets/` |
| `preview/imagery-treatment.html` | правило тёмного кадра внутри светлого макета | реальные кадры тизера и overlay treatment |

Манифест перечисляет все HTML-файлы в `preview/`. При добавлении или удалении карточки обновляйте эту таблицу в том же изменении.

## Reuse Workflow

1. Прочитайте `DESIGN.md`, затем `PROVENANCE.md`.
2. Подключите `colors_and_type.css` первым слоем стилей.
3. Выберите плотность `sparse` или `measured` и геометрию `sharp` или `soft`.
4. Для знака и буквицы используйте только существующие файлы из `assets/03_znak/`.
5. Для медиа берите кадры из `assets/04_kadry_tizera/` или материалы, прошедшие тот же арт-дирекшн.
6. Проверьте соответствующую focused preview card.
7. Перед выдачей проверьте контраст, состояния, 44 px targets, отсутствие горизонтальной прокрутки и U+2014.

## Applied UI Kit

Откройте `ui_kits/app/index.html`. Страница подключает общий CSS, последовательно загружает браузерные модули из `ui_kits/app/components/` и монтирует интерфейс в `#root`. Сцены переключаются мышью, с клавиатуры и кнопками; выбранная позиция сохраняется в `localStorage`.

## Package Status

Версия пакета – 2.2.0. Тема – только светлая. Канонический источник – `DESIGN.md`; исходная фактура остаётся неизменной в `assets/` и `context/`.

## Provenance

Formalized by Open Design from candidate b125ebfe-d2cc-478d-89c1-94acc4c63e15.
