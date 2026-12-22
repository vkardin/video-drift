<!-- header:start -->
<p align="center"><img src=".github/assets/banner-uk.png" alt="Video Drift: Відео у віконці поверх усього іншого" width="100%"></p>

<p align="center">
<a href="https://chromewebstore.google.com/detail/bphdaamcfgjhecpjhoklmionmhoemocd"><img src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/button-video-drift-chrome-uk.svg" height="46" alt="Chrome"></a>
<a href="https://addons.mozilla.org/firefox/addon/video-drift-floating-player/"><img src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/button-video-drift-firefox-uk.svg" height="46" alt="Firefox"></a>
<a href="https://vkardin.github.io/video-drift/uk/"><img src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/button-video-drift-site-uk.svg" height="46" alt="Сайт"></a>
</p>

<p align="center">Chrome, Edge, Opera, Firefox · безкоштовно · MIT<br>
<a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <b>Українська</b></p>
<!-- header:end -->

Video Drift виносить будь-яке веб-відео у плаваюче вікно поверх інших, поки ви працюєте. Субтитри сайту переїжджають разом із ним, точна секунда зупинки запам'ятовується для кожного відео, а нотатки до кадру вивантажуються в охайний Markdown. Працює на YouTube, Twitch, онлайн-курсах і будь-якому іншому сайті з HTML5-відео. Безкоштовно, без акаунта.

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

## Версія 2.0

Окрема бібліотека: «Продовжити», «Подивитися пізніше», закладки, пошук і фільтр сайтів. Копія JSON об’єднується з наявними даними; видалення в бібліотеці можна скасувати. Мініплеєр запам’ятовує розмір і положення. Додаткові кнопки згортаються; A–B задає початок, кінець і вимикає повтор третім натисканням. У налаштуваннях доступні розмір, тло і відступ субтитрів. Вибір відео працює в поточному фреймі. Дані 1.x зберігаються.

## Репозиторій

| Тека | Що всередині |
|---|---|
| [`extension/`](extension) | Вихідний код розширення (завантаження через `chrome://extensions` → режим розробника → «Завантажити розпаковане») |
| [`docs/`](docs) | Нотатки з підтримки та знімки для README. Сайт живе у [vkardin.github.io](https://github.com/vkardin/vkardin.github.io/tree/main/video-drift) |
| [`store/`](store) | Тексти для магазинів і специфікація графіки |
| [`tools/`](tools) | `build.py` збирає zip для Chrome, Opera і Firefox |

## Приватність

Video Drift не збирає даних і нічого нікуди не надсилає: усе працює на вашому пристрої. [Політика конфіденційності](https://vkardin.github.io/video-drift/privacy.html).

## Зворотний зв’язок і підтримка

- Помилки та ідеї: [GitHub Issues](https://github.com/vkardin/video-drift/issues) або [сторінка зворотного зв’язку](https://vkardin.github.io/video-drift/uk/support.html)
- Програма безкоштовна. Якщо вона вам допомагає, її можна підтримати на [Ko-fi](https://ko-fi.com/vkardin), [Donatello](https://donatello.to/vkardin) або [криптовалютою](https://vkardin.github.io/video-drift/uk/#donate). Зірка тут теж допомагає.

## Ліцензія

[MIT](LICENSE) © vkardin

<!-- project-family:start -->
## Інші програми

<p><a href="https://vkardin.github.io/video-glow/uk/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-video-glow-uk.svg" alt="Video Glow: М’яке світло навколо відео в колір кадру"></a><a href="https://vkardin.github.io/leveler/uk/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-leveler-uk.svg" alt="Leveler: Діалоги чути, вибухи не глушать"></a><a href="https://vkardin.github.io/snapt/uk/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-snapt-uk.svg" alt="Snapt: Скриншот однією клавішею, стрілки одразу поверх"></a><a href="https://vkardin.github.io/koly/uk/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-koly-uk.svg" alt="Коли Є: Коли вимкнуть і коли ввімкнуть світло"></a><a href="https://vkardin.github.io/porih/uk/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-porih-uk.svg" alt="Поріг: Маршрут кур’єра до самих дверей, з кодом домофона"></a><a href="https://vkardin.github.io/blackoutmode/uk/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-blackoutmode-uk.svg" alt="BlackoutMode: Ноутбук доживає до кінця відключення"></a><a href="https://vkardin.github.io/tukk/uk/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-tukk-uk.svg" alt="Tukk: Струснув телефон, засвітився ліхтарик"></a><a href="https://vkardin.github.io/klokko/uk/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-klokko-uk.svg" alt="Klokko: Спокійний годинник, поки телефон заряджається"></a><a href="https://vkardin.github.io/uni-homebot/uk/"><img align="top" width="33.33%" src="https://raw.githubusercontent.com/vkardin/vkardin/main/assets/readme/tile-uni-homebot-uk.svg" alt="UNI: Домашній сервер відповідає в Telegram"></a></p>

<p align="center"><a href="https://vkardin.github.io/uk/">Усі програми</a> · <a href="https://github.com/vkardin">github.com/vkardin</a></p>
<!-- project-family:end -->
