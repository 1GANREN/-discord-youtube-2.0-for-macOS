RU
## Настройка
**Перед использованием ОБЯЗАТЕЛЬНО откройте файл `vpn-discord-youtube-2.0.app` и измените эти настройки:**

### Основные настройки (в начале файла):
```applescript
property checkInterval : 10          -- Интервал проверки в секундах (активное состояние)
property vpnName : "Streisand"       -- ⚠️ ЗАМЕНИТЕ на имя вашего VPN-подключения
property sleepCheckInterval : 60     -- Интервал проверки в спящем режиме (секунды)
```

### Где посмотреть имя VPN:
1. Откройте **Системные настройки** → **Сеть**
2. Найдите ваше VPN-подключение в списке слева
3. Скопируйте точное название и вставьте в `vpnName`

### Требуемые разрешения:
После запуска дать разрешения в:
- **Системные настройки** → **Защита и безопасность** → **Конфиденциальность**
- Добавить скрипт в:
  - **Автоматизация** (System Events, Safari)
  - **Универсальный доступ**

**Запуск:** Откройте файл в "Редакторе скриптов" и нажмите ▶️

EN
## Setup
**BEFORE using, open `vpn-discord-youtube-2.0.app` and change these settings:**

### Main settings (at top of file):
```applescript
property checkInterval : 10          -- Check interval in seconds (active state)
property vpnName : "Streisand"       -- ⚠️ REPLACE with your VPN connection name
property sleepCheckInterval : 60     -- Check interval in sleep mode (seconds)
```

### How to find VPN name:
1. Open **System Preferences** → **Network**
2. Find your VPN connection in the left list
3. Copy exact name and paste into `vpnName`

### Required permissions:
After running, grant permissions in:
- **System Preferences** → **Security & Privacy** → **Privacy**
- Add script to:
  - **Automation** (System Events, Safari)
  - **Accessibility**

**Run:** Open file in "Script Editor" and press ▶️
