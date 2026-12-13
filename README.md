# ✨ AuraTab - Modern New Tab Extension

**Available in multiple languages / Disponible en plusieurs langues**

## 🌍 Documentation

Choose your language / Choisissez votre langue / Выберите ваш язык / Elige tu idioma / 选择您的语言

All documentation organized in language folders under `/docs/`:

- 🇬🇧 [English - /docs/en/](docs/en/README.md)
- 🇫🇷 [Français - /docs/fr/](docs/fr/README.md)
- 🇷🇺 [Русский - /docs/ru/](docs/ru/README.md)
- 🇪🇸 [Español - /docs/es/](docs/es/README.md)
- 🇨🇳 [中文 - /docs/zh/](docs/zh/README.md)

---

## 📋 Quick Start / Démarrage Rapide

### English
Transform your New Tab page with a modern, feature-rich interface. Track weather, time zones, and customize your browsing experience. Read [/docs/en/README.md](docs/en/README.md) for full documentation.

### Français
Transformez votre page Nouvel Onglet avec une interface moderne et riche en fonctionnalités. Suivez la météo, les fuseaux horaires et personnalisez votre expérience de navigation. Lisez [/docs/fr/README.md](docs/fr/README.md) pour la documentation complète.

### Русский
Трансформируйте свою страницу нового вкладки с современным и функциональным интерфейсом. Отслеживайте погоду, часовые пояса и настраивайте свой опыт просмотра. Прочтите [/docs/ru/README.md](docs/ru/README.md) для полной документации.

### Español
Transforma tu página Nueva Pestaña con una interfaz moderna y rica en características. Rastrear el clima, zonas horarias y personaliza tu experiencia de navegación. Lee [/docs/es/README.md](docs/es/README.md) para la documentación completa.

### 中文
使用现代、功能丰富的界面改造您的新标签页。跟踪天气、时区并自定义您的浏览体验。阅读 [/docs/zh/README.md](docs/zh/README.md) 获取完整文档。

---

## 🚀 How to Load / Comment Charger

1. Open `chrome://extensions/` or `brave://extensions/`
2. Enable "Developer mode"
3. Click "Load unpacked"
4. Select the AuraTab folder
5. Done! ✅

---

## ✨ Features / Fonctionnalités

- Dynamic wallpapers with custom uploads
- Weather based on the selected location
- Multi-timezone support (45+ cities)
- Customizable quick shortcuts
- Five languages (EN, FR, RU, ES, ZH)
- Multiple search engines
- Browsing statistics and settings stored locally
- No ads or analytics

---

## Privacy and External Services

AuraTab stores browsing statistics, settings, and custom wallpapers in `chrome.storage.local`. The extension does not upload that local data to an AuraTab server.

Some optional features contact third-party services:

- Search suggestions send the text being typed to Google.
- Weather lookup sends the selected city and country to Nominatim for geocoding, then sends the resulting coordinates to Open-Meteo.
- Submitting a search sends the query to the search engine selected in settings.

These providers may process requests under their own privacy policies. AuraTab has no backend or analytics service.

## Permissions

- `tabs` and `webNavigation` observe tab activity so browsing statistics can be recorded locally.
- `storage` saves statistics, settings, and custom wallpapers in the browser profile.
- Network host access is limited to Google Suggest, Nominatim, and Open-Meteo for the optional features described above.

## Known Limitation

Tab sound controls are present, but sound playback is not currently connected to a page playback listener. Tab sounds may not play in this version.

---

## 📄 File Structure / Structure des Fichiers

See [/docs/en/STRUCTURE.md](docs/en/STRUCTURE.md) for project organization.

---

## 📚 Complete Documentation

For comprehensive documentation covering all features, architecture, and development details, see [DOCUMENTATION_INDEX.md](DOCUMENTATION_INDEX.md).

---

**Enjoy AuraTab! / Profitez d'AuraTab!** 🎉
