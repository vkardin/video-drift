<!-- header:start -->
<p align="center"><img src=".github/assets/banner-ru.png" alt="Video Drift: Видео в окошке поверх всего остального" width="100%"></p>

<p align="center">
<a href="https://chromewebstore.google.com/detail/bphdaamcfgjhecpjhoklmionmhoemocd"><img src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/button-video-drift-chrome-ru.svg" height="46" alt="Chrome"></a>
<a href="https://addons.mozilla.org/firefox/addon/video-drift-floating-player/"><img src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/button-video-drift-firefox-ru.svg" height="46" alt="Firefox"></a>
<a href="https://vkardin.github.io/video-drift/ru/"><img src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/button-video-drift-site-ru.svg" height="46" alt="Сайт"></a>
</p>

<p align="center">Chrome, Edge, Opera, Firefox · бесплатно · MIT<br>
<a href="README.md">English</a> · <b>Русский</b> · <a href="README.uk.md">Українська</a></p>
<!-- header:end -->

Video Drift выносит любое веб-видео в плавающее окно поверх остальных, пока вы работаете. Субтитры сайта переезжают вместе с ним, точная секунда остановки запоминается для каждого видео, а заметки к кадру выгружаются в аккуратный Markdown. Работает на YouTube, Twitch, онлайн-курсах и любом другом сайте с HTML5-видео. Бесплатно, без аккаунта.

## Установка

- **Chrome, Edge, Brave, Opera:** [Chrome Web Store](https://chromewebstore.google.com/detail/bphdaamcfgjhecpjhoklmionmhoemocd)
- **Firefox:** [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/video-drift-floating-player/)
- **Вручную:** zip для Chrome и Firefox на странице [Releases](../../releases). Chrome: распакуйте, откройте `chrome://extensions`, включите режим разработчика, нажмите «Загрузить распакованное». Firefox: `about:debugging` → «Загрузить временное дополнение»

## Возможности

- Плавающее окно со своими кнопками (Document Picture-in-Picture), нативный PiP как запасной вариант или мини-плеер поверх страницы
- Субтитры сайта (YouTube, Netflix, Video.js, Plyr, JW Player и другие) остаются с видео
- Запоминает позицию каждого видео и предлагает «Продолжить с 12:34?»
- Закладки с заметками к кадру; экспорт одного видео или всего сразу в Markdown для Obsidian или Notion
- Ссылка, которая открывает видео на текущей секунде
- Полоса перемотки, скорость 0.25×–4×, пресеты громкости и горячие клавиши прямо в плеере
- Режим тени: прозрачность 30–100% для мини-плеера поверх страницы
- Выбор кнопок плеера; English, Русский, Українська; светлый и тёмный попап

### Библиотека просмотра (1.4)

- **Продолжить**: последние недосмотренные видео с прогрессом и переходом к сохранённому моменту. История хранится на устройстве: можно удалить видео, очистить список или отключить сохранение в настройках.
- **Закладки**: общая коллекция с поиском по видео, сайту и заметкам, редактированием заметок и экспортом Markdown. Доступна даже на вкладке без видео.

### Горячие клавиши

| Действие | Клавиши |
|---|---|
| Вынести видео / вернуть | <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> на странице |
| Быстрее / медленнее | <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>.</kbd> / <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>,</kbd> |
| Закладка на текущий момент | <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> |
| В плавающем окне | <kbd>Пробел</kbd>, <kbd>←</kbd>/<kbd>→</kbd> ±5 с, <kbd>&lt;</kbd>/<kbd>&gt;</kbd> скорость |

## Версия 2.0

Отдельная библиотека: «Продолжить», «Посмотреть позже», закладки, поиск и фильтр сайтов. Копия JSON объединяется с существующими данными; удаление в библиотеке можно отменить. Мини-плеер запоминает размер и положение. Дополнительные кнопки сворачиваются; A–B задаёт начало, конец и отключает повтор третьим нажатием. В настройках доступны размер, фон и отступ субтитров. Выбор видео работает в текущем фрейме. Данные 1.x сохраняются.

## Репозиторий

| Папка | Что внутри |
|---|---|
| [`extension/`](extension) | Исходники расширения (загрузка через `chrome://extensions` → режим разработчика → «Загрузить распакованное») |
| [`docs/`](docs) | Заметки по поддержке и скриншоты для README. Сайт живёт в [vkardin.github.io](https://github.com/vkardin/vkardin.github.io/tree/main/video-drift) |
| [`store/`](store) | Тексты для магазинов и спецификация графики |
| [`tools/`](tools) | `build.py` собирает zip для Chrome, Opera и Firefox |

## Приватность

Video Drift не собирает данные и ничего никуда не отправляет: всё работает на вашем устройстве. [Политика конфиденциальности](https://vkardin.github.io/video-drift/privacy.html).

## Обратная связь и поддержка

- Ошибки и идеи: [GitHub Issues](https://github.com/vkardin/video-drift/issues) или [страница обратной связи](https://vkardin.github.io/video-drift/ru/support.html)
- Программа бесплатная. Если она вам помогает, её можно поддержать на [Ko-fi](https://ko-fi.com/vkardin), [Donatello](https://donatello.to/vkardin) или [криптовалютой](https://vkardin.github.io/video-drift/ru/#donate). Звезда здесь тоже помогает.

## Лицензия

[MIT](LICENSE) © vkardin

<!-- project-family:start -->
## Другие программы

<p><a href="https://vkardin.github.io/video-glow/ru/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-video-glow-ru.svg" alt="Video Glow: Мягкий свет вокруг видео в цвет кадра"></a><a href="https://vkardin.github.io/leveler/ru/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-leveler-ru.svg" alt="Leveler: Диалоги слышно, взрывы не оглушают"></a><a href="https://vkardin.github.io/snapt/ru/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-snapt-ru.svg" alt="Snapt: Скриншот одной клавишей, стрелки сразу поверх"></a><a href="https://vkardin.github.io/koly/ru/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-koly-ru.svg" alt="Коли Є: Когда выключат и когда включат свет"></a><a href="https://vkardin.github.io/porih/ru/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-porih-ru.svg" alt="Поріг: Маршрут курьера до самой двери, с кодом домофона"></a><a href="https://vkardin.github.io/blackoutmode/ru/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-blackoutmode-ru.svg" alt="BlackoutMode: Ноутбук доживает до конца отключения"></a><a href="https://vkardin.github.io/tukk/ru/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-tukk-ru.svg" alt="Tukk: Встряхнул телефон, загорелся фонарик"></a><a href="https://vkardin.github.io/klokko/ru/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-klokko-ru.svg" alt="Klokko: Спокойные часы, пока телефон заряжается"></a><a href="https://vkardin.github.io/uni-homebot/ru/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-uni-homebot-ru.svg" alt="UNI: Домашний сервер отвечает в Telegram"></a></p>

<p align="center"><a href="https://vkardin.github.io/ru/">Все программы</a> · <a href="https://github.com/vkardin">github.com/vkardin</a></p>
<!-- project-family:end -->
