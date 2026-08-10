# Design System Source Context

This file is generated during setup and should be treated as source evidence for the design-system project. Use it before writing or revising DESIGN.md, previews, tokens, UI kit examples, or assets.

## Company / Product

Canonical design-system title: ПРОЕКТ Design System

ПРОЕКТ: «Тетраптих распада», часть вторая, Акт 2. Мир – ночной музей античности: мрамор, тёплый мёд освещения, золото, тёмная вода. В круглом зале восемь фигур по окружности обращены внутрь, в середине пустой постамент.

═══ 0. ТЕМА ОДНА ═══

Вся система собирается на светлом мраморе. Тёмного режима не существует. Промо, деки, обложки для соцсетей, интерфейсы, печать – всё светлое. Тёмный фон макета – ошибка, а не вариант.
Тёмное появляется единственным способом: как фотография или кадр сцены, вставленный внутрь светлого макета. Служебные элементы поверх такого кадра красятся светлым и несут пару кольцо-гало.

═══ 1. ГЛАВНЫЙ ЗАКОН. ВЫШЕ ВСЕХ ОСТАЛЬНЫХ ПРАВИЛ ЭТОГО ТЕКСТА ═══

Графика не имеет права быть страшной. Страшным должно быть только то, что на ней происходит. Изображение работает как дорогая реклама: тёплый свет, безупречные материалы, глубина резкости, картинка, которую хочется поставить на обои. Ужас лежит внутри сцены и не подкрашен ни цветом, ни музыкой, ни монтажом.

Практическое следствие: тёмная палитра и античные мотивы будут тянуть в сторону хоррора, готики, «тёмного фэнтези». Туда идти нельзя. Ориентир – музейный каталог и рекламный кадр, а не постер ужасов. Если макет вышел мрачным или тревожным – он неверный, независимо от того, насколько красив.

═══ 2. ШРИФТЫ. РОВНО ТРИ, ЗАМЕНАМ НЕ ПОДЛЕЖАТ ═══

Forum – крупные титулы: «АКТ 2», обложки, шмуцтитулы. Только ПРОПИСНЫЕ, трекинг от 0.2em, вес 400 (других нет).
Gentium Book Plus – книжный слой: основной текст, заголовки внутри текста, ВСЕ ГРЕЧЕСКИЕ НАДПИСИ. Веса ТОЛЬКО 400 и 700. Полутонов 500 и 600 в этой гарнитуре не существует: если нужен промежуточный акцент – брать размером или разрядкой, но не весом.
Archivo – служебный слой: метки, подписи, цифры, таймкоды, таблицы. Веса 300, 400, 500. Тяжелее 500 не использовать.

ВАЖНО: у Forum НЕТ греческих букв. Любая греческая строка, даже внутри титула, набирается Gentium Book Plus, капителью, трекинг 0.14em.

Не подставлять Inter, Roboto, Open Sans, Lato, Montserrat, Playfair Display и прочие «шрифты по умолчанию». Все три указанных бесплатны и есть в Google Fonts.

═══ 3. ЦВЕТА. БРАТЬ ТОЧНЫЕ ЗНАЧЕНИЯ ИЗ DESIGN.md ═══

Не снимать цвета пипеткой с приложенных картинок: на фотографиях они искажены светом. Только значения ниже.

ЕДИНСТВЕННАЯ ПАЛИТРА СИСТЕМЫ:
фон #FBF7EF · поверхность выше #FFFDF6 · утопленное #F2EBDD
текст #0B0906 · вторичный #5A5248 · третичный #8E8272
золото для текста и ссылок #8A6D10 · акцент и фокус #C9A227 · активное #E8BE7E · наведение #F2DC9B
вода #2F6F6B · светлая вода #7FC8BE
волосяная линия rgba(11,9,6,0.12) · линия rgba(11,9,6,0.24)

ЭЛЕМЕНТЫ ПОВЕРХ ИЗОБРАЖЕНИЙ, это не тема, а четыре значения:
текст поверх кадра #EDE6D8 · вторичный #A79C8C
кольцо rgba(237,230,216,0.42) · гало rgba(11,9,6,0.55) · scrim rgba(11,9,6,0.72)

СТАТУСЫ, приглушённые, без светофорной яркости:
ошибка #A33A2A · успех #4A6B3A · внимание #96650E · информация #2F6F6B

ПРОПОРЦИИ В МАКЕТЕ: 70% поверхность, 20% текст и линии, 8% золото, 2% вода.
Бирюза – ровно ОДИН холодный укол на макет. Если её больше одного элемента на экран – макет перегружен.

