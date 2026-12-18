<p align="center"><img src=".github/assets/banner-uk.png" alt="Video Drift: Відео у віконці поверх усього іншого" width="100%"></p>

<h1 align="center">Video Drift</h1>

<p align="center"><b>Плаваючий відеоплеєр, який пам'ятає, де ви зупинилися</b><br>
<a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · Українська</p>

<p align="center">
<a href="https://chromewebstore.google.com/detail/bphdaamcfgjhecpjhoklmionmhoemocd"><img alt="Chrome Web Store" src="https://img.shields.io/chrome-web-store/v/bphdaamcfgjhecpjhoklmionmhoemocd?label=Chrome&logo=googlechrome&logoColor=white"></a>
<a href="https://addons.mozilla.org/firefox/addon/video-drift-floating-player/"><img alt="Firefox" src="https://img.shields.io/amo/v/video-drift-floating-player?label=Firefox&logo=firefoxbrowser&logoColor=white"></a>
<a href="https://vkardin.github.io/video-drift/"><img alt="Website" src="https://img.shields.io/badge/site-vkardin.github.io%2Fvideo--drift-222"></a>
<a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

Video Drift виносить будь-яке веб-відео у плаваюче вікно поверх інших, поки ви працюєте. Субтитри сайту переїжджають разом із ним, точна секунда зупинки запам'ятовується для кожного відео, а нотатки до кадру вивантажуються в охайний Markdown. Працює на YouTube, Twitch, онлайн-курсах і будь-якому іншому сайті з HTML5-відео. Безкоштовно, без акаунта.

## Версія 2.0

Окрема бібліотека: «Продовжити», «Подивитися пізніше», закладки, пошук і фільтр сайтів. Копія JSON об’єднується з наявними даними; видалення в бібліотеці можна скасувати. Мініплеєр запам’ятовує розмір і положення. Додаткові кнопки згортаються; A–B задає початок, кінець і вимикає повтор третім натисканням. У налаштуваннях доступні розмір, тло і відступ субтитрів. Вибір відео працює в поточному фреймі. Дані 1.x зберігаються.

## Встановлення

- **Chrome, Edge, Brave, Opera:** [Chrome Web Store](https://chromewebstore.google.com/detail/bphdaamcfgjhecpjhoklmionmhoemocd)
- **Firefox:** [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/video-drift-floating-player/)
- **Вручну:** zip для Chrome і Firefox на сторінці [Releases](../../releases). Chrome: розпакуйте, відкрийте `chrome://extensions`, увімкніть режим розробника, натисніть «Завантажити розпаковане». Firefox: `about:debugging` → «Завантажити тимчасовий додаток»

## Можливості

- Плаваюче вікно з власними кнопками (Document Picture-in-Picture), нативний PiP як запасний варіант або міні-плеєр поверх сторінки
- Субтитри сайту (YouTube, Netflix, Video.js, Plyr, JW Player та інші) залишаються з відео
- Запам'ятовує позицію кожного відео й пропонує «Продовжити з 12:34?»
- Закладки з нотатками до кадру; експорт одного відео або всього одразу в Markdown для Obsidian чи Notion
- Посилання, що відкриває відео на поточній секунді
- Смуга перемотування, швидкість 0.25×–4×, пресети гучності й гарячі клавіші просто в плеєрі
- Режим тіні: прозорість 30–100% для міні-плеєра поверх сторінки
- Вибір кнопок плеєра; English, Русский, Українська; світлий і темний попап

### Бібліотека перегляду (1.4)

- **Продовжити**: останні недодивлені відео з прогресом і переходом до збереженого моменту. Історія зберігається на пристрої: можна видалити відео, очистити список або вимкнути збереження в налаштуваннях.
- **Закладки**: спільна колекція з пошуком за відео, сайтом і нотатками, редагуванням нотаток та експортом Markdown. Доступна навіть на вкладці без відео.

### Гарячі клавіші

| Дія | Клавіші |
|---|---|
| Винести відео / повернути | <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> на сторінці |
| Швидше / повільніше | <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>.</kbd> / <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>,</kbd> |
| Закладка на поточний момент | <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> |
| У плаваючому вікні | <kbd>Пробіл</kbd>, <kbd>←</kbd>/<kbd>→</kbd> ±5 с, <kbd>&lt;</kbd>/<kbd>&gt;</kbd> швидкість |

## Приватність

Video Drift не збирає даних і нічого нікуди не надсилає: усе працює на вашому пристрої. [Політика конфіденційності](https://vkardin.github.io/video-drift/privacy.html).

## Зворотний зв'язок і підтримка

- Ідеї та помилки: [сторінка зворотного зв'язку](https://vkardin.github.io/video-drift/support.html) або [GitHub Issues](../../issues/new/choose)
- Підтримати проєкт криптовалютою: [https://vkardin.github.io/video-drift/#donate](https://vkardin.github.io/video-drift/#donate)

## Репозиторій

| Тека | Що всередині |
|---|---|
| [`extension/`](extension) | Вихідний код розширення (завантаження через `chrome://extensions` → режим розробника → «Завантажити розпаковане») |
| [`docs/`](docs) | Нотатки з підтримки та знімки для README. Сайт живе у [vkardin.github.io](https://github.com/vkardin/vkardin.github.io/tree/main/video-drift) |
| [`store/`](store) | Тексти для магазинів і специфікація графіки |
| [`tools/`](tools) | `build.py` збирає zip для Chrome і Firefox |


## Ліцензія

[MIT](LICENSE) © vkardin

<!-- project-family:start -->

[**vkardin / tools — каталог усіх проєктів ↗**](https://vkardin.github.io/)
## Інші інструменти від vkardin

| Проєкт | Опис |
| --- | --- |
| **[Video Glow](https://vkardin.github.io/video-glow/)** | Підсвічування навколо відео в колір кадру. М’яке світло, LED-стрічка й колір кімнати. [GitHub](https://github.com/vkardin/video-glow) |
| **[Leveler](https://vkardin.github.io/leveler/)** | Рівна гучність, розбірливі діалоги, еквалайзер і керування швидкістю. [GitHub](https://github.com/vkardin/leveler) |
| **[Snapt](https://vkardin.github.io/snapt/)** | Знімки екрана, стрілки й підписи. Застосунок для Windows, macOS та Linux і розширення браузера. [GitHub](https://github.com/vkardin/snapt) |
| **[Коли Є](https://vkardin.github.io/koly/uk/)** | Графіки відключень світла для всіх областей України: статус зараз, зворотний відлік, сьогодні й завтра. Віджет для Windows. [GitHub](https://github.com/vkardin/koly) |
| **[BlackoutMode](https://vkardin.github.io/blackoutmode/uk/)** | Ноутбук доживає до кінця відключення світла: знижує споживання, рахує, на скільки вистачить батареї та павербанка. Windows. [GitHub](https://github.com/vkardin/blackoutmode) |
| **[Tukk](https://vkardin.github.io/tukk/uk/)** | Жести телефоном для щоденних дій: струсити для ліхтарика, перевернути для тиші. Android. [GitHub](https://github.com/vkardin/tukk) |
| **[UNI](https://vkardin.github.io/uni-homebot/)** | Домашній сервер у Telegram: застосунки, моніторинг, сповіщення й мінізастосунок. [GitHub](https://github.com/vkardin/uni-homebot) |

[github.com/vkardin](https://github.com/vkardin) · Незалежні інструменти · відкритий код
<!-- project-family:end -->
