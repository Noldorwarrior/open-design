# UI kit – навигатор по сценам Акта 2

Прикладной интерфейс показывает, как дизайн-система работает в продуктовой поверхности: пользователь выбирает сохранённый кадр, рассматривает его внутри светлой музейной рамки и читает source-backed метаданные.

## Structure

- `index.html` – browser entry, подключает общий CSS и монтирует приложение в `#root`.
- `app.css` – responsive layout и локальные состояния UI-kit.
- `components/BrandHeader.js` – знак, название проекта и служебный статус.
- `components/SceneRail.js` – список шести реально сохранённых кадров.
- `components/SceneStage.js` – главный кадр, подпись и навигационные действия.
- `components/MetaPanel.js` – файл, роль и правила использования изображения.
- `components/App.js` – состояние, композиция компонентов, keyboard controls и `localStorage`.

Все browser-ready модули экспортируют компонент через `window.ComponentName`. `App.js` создаёт и монтирует общую поверхность.

## Usage workflow

Use the kit by importing the shared CSS, composing the browser modules and building the interface from the supplied scene data.

1. Откройте `index.html` через Open Design preview или локальный сервер.
2. Выберите сцену в левой колонке или используйте стрелки клавиатуры.
3. Проверьте, что изображение остаётся внутри светлой поверхности.
4. Откройте примечание одной основной кнопкой.
5. Проверьте responsive layout на ширинах 360, 390, 430, 600, 768, 820, 1024, 1366, 1440 и 1920 px.

## Design notes

- Тема только светлая, режим `measured`, геометрия `sharp`.
- Тёмное появляется только в изображении.
- Знак загружается из `assets/03_znak/` и не поворачивается.
- Forum используется для титула, Gentium Book Plus для повествования, Archivo для chrome.
- Основное действие одно. Навигационные стрелки остаются outline.
- Глубина строится линией, отступом, ring and halo, без обычной тени.
- Минимальная зона управления – 44×44 px.

Ролевое соответствие для package tooling: `Sidebar` = `SceneRail`, `ChatArea` = `SceneStage`, `PreviewCard` = `MetaPanel`. Это только структурная карта, а не попытка превратить scene navigator в chat-продукт.

## Source basis

Список сцен собран только из реальных файлов `assets/04_kadry_tizera/`. Названия следуют именам файлов. Токены и правила происходят из `DESIGN.md`; CSS подключается из `../../colors_and_type.css`.
