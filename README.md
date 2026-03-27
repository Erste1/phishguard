# 🛡 PhishGuard — Open-Source Threat Scanner

Аналог VirusTotal — сканер фишинга, вредоносных файлов и URL. Работает прямо в браузере.

## ✨ Возможности

- 🔗 **URL / Ссылки** — проверка через VirusTotal (70+ движков), Google Safe Browsing, URLScan.io + локальный анализ
- 📄 **Файлы и документы** — SHA-256 хэш + VirusTotal + эвристический анализ расширений
- 🖼 **Изображения** — проверка файла на вредоносный контент
- 📋 **История сканирований** — хранится локально в браузере
- ⚡ **Работает без API ключей** — автономный эвристический анализ

## 🚀 Запуск

### Локально
```bash
git clone https://github.com/ВАШ_ЛОГИН/phishguard
cd phishguard
# Просто откройте index.html в браузере
open index.html
```

### GitHub Pages (бесплатный хостинг)
1. Загрузите на GitHub
2. Settings → Pages → Source: main branch → `/root`
3. Ваш сайт будет на `https://ВАШ_ЛОГИН.github.io/phishguard`

## 🔑 API Ключи (опционально, но рекомендуется)

API ключи хранятся **только в localStorage** вашего браузера. Никуда не передаются.

| Сервис | Лимит | Ссылка |
|--------|-------|--------|
| VirusTotal | 4 запроса/мин бесплатно | https://www.virustotal.com/gui/sign-in |
| Google Safe Browsing | 10 000/день бесплатно | https://console.cloud.google.com |
| URLScan.io | 100 сканов/час бесплатно | https://urlscan.io/user/signup |

## 🔒 Безопасность проекта на GitHub

### ⚠️ Никогда НЕ делайте:
```
# НИКОГДА не хардкодьте ключи в коде!
const API_KEY = "abc123...";  # ← НЕЛЬЗЯ!
```

### ✅ Правильно (для этого проекта):
- Ключи вводятся пользователем в браузере и хранятся в `localStorage`
- В репозитории нет секретов
- `.gitignore` настроен корректно

### `.gitignore` для этого проекта:
```
.env
.env.local
secrets.js
config.local.js
*.key
```

### Если вы делаете backend (Node.js/Python):
```bash
# Используйте переменные окружения
export VIRUSTOTAL_KEY="ваш_ключ"

# Для GitHub Actions используйте Secrets:
# Settings → Secrets and variables → Actions → New secret
```

### GitHub Security Features (включите бесплатно):
- **Dependabot** — автообновление зависимостей
- **Secret scanning** — автоматически ищет случайно залитые ключи
- **Code scanning** — анализ уязвимостей в коде

Активируйте в `Settings → Security → Code security and analysis`

## 🛠 Технологии

- Чистый HTML5 + CSS3 + Vanilla JS
- Нет зависимостей — нет `npm install`
- Web Crypto API для SHA-256 хэшей
- Работает офлайн (эвристика)

## 📜 Лицензия

MIT — используйте свободно.
