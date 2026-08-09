---
name: project-act2-design-system
description: Применяет светлую музейную дизайн-систему ПРОЕКТ для промо, веба, деков, документов и печати Акта 2.
user-invocable: true
---

# ПРОЕКТ – reusable design skill

## What is inside

- `README.md` – контекст продукта, состав и workflow.
- `DESIGN.md` – канонические правила и токены.
- `colors_and_type.css` – подключаемый CSS-слой.
- `preview/` – focused cards для проверки отдельных решений.
- `assets/` – moodboard, кадры, знак и буквицы.
- `fonts/` – сохранённые WOFF2 и manifest.
- `ui_kits/app/` – прикладной runnable пример.
- `build/` – читать только если каталог появится из будущего runtime evidence.
- `source_examples/` – читать только если каталог появится из будущих code snapshots.

## Source context

Начинайте с `context/source-context.md` и `PROVENANCE.md`. Текущий пакет основан на `assets/00_DESIGN.md`, реальных локальных изображениях, SVG-знаках, буквицах и font files. GitHub, website и local-code evidence в этом intake отсутствуют.

## When to use this skill

Используйте skill для материалов «Тетраптиха распада», часть вторая, Акт 2: тизерных страниц, промо, деков, каталогов, документов, интерфейсов и печатных носителей. Не используйте его как общий музейный шаблон для несвязанных брендов.

Use for design artifacts, interfaces, production mockups and brand-system builds that belong to this product world.

## How to use

1. Прочитайте `README.md`, `DESIGN.md` и `PROVENANCE.md`.
2. Откройте relevant cards в `preview/` и изучите реальные файлы в `assets/`.
3. Подключите `colors_and_type.css` до локальных стилей.
4. Зафиксируйте `sparse` или `measured`, затем `sharp` или `soft`.
5. До вёрстки предложите 3–4 раскладки одного содержания и дождитесь выбора пользователя.
6. Используйте знак только из `assets/03_znak/`, не меняя ориентацию и число арок.
7. Если существуют `build/` или `source_examples/`, прочитайте их до генерации.
8. Для applied interface начните с `ui_kits/app/README.md` и `ui_kits/app/index.html`.
9. Проверьте светлую тему, контраст, состояния, 44 px targets, отсутствие обычных теней и U+2014.

## Design system highlights

System keys: colors, typography, spacing, radius, shadows, layout and interaction.

- Светлый мрамор является единственной темой.
- Тёмное допустимо только внутри изображения или видео.
- Forum, Gentium Book Plus и Archivo образуют три функциональных слоя.
- Крупные титулы прописные и разреженные от `0.2em`.
- Золото используется экономно, вода – один холодный акцент на экран.
- Глубина создаётся светом, отступом, линией, scrim, кольцом и гало.
- Знак «Восемь ниш» всегда ориентирован разрывом и точкой вверх.
- Графика остаётся красивой и спокойной независимо от содержания сцены.
