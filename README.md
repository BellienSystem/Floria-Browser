<div align="center">
  <img src="media/floria.png" width="82" alt="">
  <h1>Floria Browser</h1>
  <p>Браузер для Windows и Linux, который запоминает открытые вкладки и помогает собрать их в наборы для работы, учёбы и игр.</p>
  <p><a href="https://github.com/BellienSystem/Floria-Browser/releases/latest/download/FloriaSetup.exe"><img src="https://img.shields.io/badge/Windows_x64-1.1-65dbff?style=for-the-badge&labelColor=10263b" alt="Скачать для Windows"></a> <a href="https://github.com/BellienSystem/Floria-Browser/releases/latest/download/Floria-Linux-x86_64.tar.xz"><img src="https://img.shields.io/badge/Ubuntu_x64-1.1-91ead3?style=for-the-badge&labelColor=10263b" alt="Скачать архив для Ubuntu"></a> <a href="https://github.com/BellienSystem/Floria-Browser/releases/download/v1.1-build.1/floria-bin-1.1-1-x86_64.pkg.tar.zst"><img src="https://img.shields.io/badge/Arch_Linux-1.1-1793d1?style=for-the-badge&labelColor=10263b" alt="Пакет для Arch Linux"></a></p>
  <p><a href="https://github.com/BellienSystem/Floria-Browser/releases/download/android-1.0-beta7/Floria-Android.apk"><img src="https://img.shields.io/badge/Android_9+-1.0_Beta_7-70deff?style=for-the-badge&labelColor=10263b" alt="Скачать APK для Android"></a></p>
  <p><b>Floria 1.1</b>　·　Русский интерфейс</p>
  <p><a href="#start">Установка</a>　·　<a href="#features">Возможности</a>　·　<a href="#shortcuts">Клавиши</a>　·　<a href="#updates">Обновления</a>　·　<a href="https://github.com/BellienSystem/Floria-Browser/issues">Сообщить об ошибке</a></p>
</div>

