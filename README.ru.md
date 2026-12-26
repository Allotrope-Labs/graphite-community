<p align="center"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/graphite-banner-light.svg"><img src="docs/assets/graphite-banner.svg" width="960" alt="Graphite — Paper never needed a toolbar. A local-first, pen-first canvas for Obsidian."></picture></p>

<p align="center">
  <a href="#under-the-hood"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/badges/engine-light.svg"><img src="docs/assets/badges/engine.svg" width="224" alt="Engine: 2D VDB · Sparse"></picture></a>
  <a href="LICENSE"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/badges/license-light.svg"><img src="docs/assets/badges/license.svg" width="224" alt="AGPL-3.0-only"></picture></a>
  <a href="#storage-and-recovery"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/badges/format-light.svg"><img src="docs/assets/badges/format.svg" width="224" alt="GRPH · JSON"></picture></a>
</p>
<p align="center">
  <a href="#install"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/badges/install-light.svg"><img src="docs/assets/badges/install.svg" width="224" alt="Install"></picture></a>
  <a href="#reviewer-notes"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/badges/reviewer-notes-light.svg"><img src="docs/assets/badges/reviewer-notes.svg" width="224" alt="Reviewer Notes: Security disclosure"></picture></a>
</p>

Пишите от руки в Obsidian, перемещайте слова как абзацы и связывайте штрихи с фрагментами заметок.

