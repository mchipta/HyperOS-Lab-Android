# HyperOS Lab

[![Telegram Channel](https://img.shields.io/badge/Telegram-Channel-229ED9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/hyperoslab_mods) [![Telegram Chat](https://img.shields.io/badge/Telegram-Chat-167DB0?style=flat-square&logo=telegram&logoColor=white)](https://t.me/hyperoslab_chat)

**[English](#english) · [Русская версия](#русская-версия)**

<p align="center"><img src="hyperos-lab-cover-final.jpg" width="680" alt="HyperOS Lab cover"></p>

## English

Customize HyperOS with an iPhone-style App Library, a glass dock, an iPhone-style gesture indicator and Settings layout, a Memories photo widget, and a lock-screen charging capsule. Add blur to the power menu and experimental glass panels in Contacts & Calls, Security, and File Manager.

**Version:** 1.0 beta.29

📥 Download: [GitHub Release](https://github.com/mchipta/HyperOS-Lab-Android/releases/tag/v1.0-beta.29) • [4PDA](https://4pda.to/forum/index.php?showtopic=603033&view=findpost&p=146503765)

### New in beta.29

- **Calls and Contacts:** glass menus with a thin outline, a circular Back button in the contact profile and call history, and a lens that follows your finger over the bottom navigation. The dial pad stays dark, and the call button keeps its original green.
- **File Manager:** glass in the overflow and view/sort menus, plus the same lens over the bottom navigation. Calls and File Manager have separate switches.
- **Compatibility and diagnostics:** Calls, File Manager, Security → App info, and App Library now check for the components they need instead of relying on the build number alone. Rust Launcher remains unsupported. The log shows what’s missing, what hasn’t reported back, and whether the effect was applied.
- **Startup:** fixed the crash introduced in beta.28.

### Screenshots

<p align="center">
  <a href="lab-beta29-calls.jpg"><img src="lab-beta29-calls.jpg" width="760" alt="Glass in Calls and Contacts"></a><br>
  <em>Calls and Contacts</em>
</p>

<p align="center">
  <a href="lab-beta29-files.jpg"><img src="lab-beta29-files.jpg" width="760" alt="Glass in File Manager"></a><br>
  <em>File Manager</em>
</p>

<p align="center">
  <a href="hyperos-lab-screens.jpg"><img src="hyperos-lab-screens.jpg" width="760" alt="App Library, glass dock, iPhone-style Settings, and power menu"></a><br>
  <em>App Library · Glass dock · Settings · Power menu</em>
</p>
<details>
<summary>Charging capsule and glass panels</summary>
<p align="center"><a href="hyperos-lab-details.jpg"><img src="hyperos-lab-details.jpg" width="760" alt="Charging capsule and blurred bottom panels in Contacts, File Manager, and Security"></a></p>
</details>

### Install & activate

1. Install the APK on HyperOS (Android 14+), enable HyperOS Lab in **LSPosed API 102**, and select only the scopes required by the features you use.
2. Disable overlapping standalone modules before enabling their replacements. For Memories, add a new widget from Lab before removing the standalone app: existing widgets and settings don't migrate.
3. Enable one feature in **Parameters**, then restart the affected app. For notification flash (Android 14+), select **System Framework**, enable the switch, then reboot. The camera LED flashes only when the phone is locked or the display is off.

[Module catalog](https://github.com/mchipta/HyperOS-Lab) · Developer: [mchipta](https://t.me/mchipta) · [Corresponding source](https://github.com/mchipta/HyperOS-Lab-Android/releases/download/v1.0-beta.29/HyperOS-Lab-1.0-beta.29-startup-test-source.zip)

---

## Русская версия

HyperOS Lab добавляет библиотеку приложений, полоску жестов и компоновку настроек в стиле iPhone, стеклянный док, фотовиджет «Воспоминания» и капсулу зарядки на экране блокировки. Есть размытие меню питания и экспериментальное размытие нижних панелей в «Контактах и вызовах», «Безопасности» и «Проводнике».

**Версия:** 1.0 beta.29

📥 Скачать: [Релиз GitHub](https://github.com/mchipta/HyperOS-Lab-Android/releases/tag/v1.0-beta.29) • [4PDA](https://4pda.to/forum/index.php?showtopic=603033&view=findpost&p=146503765)

### Что нового в beta.29

- **Вызовы и контакты:** стеклянные меню с тонкой обводкой, круглая кнопка «Назад» в карточке контакта и журнале вызовов, линза в нижней панели, которая следует за пальцем. Клавиатура остаётся тёмной, цвет кнопки вызова не меняется.
- **Проводник:** стекло в меню «⋮» и меню вида и сортировки, такая же линза в нижней панели. Вызовы и Проводник включаются отдельно.
- **Совместимость и диагностика:** «Вызовы», «Проводник», «Безопасность → О приложении» и библиотека приложений теперь проверяют наличие нужных компонентов, а не только номер сборки. Rust Launcher не поддерживается. В журнале видно, что не найдено, какое приложение ещё не ответило и применился ли эффект.
- **Запуск:** исправлен вылет из beta.28.

### Скриншоты

<p align="center">
  <a href="lab-beta29-calls.jpg"><img src="lab-beta29-calls.jpg" width="760" alt="Стекло в Вызовах и Контактах"></a><br>
  <em>Вызовы и контакты</em>
</p>

<p align="center">
  <a href="lab-beta29-files.jpg"><img src="lab-beta29-files.jpg" width="760" alt="Стекло в Проводнике"></a><br>
  <em>Проводник</em>
</p>

[Другие скриншоты ↑](#screenshots) · [Капсула зарядки и размытие панелей](hyperos-lab-details.jpg)

### Установка и активация

1. Установи APK на HyperOS (Android 14 и новее). Включи HyperOS Lab в **LSPosed API 102** и отметь только нужные приложения.
2. Сначала отключи совпадающие отдельные модули в LSPosed. Новый виджет «Воспоминания» добавь из HyperOS Lab до удаления прежнего приложения: готовые виджеты и настройки не переносятся.
3. Включи нужную функцию в разделе **«Параметры»** и перезапусти указанное под ней приложение. Для вспышки уведомлений (Android 14+) отметь **«Системный фреймворк»**, включи переключатель и перезагрузи телефон. Вспышка мигает только при блокировке телефона или выключенном экране.

[Каталог модулей](https://github.com/mchipta/HyperOS-Lab) · Разработчик: [mchipta](https://t.me/mchipta) · [Исходники этой сборки](https://github.com/mchipta/HyperOS-Lab-Android/releases/download/v1.0-beta.29/HyperOS-Lab-1.0-beta.29-startup-test-source.zip)