> На ПК при каждом обычном запуске открывается [Floria Browser](https://t.me/floriabrowser). Для канала есть отдельный переключатель в настройках. При первом обычном запуске после загрузки системы Floria открывает [brokkeccdev](https://t.me/brokkeccdev) и [Brokkecc](https://t.me/Brokkecc). Чтобы отключить это, снимите флажок «Открывать каналы Brokke при первом запуске после включения ПК» в настройках Floria.

![Стартовая страница Floria с темой Сумерки](media/home.png)

<a id="start"></a>
## Android 9 и новее

[Скачать Floria 1.0 Beta 7 для Android](https://github.com/BellienSystem/Floria-Browser/releases/download/android-1.0-beta7/Floria-Android.apk) · [Описание и SHA-256](https://github.com/BellienSystem/Floria-Browser/releases/tag/android-1.0-beta7)

Откройте APK на телефоне. Для работы нужен Android System WebView. Удерживайте счётчик вкладок, чтобы открыть новую вкладку. В меню ⋮ доступны загрузки, история, AdBlock и поиск по странице. В настройках можно выбрать цвет, стиль часов и обои.

Для скачивания файлов нужна прямая HTTP(S)-ссылка без авторизации через cookie. Вкладки можно просматривать в виде карточек и возвращать последнюю закрытую страницу. При переключении открытые страницы остаются в памяти до выгрузки или завершения процесса. Для приватного просмотра выберите «Инкогнито» в меню. Завершайте сеанс верхней кнопкой. Скачанные файлы остаются на устройстве. Запуск на устройстве ещё не проверен. Далее описана версия для ПК.

## Linux x86_64 · AppImage

[Скачать Floria-x86_64.AppImage](https://github.com/BellienSystem/Floria-Browser/releases/latest/download/Floria-x86_64.AppImage)

В папке загрузки выполните

```sh
chmod +x Floria-x86_64.AppImage
./Floria-x86_64.AppImage
```

Если FUSE недоступен, запустите `./Floria-x86_64.AppImage --appimage-extract-and-run`.

## Ubuntu и другие дистрибутивы Linux x86_64

[Скачайте архив](https://github.com/BellienSystem/Floria-Browser/releases/latest/download/Floria-Linux-x86_64.tar.xz) и откройте терминал в папке загрузки. Нужна система с glibc и GTK 3.

```sh
tar -xf Floria-Linux-x86_64.tar.xz
cd Floria
./floria
```

Команда `./install.sh` добавляет браузер в меню приложений текущего пользователя. Запускайте без sudo. Профиль хранится в `~/.config/floria/profile`, приложение в `~/.local/share/floria`. Поддерживаются переменные XDG_CONFIG_HOME и XDG_DATA_HOME.

При обновлении закройте Floria, распакуйте свежий архив в новую папку и повторите установку. После проверки можно удалить предыдущий каталог сборки. [Проверка пакета на Ubuntu](https://github.com/BellienSystem/Floria-Browser/actions/workflows/linux.yml).

## Arch Linux x86_64

[Скачать пакет для pacman](https://github.com/BellienSystem/Floria-Browser/releases/download/v1.1-build.1/floria-bin-1.1-1-x86_64.pkg.tar.zst) · [Контрольные суммы](https://github.com/BellienSystem/Floria-Browser/releases/download/v1.1-build.1/SHA256SUMS-Arch.txt) · [PKGBUILD](arch/PKGBUILD)

Сохраните пакет и файл контрольных сумм в одну папку. Выполните в ней команды ниже.

```sh
sha256sum --check --ignore-missing SHA256SUMS-Arch.txt
sudo pacman -U ./floria-bin-1.1-1-x86_64.pkg.tar.zst
floria
```

Пакет распространяется через GitHub Releases. Для обновления скачайте следующий пакет и установите его через `pacman -U`. Для удаления выполните `sudo pacman -R floria-bin`. Профиль остаётся в личном каталоге. Версия из архива Ubuntu и пакет Arch используют один профиль, поэтому перед переходом закройте все окна Floria.

## Windows x64

[Скачать автономный установщик для Windows 10 и 11 x64](https://github.com/BellienSystem/Floria-Browser/releases/latest/download/FloriaSetup-Offline.exe). Внутри уже есть движок. Установка работает без интернета и tar.exe. На Windows 10 запуск отдельно не проверялся.

> **Уже установлена предыдущая сборка 1.0?** Сборки 1–3 обновляются вручную. Начиная со сборки 4 проверка учитывает и номер сборки. Закройте браузер и запустите [новый установщик](https://github.com/BellienSystem/Floria-Browser/releases/latest/download/FloriaSetup.exe) поверх прежней установки в той же папке. Профиль Gecko хранится отдельно.

1. [Скачайте FloriaSetup.exe](https://github.com/BellienSystem/Floria-Browser/releases/latest/download/FloriaSetup.exe). Установщик весит около 4,8 МиБ. Для загрузки движка с сервера Mozilla понадобится ещё около 94 МиБ трафика.
2. Закройте запущенную Floria. Выберите папку установки и при желании добавьте ярлык на рабочий стол. Выбор браузера по умолчанию подтверждается в параметрах Windows.
3. Откройте **Настройки → Импорт данных**. Мастер покажет доступные браузеры и типы данных.

Для облегчённого установщика нужна 64-разрядная Windows с системной утилитой tar.exe, поддерживающей распаковку 7z. Сборка проверялась на Windows 11 x64. Установщик не подписан сертификатом Windows. [Контрольная сумма SHA-256](https://github.com/BellienSystem/Floria-Browser/releases/latest/download/SHA256SUMS.txt) опубликована рядом с выпуском.

> **Переход с WebView2.** Для первого перехода с WebView2 запустите установщик вручную. Версия 1.1 использует отдельный профиль Gecko. Автоматического переноса старого профиля WebView2 нет. Если вы тестировали Floria Gecko, ваш профиль сохранится.

<a id="features"></a>
Клиенты Gecko 1.2 увидят в настройках переходное обновление 1.3. После установки номер выпуска в браузере будет **1.1**.

## Что умеет Floria

**Освободите память во время просмотра.** Модуль на Rust выбирает время выгрузки фоновых страниц YouTube. При загрузке ОЗУ от 85%, оценке Gecko от 2 ГиБ или 40 процессах и более он сокращает ожидание.

| Вкладки YouTube в фоне | Обычно | При высокой нагрузке |
| --- | --- | --- |
| Один или два ролика | 90 с | 20 с |
| Три ролика и более | 30 с | 20 с |
| Главная страница и поиск | 3 мин | 1 мин |

Floria проверяет вкладки каждые 10 секунд. При возврате страница загружается заново, позиция видео может сброситься. В разделе «Производительность» можно отключить экономию или исключить текущую вкладку.

**Продолжайте с того же места.** Закройте окно с несколькими вкладками без дополнительного вопроса. При следующем запуске Floria восстановит обычный сеанс. Приватные вкладки не сохраняются. Отключить восстановление можно в настройках.

**Соберите рабочий набор.** Откройте «Мою полку» на боковой панели и сохраните вкладки под одним именем. При восстановлении фоновые страницы загружаются по мере открытия. Отдельные статьи можно отложить в «Читать позже».

**Держите две страницы рядом.** Разделите окно, чтобы читать документацию и сверяться с примером. Для спокойной работы включите «Фокус» на 15, 25 или 50 минут. Клавиша Esc вернёт обычный вид и звук остальных вкладок.

**Настройте браузер под себя.** Выберите одну из семи тем или свои обои, поменяйте цвет, размытие и размер плиток. Режим Game добавляет контрастные рамки. Параметры экономии памяти находятся в разделе «Производительность».

![Режим Game и выбор темы в Floria](media/game.png)

**Добавьте расширения.** Откройте каталог со звёздочки на боковой панели. Значки установленных дополнений можно закрепить у адресной строки. Для управления расширениями нажмите значок пазла.

<a id="shortcuts"></a>
## Полезные клавиши

| Сочетание | Действие |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>K</kbd> | Искать среди вкладок, закладок, истории и команд |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>A</kbd> | Найти вкладку, закрепить её или выключить звук |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Space</kbd> | Вернуться к предыдущей вкладке |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> | Разделить окно или убрать разделение |
| <kbd>Ctrl</kbd> + <kbd>J</kbd> | Посмотреть загрузки сеанса |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>T</kbd> | Вернуть закрытую вкладку |

<a id="updates"></a>
## Как обновляться

Откройте **Настройки → Обновления**. Автоматическая проверка включена по умолчанию. При выходе новой версии появятся описание изменений и кнопка загрузки. Установка начинается по вашему выбору.

Floria получает сведения о выпусках из [Floria-Updates](https://github.com/BellienSystem/Floria-Updates), проверяет подпись манифеста и сверяет SHA-256 установщика. Обновления движка поставляются вместе с выпусками Floria.

<details>
<summary>Посмотреть окно проверки обновлений</summary>

![Проверка обновлений Floria](media/updates.png)

</details>

---

Floria — независимый проект на базе Gecko. Выпуск 1.1 использует движок 162.0.1. Компоненты Mozilla распространяются на условиях [MPL 2.0](https://www.mozilla.org/MPL/2.0/). [Исходный код движка](https://archive.mozilla.org/pub/firefox/releases/162.0.1/source/) и сведения о лицензиях доступны также через страницу <code>about:license</code>.
