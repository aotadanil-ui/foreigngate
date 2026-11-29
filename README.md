![ForeignGate](banner.png)

# ForeignGate

Быстрый настольный маршрутизатор и AI-шлюз для Windows (.NET 9 WPF + системный трей) с автоматическим сбором/проверкой зарубежных узлов, защитой от утечек IP/DNS, живым монитором соединений и автообновлением через GitHub Releases.

Репозиторий обновлений: [`aotadanil-ui/foreigngate`](https://github.com/aotadanil-ui/foreigngate/releases)

## Скачать и запустить

1. Скачайте последний **`ForeignGate.exe`** со страницы [Releases](https://github.com/aotadanil-ui/foreigngate/releases/latest).
2. Запустите файл — конфиги и кэш автоматически хранятся в `%LOCALAPPDATA%\ForeignGate` (рядом с программой на Рабочем столе не создаётся лишних файлов; для переносимого режима можно положить рядом пустой файл `portable.txt`).

## Основные возможности

- **3 режима маршрутизации и 4 профиля в 1 клик**: **Весь трафик (Зарубежный IP)**, **Умный сплит** и **Только DPI-обход (TLS SNI split)** + сценарии **🎮 Игры**, **📺 YouTube**, **🤖 ИИ**, **🛡️ Макс**.
- **24 заблокированных/ограниченных в РФ сервиса**: YouTube, Discord, Instagram, X, Telegram, ChatGPT, Google Gemini, Claude, Spotify, Steam, Figma, GitHub и др. — включение и отключение в 1 клик на вкладке **«Сервисы»** с мгновенным сбросом старых соединений.
- **Живой трафик и правила в 1 клик**: просмотр доменов, маршрутов и объёма трафика в реальном времени с кнопками **«Прокси»** / **«Напрямую»** прямо в строке.
- **AdBlock и шифрованный DNS-over-HTTPS (DoH)**: встроенная блокировка рекламы/трекеров (`99` доменов) и DoH-резолвинг через **Cloudflare**, **Google** или **Quad9**.
- **Speedtest и живая диагностика**: проверка 8 сервисов через шлюз и замер реальной скорости скачивания в Мбит/с.
- **Wi-Fi / LAN раздача**: доступ для iPhone, Android и Smart TV через локальный адрес ПК в 1 тумблер.
- **Интеграция с Windows и автообновление**: автозапуск с Windows, тихий старт в трей, глобальные хоткеи (`Ctrl+Alt+F` / `Ctrl+Alt+S`), авто-восстановление Watchdog после сна и смены Wi-Fi, 4 темы оформления (**Obsidian**, **Amoled**, **Emerald**, **CyberViolet**) и бэкап всех настроек в `.fgbackup.json`.

## Требования

- Windows 10 / 11 (x64)
- [.NET 9 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/9.0) (или .NET 9 SDK для сборки из исходников)

## Локальная сборка

Запустите `build_app.bat`. Скрипт соберёт однофайловый `ForeignGate.exe` во временную папку `%TEMP%\ForeignGate_Publish` (без блокировок OneDrive) и подготовит комплект релиза в `release_out\`:

- `release_out\ForeignGate.exe`
- `release_out\SHA256SUMS.txt`