═══ 4. ТЕНЕЙ НЕТ НИ ОДНОЙ ═══

Глубина строится светом, а не тенью: локальный пересвет, затемнение под текстом, волосяная линия, отступ. Никаких box-shadow, drop-shadow, свечений, «стеклянных» панелей с блюром, градиентных заливок кнопок.

Элемент, лежащий поверх фотографии или видео, несёт пару: светлое кольцо снаружи плюс тёмное гало. Так он читается и на тёмном, и на светлом фоне.

═══ 5. ТИПОГРАФИКА ═══

Разрядка обязательна на всём крупном: заголовки от h1 и выше – трекинг не меньше 0.2em. Это самая узнаваемая черта системы.
Заголовки капителью, абзацы обычным регистром.
Длина строки основного текста 60–75 знаков, свыше 80 – ошибка вёрстки.
Кавычки «ёлочки».
Больше трёх гарнитур на макете не бывает; норма – две.

═══ 6. ЗНАК. ГОТОВ, ПЕРЕРИСОВЫВАТЬ НЕЛЬЗЯ ═══

Файлы лежат в папке 03_znak. Свой знак не сочинять.

Устройство: восемь арок по кругу, в семи стоят фигуры, восьмая пуста, наверху разрыв шире прочих и точка над ним. Восемь арок – восемь гласов. Пустая арка – то, чего в зале нет. Разрыв – место, где стоит зритель. Точка – сам зритель.

Разрыв с точкой ВСЕГДА смотрит строго вверх. При повороте знак теряет смысл, а не только вид.

Три версии по размеру: парадная с фигурами от 40 px, упрощённая без фигур от 20 px, значок из восьми чёрточек от 14 px.
Свободное поле вокруг знака – одна восьмая его размера, в него не заходит ничего.
Знак одноцветный: #0B0906 на мраморе, #EDE6D8 поверх кадра сцены, #C9A227 только как акцент поверх тёмного изображения.
Нельзя: поворачивать, наклонять, растягивать, добавлять тень или объём, заливать градиентом, ставить на пёстрый фон, обводить рамкой, менять число арок.

Раскладки со словом «АКТ 2»: знак слева через вертикальную линию, знак сверху по центру, знак один. Расстояние между знаком и надписью равно ширине одной арки и не меняется.

═══ 7. БУКВИЦА ═══

21 литера в папке 03_znak/bukvica: восемь греческих, тринадцать русских. Манера «Колонна»: каждый штрих литеры несёт базу и капитель, вдоль тела идут две каннелюры.

Буквица открывает ПЕРВЫЙ абзац главы или крупного раздела. В остальных абзацах её нет.
Высота – три строки основного текста. Цвет #8A6D10.
Не чаще одной на разворот. Две буквицы на странице – ошибка.
Знак и буквица построены на одном мотиве, поэтому НА ОДНОМ РАЗВОРОТЕ ВМЕСТЕ НЕ СТАВЯТСЯ: либо знак, либо буквица.

═══ 8. ТИРЕ ═══

В системе используется ТОЛЬКО среднее тире «–» (en dash, U+2013).
Длинное тире «—» (em dash, U+2014) запрещено ВЕЗДЕ без исключений: в заголовках, в тексте, в подписях, в цитатах, в служебных надписях. Его количество в любом выводе должно равняться нулю.

═══ 9. ПОРЯДОК РАБОТЫ НАД МАКЕТОМ ═══

1. Сначала предложить 3–4 варианта раскладки одного и того же содержания: разное положение главного объекта, разная плотность, разная роль типографики. Дождаться выбора.
2. Определить режим: плотность sparse (промо, много пустоты) или measured (документы, таблицы); геометрия sharp (радиус 0–2 px) или soft (8–12 px). Тема всегда светлая, выбора нет.
3. Верстать по выбранному варианту.
4. Перед выдачей проверить: контраст текста не ниже 4.5:1, длинных тире ноль, ни одного штампа из списка ниже.

Выдавать готовый макет сразу, минуя шаг с раскладками, – ошибка процесса.

═══ 10. ЗАПРЕЩЕНО КАК ШТАМП ГЕНЕРАТИВНОГО ДИЗАЙНА ═══

