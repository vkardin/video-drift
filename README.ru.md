<p align="center"><img src=".github/assets/banner-ru.png" alt="Video Drift: Видео в окошке поверх всего остального" width="100%"></p>

<h1 align="center">Video Drift</h1>

<p align="center"><b>Плавающий видеоплеер, который помнит, где вы остановились</b><br>
<a href="README.md">English</a> · Русский · <a href="README.uk.md">Українська</a></p>

<p align="center">
<a href="https://chromewebstore.google.com/detail/bphdaamcfgjhecpjhoklmionmhoemocd"><img alt="Chrome Web Store" src="https://img.shields.io/chrome-web-store/v/bphdaamcfgjhecpjhoklmionmhoemocd?label=Chrome&logo=googlechrome&logoColor=white"></a>
<a href="https://addons.mozilla.org/firefox/addon/video-drift-floating-player/"><img alt="Firefox" src="https://img.shields.io/amo/v/video-drift-floating-player?label=Firefox&logo=firefoxbrowser&logoColor=white"></a>
<a href="https://vkardin.github.io/video-drift/"><img alt="Website" src="https://img.shields.io/badge/site-vkardin.github.io%2Fvideo--drift-222"></a>
<a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

Video Drift выносит любое веб-видео в плавающее окно поверх остальных, пока вы работаете. Субтитры сайта переезжают вместе с ним, точная секунда остановки запоминается для каждого видео, а заметки к кадру выгружаются в аккуратный Markdown. Работает на YouTube, Twitch, онлайн-курсах и любом другом сайте с HTML5-видео. Бесплатно, без аккаунта.

## Версия 2.0

Отдельная библиотека: «Продолжить», «Посмотреть позже», закладки, поиск и фильтр сайтов. Копия JSON объединяется с существующими данными; удаление в библиотеке можно отменить. Мини-плеер запоминает размер и положение. Дополнительные кнопки сворачиваются; A–B задаёт начало, конец и отключает повтор третьим нажатием. В настройках доступны размер, фон и отступ субтитров. Выбор видео работает в текущем фрейме. Данные 1.x сохраняются.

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

## Приватность

Video Drift не собирает данные и ничего никуда не отправляет: всё работает на вашем устройстве. [Политика конфиденциальности](https://vkardin.github.io/video-drift/privacy.html).

## Обратная связь и поддержка

- Идеи и ошибки: [страница обратной связи](https://vkardin.github.io/video-drift/support.html) или [GitHub Issues](../../issues/new/choose)
- Поддержать проект криптовалютой: [https://vkardin.github.io/video-drift/#donate](https://vkardin.github.io/video-drift/#donate)

## Репозиторий

| Папка | Что внутри |
|---|---|
| [`extension/`](extension) | Исходники расширения (загрузка через `chrome://extensions` → режим разработчика → «Загрузить распакованное») |
| [`docs/`](docs) | Заметки по поддержке и скриншоты для README. Сайт живёт в [vkardin.github.io](https://github.com/vkardin/vkardin.github.io/tree/main/video-drift) |
| [`store/`](store) | Тексты для магазинов и спецификация графики |
| [`tools/`](tools) | `build.py` собирает zip для Chrome и Firefox |


## Лицензия

[MIT](LICENSE) © vkardin

<!-- project-family:start -->

[**vkardin / tools — каталог всех проектов ↗**](https://vkardin.github.io/)
## Другие инструменты от vkardin

| Проект | Описание |
| --- | --- |
| **[Video Glow](https://vkardin.github.io/video-glow/)** | Подсветка вокруг видео в цвет кадра. Мягкое свечение, LED-лента и цвет комнаты. [GitHub](https://github.com/vkardin/video-glow) |
| **[Leveler](https://vkardin.github.io/leveler/)** | Ровная громкость, разборчивые диалоги, эквалайзер и управление скоростью. [GitHub](https://github.com/vkardin/leveler) |
| **[Snapt](https://vkardin.github.io/snapt/)** | Скриншоты, стрелки и подписи. Приложение для Windows, macOS и Linux и расширение браузера. [GitHub](https://github.com/vkardin/snapt) |
| **[Коли Є](https://vkardin.github.io/koly/ru/)** | Графики отключений света по всем областям Украины: статус сейчас, обратный отсчёт, сегодня и завтра. Виджет для Windows. [GitHub](https://github.com/vkardin/koly) |
| **[BlackoutMode](https://vkardin.github.io/blackoutmode/ru/)** | Ноутбук доживает до конца отключения света: снижает расход, считает, на сколько хватит батареи и павербанка. Windows. [GitHub](https://github.com/vkardin/blackoutmode) |
| **[Tukk](https://vkardin.github.io/tukk/ru/)** | Жесты телефоном для повседневных действий: встряхнуть для фонарика, перевернуть для тишины. Android. [GitHub](https://github.com/vkardin/tukk) |
| **[UNI](https://vkardin.github.io/uni-homebot/)** | Домашний сервер в Telegram: приложения, мониторинг, уведомления и мини-приложение. [GitHub](https://github.com/vkardin/uni-homebot) |

[github.com/vkardin](https://github.com/vkardin) · Независимые инструменты · открытый код
<!-- project-family:end -->