[English](README.md) · **[Graphite Community Edition 1.1.3](https://github.com/Allotrope-Labs/graphite-community/releases/tag/1.1.3)** · Obsidian Desktop 1.5.3+ · [Graphite Full](https://github.com/Allotrope-Labs/graphite/blob/master/README.ru.md)

**[Добавить в Obsidian](https://community.obsidian.md/plugins/graphite-community)** · [Установка и обновление](#install) · **[Шпаргалка](docs/QUICK_GUIDE.ru.md)** · [Смена редакции](docs/SWITCHING-EDITIONS.md#смена-редакции) · [Сборка и проверка](#сборка-и-проверка)

[Поддержать проект](#поддержать-проект) · [Дорожная карта](#дорожная-карта) · [Telegram](https://t.me/AllotropeLabs) · [Discord](https://discord.gg/YRmB8wxTX)

[Скачать трейлер Pulse Links (65 с, MP4, 1080p60)](https://github.com/Allotrope-Labs/graphite/releases/download/1.0.0/Graphite-Pulse-Links.mp4)

## Старый способ / решение Graphite

| Старый способ | Решение Graphite |
| --- | --- |
| Неуклюжее лассо, чтобы просто передвинуть слово. | **Передвигайте слова без лассо.** Штрихи собираются в редактируемые поля; их можно разделять, объединять и трансформировать. |
| Панели, ползунки и кнопки загромождают страницу. | Контекстное **Pie Menu** появляется по запросу и исчезает, когда больше не нужно. |
| Холст живёт отдельно от заметок. | **Узлы Graphite** видны во встроенном графе и обратных ссылках Obsidian. |
| Палитра ломается при смене темы. | **12 ролей цвета темы**, точный HEX и отдельное перо комментариев. |
| Для доступа к записям нужны аккаунт и облако. | **Локальные файлы** в читаемом JSON или компактном GRPH без обязательного сервера и телеметрии. |

Лассо остаётся удобным жестом-ластиком. Оно не требуется для группировки, выбора, перемещения и редактирования текста или полей.

## Возможности

Снято в Graphite в тестовом хранилище Obsidian. Жесты заданы по сценарию, выбрана обычная ручка толщиной 5 px. При касании кольцо становится золотистым. Схема стилуса в углу показывает жесты, а назначение кнопок зависит от вашего профиля.

### Ножницы и Скрепка

<picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/highlights/fields-poster.webp"><img src="docs/assets/highlights/fields.webp" alt="Пунктир Скрепки соединяет Echo и Space. Ножницы разрезают связь, а отмена восстанавливает её." width="100%"></picture>

Разделяйте и соединяйте поля, сохраняя возможность их править.

### Трансформация поля

<picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/highlights/transform-poster.webp"><img src="docs/assets/highlights/transform.webp" alt="Выделенное слово Echo перемещают по холсту и пропорционально увеличивают за угловой маркер рамки." width="100%"></picture>

Меняйте размер поля, а не пикселей.

### Адаптивная геометрия

<picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/highlights/geometry-poster.webp"><img src="docs/assets/highlights/geometry.webp" alt="После отрыва пера Graphite выравнивает нарисованные от руки стрелку, волну и эллипс." width="100%"></picture>

Почерк остаётся вашим. Геометрия помогает держать форму.

### Перо комментариев

<picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/highlights/whisper-poster.webp"><img src="docs/assets/highlights/whisper.webp" alt="Кнопка с глазом рядом с масштабом скрывает рукописный комментарий «Time?» и показывает его снова." width="100%"></picture>

Оставляйте на полях комментарии, которые не отвлекают от текста.

### Пространственные ссылки

<picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/highlights/links-poster.webp"><img src="docs/assets/highlights/links.webp" alt="Обводим Echo и открываем предпросмотр раздела Acoustics" width="100%"></picture>

Связывайте штрихи с файлами, заголовками, блоками и узлами графа.

### Встраивание Markdown

<picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/highlights/embed-poster.webp"><img src="docs/assets/highlights/embed.webp" alt="При встраивании Acoustics чернила внутри рамки уходят в резерв. В меню рамки настраивают сворачивание, затем двойным касанием открывают заметку, прокручивают и сворачивают её." width="100%"></picture>

Дважды коснитесь рамки и выберите **Встраивание → Сделать сворачиваемым**. Подтвердите оба размера. Двойное касание заголовка открывает заметку для чтения, а двойное касание страницы сворачивает её.

<a name="install"></a>

## Установка и обновление

**Переходите с Full?** До включения Community [перенесите настройки, калибровку и горячие клавиши](docs/SWITCHING-EDITIONS.md#смена-редакции). В одном хранилище включайте только одну редакцию.

1. Откройте [карточку в каталоге Obsidian](https://community.obsidian.md/plugins/graphite-community) и нажмите **Add to Obsidian**. Если плагин не появился в приложении, воспользуйтесь ручной установкой ниже.
2. Убедитесь, что перед вами **Graphite Community Edition** от **Allotrope**. Нажмите **«Установить»**, затем **«Включить»**.
3. Щёлкните правой кнопкой по папке в проводнике Obsidian и выберите **«Создать файл Graphite»**.

**Уже пользуетесь Community?** Проверьте обновления в разделе **«Настройки → Сторонние плагины»**. ID остался прежним — `graphite-community`, переносить настройки не нужно. В версии 1.1.3 мастер настройки и Pie-меню лучше сочетаются с темами Obsidian. Также исправили прозрачность комментариев Whisper Ink при скрытии и выделении.

### Ручная установка и обновление

1. Скачайте **`main.js`, `manifest.json` и `styles.css`** из [последнего релиза Community](https://github.com/Allotrope-Labs/graphite-community/releases/latest) или [соберите их из исходников](#сборка-и-проверка).
2. Закройте Obsidian и скопируйте три файла в `<хранилище>/.obsidian/plugins/graphite-community/`. Если папка настроек переименована, используйте её вместо `.obsidian`. При обновлении замените только эти три файла и сохраните `data.json`.
3. Снова откройте Obsidian и включите **Graphite Community Edition** в разделе **«Настройки → Сторонние плагины»**.

**Obsidian Sync Standard:** размер `main.js` превышает лимит в 5 МБ на файл. Устанавливайте и обновляйте Community отдельно на каждом компьютере.

## Поддержать проект

Graphite полностью бесплатен и распространяется под AGPL-3.0-only. Чтобы принести на мобильные устройства нативную высокочастотную работу пера, мне нужны отдельное тестовое оборудование и сосредоточенное время dev-sprint. Подбросьте монетку и добавьте тег платформы в комментарий к переводу, чтобы ускорить важную для вас возможность. Важен каждый вклад. Спасибо, что остаётесь с нами. ::)

<picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/DM-13-Prod/Graphite-Resources/main/output/current/still.webp"><img src="https://raw.githubusercontent.com/DM-13-Prod/Graphite-Resources/main/output/current/loop.webp" alt="Прогресс поддержки направлений Core, Android и iPad" width="100%"></picture>

Поддержка добровольна. Все функции бесплатны. Диаграмму в README загружает браузер из Graphite-Resources на GitHub. Сам плагин Community не запрашивает данные о сборах. Кнопка ниже открывает Lava.top.

| Тег | Направление и цель | Что ускоряет поддержка |
| --- | --- | --- |
| **#Core** | Graphite Major Updates — **$350** | Новые инструменты, процедурные алгоритмы и глубокая доработка Zero-UI. |
| **#Android** | Android Tablet & S-Pen Port — **$1,000** | Оптимизация Android и планшет Samsung со стилусом для тестов. |
| **#iPad** | iPadOS & macOS Port — **$1,500** | Спринт Apple и оборудование iPad с Apple Pencil. |

Пустой комментарий означает общую поддержку: 100% уходит текущему лидирующему направлению, чтобы быстрее закрыть ближайшую цель.

<p align="center"><a href="https://app.lava.top/allotrope?tabId=about"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/support-allotrope-light.svg"><img src="docs/assets/support-allotrope.svg" width="335" alt="Поддержать Allotrope на Lava.top"></picture></a></p>

P.S. Когда все три направления достигнут 100%, они объединятся и откроют следующие аллотропы: **Graphene и Carbyne**.

## Дорожная карта

Работа уже идёт. Поддержка **#Core** ускоряет разработку всех девяти направлений. Сборы **#Android** и **#iPad** дополнительно финансируют перенос и тестирование Graphite на этих платформах.

1. **Оптимизация предпросмотра** рисунков Graphite.
2. **Версия для Android** с поддержкой планшетов и стилусов.
3. **Версия для iPad** с поддержкой Apple Pencil.
4. **Более плавные анимации** меню, инструментов и переходов.
5. **Инструменты для черчения** и расширенные возможности создания и редактирования таблиц от руки.
6. **Встраивание рисунков** `.gph` прямо в заметки Markdown (`.md`).
7. **Экспорт** рисунков в SVG, PDF и PNG.
8. **Импорт** заметок и рисунков из Goodnotes, Nebo, Excalidraw и других приложений для заметок.
9. **Распознавание и удобство работы** — улучшим алгоритмы распознавания и упростим повседневные действия.

<a name="попробуй-туториал"></a>

## Первые три минуты

Завершите настройку и выберите **«Поехали!»** или добавьте туториал позже в разделе **«Гайды и начало работы»**. Лист `Welcome to Graphite!.graphite` доступен без интернета вместе с рукописным Залом славы, котиком-магом и Noti. Кнопка **«Продолжить»** откроет имеющуюся копию. Для замены отредактированного листа понадобится отдельное подтверждение. Обновление слоя Founders не перезаписывает рисунок.

1. Напишите два слова и сделайте паузу. Передвиньте одно слово **Трансформацией**, соедините оба **Скрепкой** и снова разделите **Ножницами**.
2. Удерживайте перо на месте, проведите к сектору Pie и оторвите наконечник. Для перемещения холста зажмите `F9` и двигайте перо в воздухе. `Ctrl` + колесо меняет масштаб, `Esc` отменяет жест.
3. Обведите слово эллипсом, нажмите `F9` → **Ссылка на заметку/файл** и выберите заметку, заголовок, блок или сайт.
4. Нарисуйте прямоугольник и нажмите `F9` → **Встроить заметку**. Пишите поверх заметки прямо в рамке. Исходный Markdown останется прежним.

## Планшет и касания

Выберите профиль устройства в разделе **«Оборудование»**. Для двухкнопочного пера назначьте в драйвере **F9** на нижнюю кнопку и **F8** на верхнюю или измените пару в разделе **«Управление → Планшет и перо»**. На Surface и однокнопочном пере используйте боковую кнопку. Проверьте перо и касания в локальных тестовых полях. Управление мышью описано в [шпаргалке](docs/QUICK_GUIDE.ru.md).

Нажим передают Pointer Events. **Intent Hold** позволяет открыть Pie-menu неподвижным пером, даже если после касания перестали поступать показания давления. Нажим при письме не меняется. Чтобы выключить компенсацию, задайте **Пакеты компенсации → 0**. В Community есть Huion Fix и личная калибровка символов. Отдельный процесс Windows для чтения давления и команды записи для разработчиков доступны в Full.

<a name="storage-and-recovery"></a>

## Хранение и перенос

Обе редакции открывают `.gph` и `.graphite`. В них работают поля, Whisper Ink, Pulse Links, карточки и вставки Markdown. Сохраняйте копии связанных заметок и папки настроек. В [инструкции по восстановлению](docs/format/README.md#восстановление-конспектов) описано, как вернуть копию рядом с оригиналом. Скрытые ответы и комментарии остаются в файле.

**Файлы вне хранилища.** При импорте рисунка или персональной библиотеки образцов Graphite читает выбранный вами JSON-файл через системное окно выбора файлов. Он может находиться за пределами хранилища. Персональные образцы также можно экспортировать в JSON через механизм загрузок. Обработка выполняется локально, файлы не отправляются на сервер.

Новые записи используют **GRPH 2.0 Exact**. Выберите **Compact GRPH** для экономии места или **Full JSON**, чтобы читать изменения в Git. Существующий файл сохраняет свой формат до преобразования. Проверить и экспортировать рисунок можно и [без Obsidian](tools/graphite.py):

```sh
python tools/graphite.py verify Lecture.graphite
python tools/graphite.py export Lecture.graphite --pretty -o Lecture.json
```

<a name="under-the-hood"></a>

## Под капотом

<details><summary><strong>Как штрихи становятся полем · разреженная 2D VDB и воркеры</strong></summary>

Graphite хранит каждый штрих как векторную линию с данными о времени и нажиме. Разреженная сетка объединяет соседние штрихи в поля. Когда вы двигаете поле, вместе с ним перемещаются исходные линии. Сетку можно скрыть. Для пустой части холста не нужна растровая картинка размером со страницу. Фоновый движок, кодек и отрисовка видимых участков могут работать параллельно в локальных воркерах.

</details>
<details><summary><strong>Граф и обратные ссылки · что произойдёт при переименовании заметки?</strong></summary>

Если переименовать заметку в Obsidian, Graphite может обновить ссылки в других рисунках. Ссылки на сайты не создают узлов в графе. Граф, поиск, обратные ссылки и теги используют внутренние интерфейсы Obsidian, которые зависят от версии. Graph Banner и Breadcrumbs необязательны. Если после обновления изменилось отображение, проверьте раздел **«Дополнительно»**.

</details>
<details><summary><strong>Встраивание Markdown · где остаются пометки?</strong></summary>

Obsidian показывает заметку, раздел или блок внутри рамки. Прежние штрихи внутри рамки уходят в резерв, откуда их можно вернуть. Новые пометки остаются в рисунке. Чтобы изменить сам текст, откройте исходную заметку.

</details>

<a name="reviewer-notes"></a>

## Сетевые настройки

Доступ к сети **по умолчанию выключен**. В настроенном хранилище сохраняется прежний выбор. При включённом доступе Graphite проверяет новости `/data/news.json` при запуске и каждые 6 часов, рукописный слой Зала славы `/data/founders.json` — при запуске и каждые 24 часа. Для обоих путей источник — Cloudflare Pages (`https://graphite-resources-dgk.pages.dev`), резервный — GitHub Raw (`https://raw.githubusercontent.com/DM-13-Prod/Graphite-Resources/main`). Сервер видит обычные метаданные HTTPS, включая IP-адрес. Graphite не передаёт рисунки, заметки, пути хранилища, учётные данные и личные образцы.

Отключение отменяет запросы и оставляет последние проверенные копии. Карточки открывают только описание релиза или настройки. Переход по ссылке и загрузка внешнего содержимого в Markdown работают отдельно. [Лимиты и кэш](docs/reviewer-notes/README.md#optional-network-access).

**[Для ревьюеров: доступ к данным и безопасность](docs/reviewer-notes/README.md)** · [Локальные данные](docs/reviewer-notes/README.md#local-work-and-data) · [Интеграции](docs/reviewer-notes/README.md#internal-host-interfaces-and-updates)

## Сборка и проверка

Чтобы воспроизвести релиз, переключитесь на его тег, например `git checkout 1.1.3`. Установите Node.js и Bun и запустите команды из корня репозитория. Оставьте включённой установку опциональных пакетов для вашей платформы: они добавят компилятор **Bun 1.3.14**, даже если глобальная версия Bun новее. Первая проверка сверит файлы из репозитория до пересборки.

```sh
bun install --frozen-lockfile
bun run check:build
bun run build
bun run lint
bun run test
bun run check:build
```

В корне появятся `main.js` и `engine-worker.js`. Воркер, шаблоны, изображения и лицензии уже встроены в `main.js`. В [SOURCE.json](SOURCE.json) указаны исходный коммит, версия сборщика и SHA-256 файлов. Эту копию создаёт экспортёр. Изменения предлагайте в [основном проекте](https://github.com/Allotrope-Labs/graphite).

## Лицензия

[GNU Affero General Public License v3.0-only](LICENSE) · [Сторонние компоненты](docs/THIRD_PARTY_NOTICES.md) · Шрифты README: [Caveat](docs/assets/quick-guide/CAVEAT-LICENSE.txt) · [DM Sans](docs/assets/DM-SANS-LICENSE.txt)

---

<p align="center"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/noti-light.svg"><img src="docs/assets/noti.svg" alt="Noti, кот-талисман Graphite" width="180"></picture><br><em>Check out this cool kitty!</em><br><strong>Crafted with obsession by Allotrope.</strong><br><a href="docs/AUTHORS.md">Авторы</a> · <a href="LICENSE">AGPL-3.0-only</a> · <a href="docs/reviewer-notes/README.md">Безопасность</a></p>