Фиолетово-синие градиенты и «космические» фоны. Три карточки в ряд с круглыми иконками сверху. Стеклянные панели с блюром. Крупные мягкие тени под карточками. Аморфные блобы, волны, сетки точек на фоне. Иллюстрации в стиле корпоративных человечков. Эмодзи в интерфейсе и заголовках. Стоковая фотография. Заголовок из двух слов через слэш плюс подзаголовок-обещание. Центрированный текст на всю страницу. Hero с двумя кнопками рядом. Градиентная кнопка со свечением. Скруглённые карточки 16 px с тенью и иконкой. Плейсхолдеры Lorem ipsum и «Ваш текст здесь». Ряд логотипов «нам доверяют» и счётчики достижений.

═══ 11. ЧТО ЗАПРЕЩЕНО ПО СМЫСЛУ ═══

Мрак, глитч, ржавчина, ломаный шрифт, кислотные и неоновые акценты, свечение в духе киберпанка, любая визуальная жестокость снаружи. Гротеск допустим только в мимике и взгляде; пропорции тел всегда правильные. Вариант с гипертрофированными головами и масками рассмотрен владельцем и отклонён.

═══ 12. ЧТО РАЗРЕШЕНО БЕЗ ОГРАНИЧЕНИЙ ═══

Раскрытие содержания: имена, названия восьми гласов, устройство восьмерицы, переводы греческих надписей. Ограничение на раскрытие действует только внутри самого тизера, где нечитаемость надписей является приёмом.
```

## Source Links

- None linked.

## GitHub Repositories

- None linked.

Connector status: Composio key is configured, but GitHub is not connected; repository intake can still use local git credentials or authenticated GitHub CLI when possible.

## Local Code

Linked folders readable by the local agent: none.

Copied browser-selected code snapshot files under `context/local-code/`: none.

## Design And Brand Resources

Figma files selected: none.

Decoded Figma snapshots: none.
Fonts, logos, and assets selected:
- 00_DESIGN.md
- 01_moodboard.jpg
- 02_nastroenie/01_enfilade.jpg
- 02_nastroenie/06_overexposure.jpg
- 02_nastroenie/04_water.jpg
- 02_nastroenie/07_light_and_dust.jpg
- 02_nastroenie/05_empty_pedestal.jpg
- 02_nastroenie/03_gold.jpg
- 02_nastroenie/08_niche_figure.jpg
- 02_nastroenie/02_marble_close.jpg
- 03_znak/ZNAK_pravila.html
- 03_znak/znak_08nish_full.svg
- 03_znak/.DS_Store
- 03_znak/znak_vintovaya.svg
- 03_znak/znak_vintovaya_print.svg
- 03_znak/znak_vintovaya_simple.svg
- 03_znak/znak_rozetka.svg
- 03_znak/znak_08nish_print.svg
- 03_znak/znak_08nish_simple.svg
- 03_znak/bukvica/bukvica_ru_i.svg
- 03_znak/bukvica/bukvica_ru_k.svg
- 03_znak/bukvica/bukvica_gr_pi.svg
- 03_znak/bukvica/bukvica_ru_n.svg
- 03_znak/bukvica/bukvica_ru_o.svg
- 03_znak/bukvica/bukvica_gr_phi.svg
- 03_znak/bukvica/bukvica_gr_lambda.svg
- 03_znak/bukvica/bukvica_ru_l.svg
- 03_znak/bukvica/bukvica_gr_kappa.svg
- 03_znak/bukvica/bukvica_gr_omicron.svg
- 03_znak/bukvica/bukvica_gr_gamma.svg
- 03_znak/bukvica/bukvica_ru_v.svg
- 03_znak/bukvica/bukvica_ru_a.svg
- 03_znak/bukvica/bukvica_gr_alpha.svg
- 03_znak/bukvica/bukvica_gr_upsilon.svg
- 03_znak/bukvica/bukvica_ru_t.svg
- 03_znak/bukvica/bukvica_ru_g.svg
- 03_znak/bukvica/bukvica_ru_p.svg
- 03_znak/bukvica/bukvica_ru_d.svg
- 03_znak/bukvica/bukvica_ru_s.svg
- 03_znak/bukvica/bukvica_ru_e.svg
- 03_znak/favicon.svg
- 04_kadry_tizera/scena_S0_threshold.jpg
- 04_kadry_tizera/scena_S7_reel.jpg
- 04_kadry_tizera/scena_S2_midas.jpg
- 04_kadry_tizera/scena_S5_rotunda.jpg
- 04_kadry_tizera/scena_S8_mirror.jpg
- 04_kadry_tizera/scena_S1_enfilade.jpg
- scena_S0_threshold.jpg
- scena_S1_enfilade.jpg
- scena_S2_midas.jpg
- scena_S5_rotunda.jpg
- scena_S7_reel.jpg
- scena_S8_mirror.jpg

Uploaded brand asset files under `assets/`:
- assets/00_DESIGN.md
- assets/01_moodboard.jpg
- assets/02_nastroenie/01_enfilade.jpg
- assets/02_nastroenie/06_overexposure.jpg
- assets/02_nastroenie/04_water.jpg
- assets/02_nastroenie/07_light_and_dust.jpg
- assets/02_nastroenie/05_empty_pedestal.jpg
- assets/02_nastroenie/03_gold.jpg
- assets/02_nastroenie/08_niche_figure.jpg
- assets/02_nastroenie/02_marble_close.jpg
- assets/03_znak/ZNAK_pravila.html
- assets/03_znak/znak_08nish_full.svg
- assets/03_znak/_DS_Store
- assets/03_znak/znak_vintovaya.svg
- assets/03_znak/znak_vintovaya_print.svg
- assets/03_znak/znak_vintovaya_simple.svg
- assets/03_znak/znak_rozetka.svg
- assets/03_znak/znak_08nish_print.svg
- assets/03_znak/znak_08nish_simple.svg
- assets/03_znak/bukvica/bukvica_ru_i.svg
- assets/03_znak/bukvica/bukvica_ru_k.svg
- assets/03_znak/bukvica/bukvica_gr_pi.svg
- assets/03_znak/bukvica/bukvica_ru_n.svg
- assets/03_znak/bukvica/bukvica_ru_o.svg
- assets/03_znak/bukvica/bukvica_gr_phi.svg
- assets/03_znak/bukvica/bukvica_gr_lambda.svg
- assets/03_znak/bukvica/bukvica_ru_l.svg
- assets/03_znak/bukvica/bukvica_gr_kappa.svg
- assets/03_znak/bukvica/bukvica_gr_omicron.svg
- assets/03_znak/bukvica/bukvica_gr_gamma.svg
- assets/03_znak/bukvica/bukvica_ru_v.svg
- assets/03_znak/bukvica/bukvica_ru_a.svg
- assets/03_znak/bukvica/bukvica_gr_alpha.svg
- assets/03_znak/bukvica/bukvica_gr_upsilon.svg
- assets/03_znak/bukvica/bukvica_ru_t.svg
- assets/03_znak/bukvica/bukvica_ru_g.svg
- assets/03_znak/bukvica/bukvica_ru_p.svg
- assets/03_znak/bukvica/bukvica_ru_d.svg
- assets/03_znak/bukvica/bukvica_ru_s.svg
- assets/03_znak/bukvica/bukvica_ru_e.svg
- ...and 13 more files.

## Notes

No additional notes provided.

## Review Contract

- `/design-systems/create` only collected setup inputs. All GitHub extraction, website/source URL review, local evidence intake, source reading, design-system construction, package audit, and artifact writes should happen inside this project workspace.
- DESIGN.md is the canonical source of truth.
- Use the canonical design-system title above for headings, README/SKILL names, preview labels, and UI-kit copy unless inspected evidence proves a more accurate product name. Never title the system from URL protocol text such as `https`.
- colors_and_type.css should hold concrete reusable tokens when the source evidence supports them; if fonts/ contains preserved font files, colors_and_type.css must bind those files with @font-face, @import, or url(...) references so typography does not fall back to substitute fonts.
- README.md and SKILL.md should make the extracted system reusable as a real Open Design design-system package.
- README.md should include a source-backed Product Overview/Product Context section, source repository or source folder references, package contents, a concrete `## Preview Manifest` listing every generated `preview/*.html` card, and reuse workflow, similar to Claude Design exports.
- SKILL.md should include YAML frontmatter with `name`, `description`, and `user-invocable`, plus Claude-style reusable skill sections: What is inside, Source context, When to use this skill, How to use, and Design system highlights. The usage guidance should point agents at README.md, DESIGN.md, colors_and_type.css, preview/, assets/, build/, fonts/, source_examples/, and ui_kits/app/.
- README.md, SKILL.md, DESIGN.md, and ui_kits/app/README.md must describe the final focused preview cards and `ui_kits/app/` paths, not old scaffold names such as `preview/typography-scale.html` or `ui_kits/generated_interface/`.
- preview/ should contain small reviewable HTML cards for typography, color themes, spacing, radius, shadows, brand assets, and component evidence.
- source_examples/ or equivalent root/nested source files should preserve selected high-signal original components when snapshots include substantial app/component source, similar to Claude Design exports that keep files like SelectModelButton.tsx or ChatNavBar/index.tsx alongside the package. These examples should contain substantive original implementation code, not tiny stubs that only share the component name.
- ui_kits/app/ should contain an applied interface example, plus substantive role-based files under `ui_kits/app/components/` when the source snapshots include representative app shells, navigation, chat/input surfaces, or reusable components. `ui_kits/app/README.md` should explain structure, component files, usage, design notes, and source basis. `ui_kits/app/index.html` must load `../../colors_and_type.css`, must load/import/compose the modular component files, and must mount/render the composed interface instead of staying as a standalone generic static mock or disconnected script list. If the entry directly loads `.jsx`/`.tsx` files, include React, ReactDOM, and Babel standalone scripts and expose each loaded component as `window.ComponentName` / `globalThis.ComponentName`, or write compiled browser-ready JavaScript instead. For chat/workspace evidence, cover app shell, sidebar/navigation, assistant/list rail, chat area, input bar/composer, and message bubble/comment roles; the app shell component must compose those roles into one product-like surface. Placeholder component shells are not sufficient.
Claude-style UI-kit entry contract:
- When `ui_kits/app/components/*.jsx` or `*.tsx` files exist, `ui_kits/app/index.html` must behave like a runnable browser entry, not a static mock.
- Use the same structure as Claude Design exports: load React, ReactDOM, and Babel standalone scripts, load `../../colors_and_type.css`, create a `#root`, load each component script from `components/`, then render the composed `App` component.
- `App.jsx` must assign `window.App = App` (or `globalThis.App = App`), and every directly loaded component file must expose the same browser global for its component name.
- Use this skeleton for direct JSX component kits, replacing the component list only when evidence supports different names:
```html
<script src="https://unpkg.com/react@18.3.1/umd/react.development.js"></script>
<script src="https://unpkg.com/react-dom@18.3.1/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/@babel/standalone@7.29.0/babel.min.js"></script>
<link rel="stylesheet" href="../../colors_and_type.css">
<div id="root"></div>
<script type="text/babel" src="components/Sidebar.jsx"></script>
<script type="text/babel" src="components/AssistantsList.jsx"></script>
<script type="text/babel" src="components/ChatArea.jsx"></script>
<script type="text/babel" src="components/MessageBubble.jsx"></script>
<script type="text/babel" src="components/InputBar.jsx"></script>
<script type="text/babel" src="components/App.jsx"></script>
<script type="text/babel">
const { App } = window;
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
</script>
```
- Preview cards and UI-kit visuals should explicitly label or model source-backed modules from the captured evidence instead of generic placeholder modules.
- assets/, build/, fonts/, and context/ should preserve logos, app icons, tray icons, installer/runtime icons, wordmarks, font files, provenance, and source notes for future projects.
Claude-style build asset contract:
- When evidence includes `context/.../files/build/...`, create a root `build/` directory and copy representative runtime assets there with their original filenames and path intent, such as `build/icon.png`, `build/logo.png`, `build/tray_icon.png`, and `build/icon.ico`.
- Copy those runtime assets byte-for-byte from the captured `context/.../files/...` snapshots. Do not redraw, re-encode, optimize, or substitute generated placeholders for files that the evidence already captured.
- Do not satisfy build/runtime icon evidence by only renaming those files into `assets/`. `assets/` may include convenience aliases, but root `build/` must preserve the source runtime files for future agents and package consumers.
- `preview/brand-assets.html` should reference at least some real preserved files from `build/` or `assets/` with `<img>`, `<picture>`, `<object>`, or CSS `url(...)`, and README.md / SKILL.md should mention `build/` in the package manifest when it exists.
- preview/brand-assets.html should visibly reference preserved files from assets/ or build/ instead of recreating logos/icons as inline placeholder drawings.
- GitHub evidence must come from the bounded `github-design-context` command, not direct connector tree/content/raw tool calls. The command tries this-device git first, authenticated GitHub CLI second, and connector-platform fallback only when local access cannot read the repository.
- Linked local folder evidence should come from the bounded `local-design-context` command, which writes a local evidence note and snapshots under `context/local-code/` before final design-system rules are drafted.
- Before marking the design system ready, run `"$OD_NODE_BIN" "$OD_BIN" tools connectors design-system-package-audit --path . --fail-on-warnings` and fix every reported error or warning.
- Draft design systems cannot be used by other projects until published.
