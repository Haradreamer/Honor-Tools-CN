# Yoyo × Gemini × Сканер: разводим конфликт без root

**Устройство:** HONOR Magic9 Pro Max (WKL-AN80), китайская прошивка MagicOS · **Дата:** декабрь 2026 · **Root:** не требуется, все шаги обратимы

Кейс-стади полного разрешения конфликта: «при выключенном Yoyo не работает сканер штрихкодов, при включённом — Gemini не назначается ассистентом по умолчанию». Итог: **сканер, камера и Gemini как цифровой помощник работают одновременно, Yoyo изолирован.**

---

## Корневые причины (что выяснилось в ходе диагностики)

1. **Сканер живёт не в Yoyo, а в `com.hihonor.magicvoice`.** Плитка «扫一扫» (QS) → `com.hihonor.lens` → UI сканера `com.hihonor.magicvoice.business.LensHomeActivityNew` и провайдер соглашений `com.hihonor.magicvoice/.voiceui.provider.LensProvider`. Когда magicvoice отключён, `AgreementManager` падает с `IllegalArgumentException: Failed to find provider info` — activity сканера **создаётся и уничтожается сама себя за ~20 мс** (видно в logcat: `LensHomeActivityNew` → `activityDestroyed` в ту же секунду).

2. **`com.hihonor.magicvoice` — это одновременно и голосовой движок Yoyo.** Пока пакет включён (а сканеру нужен):
   - он **перезаписывает** `settings put secure voice_interaction_service` на `MagicVoiceInteractionService` (в логе видно: `[SPMN]: insert SECURE -- name = voice_interaction_service, package = com.hihonor.magicvoice`) — поэтому Gemini «не назначается»;
   - кнопка питания захватывается прошивкой: `invoke_hivoice_keypress_type=power` открывает плавающее окно Yoyo (`FloatContentLayout`, владелец — `com.hihonor.magicvoice`), минуя фреймворк ассистента.

3. **`yoyo_auto_service=1`** — флаг-автоназначение: при вызове ассистента magicvoice вписывает себя дефолтным VIS. При `=0` перехват прекращается (проверено повторными вызовами).

4. **Shell не может отключить отдельные компоненты magicvoice** (`pm disable-user` компонента → `SecurityException: Shell cannot change component state ... to 3`). Root на WKL-AN80 недостижим без разблокировки загрузчика (`ro.boot.flash.locked=1`, кодов Honor не выдаёт) → отключить только `MagicVoiceInteractionService` напрямую нельзя.

5. **Ловушка взаимной блокировки камеры:** если окно сканера осталось открытым, а камера запущена, оба приложения держат camera HAL → **чёрный экран в обоих**. Лечится `am force-stop` обоих или перезагрузкой.

## Решение

```bash
# 1. Сканер: включить пакеты (если отключены)
adb shell pm enable com.hihonor.magicvoice
adb shell pm enable com.hihonor.lens
adb shell pm enable com.hihonor.visionengine

# 2. Ассистент: Gemini + запрет автоназначения Yoyo
adb shell settings put secure voice_interaction_service \
  com.google.android.googlequicksearchbox/com.google.android.voiceinteraction.GsaVoiceInteractionService
adb shell settings put secure yoyo_auto_service 0

# 3. Кнопка питания: убрать прямой вызов hivoice
adb shell settings put secure invoke_hivoice_keypress_type none

# 4. Изоляция Yoyo (пакет остаётся включённым — сканер работает):
adb shell appops set --uid com.hihonor.magicvoice RECORD_AUDIO ignore          # глухой
adb shell appops set com.hihonor.magicvoice RECORD_AUDIO_HOTWORD ignore        # без хотворада
adb shell appops set com.hihonor.magicvoice SYSTEM_ALERT_WINDOW deny           # без плавающих окон
```

Почему именно appops: сканеру нужны пакет + камера (CAMERA не тронута) + activity-интерфейс. Микрофон отключает голосовые команды и хотворд.

> ⚠️ **Ограничение:** `SYSTEM_ALERT_WINDOW: deny` **не останавливает** флоат Yoyo (`FloatContentLayout`) — как системное приложение magicvoice добавляет окна внутреннего типа (`KEYGUARD_DIALOG`), минуя этот appop. Окно Yoyo появится, но не услышит и не выполнит команду.

> ⚠️ **Перехват возрождается:** magicvoice перезаписывает `voice_interaction_service` при перезагрузке (boot-receiver) и по некоторым событиям, даже при `yoyo_auto_service=0`. Надёжная процедура восстановления — писать настройку, пока пакет выключен:
> ```bash
> adb shell pm disable-user --user 0 com.hihonor.magicvoice
> adb shell settings put secure voice_interaction_service com.google.android.googlequicksearchbox/com.google.android.voiceinteraction.GsaVoiceInteractionService
> adb shell pm enable com.hihonor.magicvoice
> ```
> Если `settings put` выполнить при живом magicvoice, его наблюдатель откатывает значение за ~100 мс. Долговременная защита без root — watchdog (например, Tasker с `WRITE_SECURE_SETTINGS`, профиль на смену custom setting).

## Watchdog-приложение (AssistantGuard): что сработало и что нет

Для постоянной защиты собрано минимальное приложение `local.apex.assistantguard` (foreground service + AlarmManager 30 c + BOOT_COMPLETED, `WRITE_SECURE_SETTINGS` через `pm grant`). Выводы тестов на WKL-AN80 (MagicOS 11):

- **Пока приложение открыто** — оно возвращает Gemini после захвата за секунды (подтверждено логом: захват → magicvoice ≤20 c → GEMINI на следующем тике 2 c).
- **Хоноровская «оптимизация» убивает фон:** standby-bucket возвращается в restricted (40) сразу после `am set-standby-bucket active`; AlarmManager откладывает будильник на **+3 суток** политикой `unknown(4)` (собственный механизм powergenie). AOSP-deviceidle-whitelist (`dumpsys deviceidle whitelist +pkg`) снимает deferral, но Honor-policy перекрывает обратно.
- **Решение фоновой работы — ручные переключатели Honor:** Настройки → Приложения → AssistantGuard → Использование батареи → Настройки запуска → выключить «Автоматическое управление», включить «Автозапуск», «Косвенный запуск», «Работа в фоновом режиме». После этого будильник стабильно 30 c. Тест: захваченное значение возвращено в фоне за ≤65 c.
- **Предел автоматизации без root:** пока у magicvoice активен bound-interactor, его ContentObserver откатывает *любую* запись (в т.ч. от shell) за 1–2 с — возможна скрытая ping-pong «наш тик → мгновенный откат». Когда interactor заморожен powergenie, запись «прилипает». Итог: фоновый watchdog восстанавливает Gemini *вероятностно*, а гарантированный ремонт — только процедура `disable → set → enable` (нужны привилегии shell/root или ручное открытие приложения-сторожа).

## Практические грабли прошивки (сэкономят часы)

- **Установка APK через adb виснет/отклоняется**, если экран выключен или заблокирован: ошибка `INSTALL_FAILED_ABORTED: User rejected permissions` вводит в заблуждение — установщик Honor падает по «activity go paused». Лечение: разбудить экран (`input keyevent KEYCODE_WAKEUP` + свайп), ставить снова. Ночью на это маскируется активный «Режим сон».
- Логи приложений подавляются системой — отлаживаться удобнее выводом состояния прямо в UI приложения + `screencap`.
- `pm grant android.permission.WRITE_SECURE_SETTINGS` работает только если разрешение **задекларировано в манифесте** (иначе grant молча не даёт право на запись).
- Shizuku (adb-активация) работает, интеграция через `rikka.shizuku.ShizukuProvider` + API возможна, но избыточна: те же права shell не дают disable компонентов magicvoice (`Shell cannot change component state`), а пакетный disable → set → enable приложение может выполнить только с Shizuku `newProcess`/UserService.

## Проверка

- Шторка → плитка сканера → QR сканируется, камера подключается (`dumpsys media.camera` → `CONNECT device 0 client for package com.hihonor.magicvoice`).
- Вызов ассистента (KEYCODE_ASSIST / удержание «домой») → открывается Gemini (`...robin.ui.floaty.activity.FloatyActivity`), `voice_interaction_service` не перезаписывается.
- Удержание питания → без микрофона Yoyo не выполняет команд; визуально флоат может появиться (см. ограничение выше).
- Оба приложения не открывать одновременно (п.5 выше).

## Откат

```bash
adb shell settings put secure yoyo_auto_service 1
adb shell settings put secure voice_interaction_service \
  com.hihonor.magicvoice/com.hihonor.magicvoice.voiceui.service.MagicVoiceInteractionService
adb shell settings put secure invoke_hivoice_keypress_type power
adb shell appops set --uid com.hihonor.magicvoice RECORD_AUDIO default
adb shell appops set com.hihonor.magicvoice RECORD_AUDIO_HOTWORD default
adb shell appops set com.hihonor.magicvoice SYSTEM_ALERT_WINDOW default
```

## Диагностические команды (как искать похожее на других сборках)

```bash
adb shell settings get secure voice_interaction_service          # кто ассистент
adb shell logcat -d | grep SPMN | grep voice_interaction         # кто перезаписывает настройку
adb shell dumpsys window | grep mCurrentFocus                    # кто на экране
adb shell dumpsys media.camera | grep CONNECT                    # кто держит камеру
adb shell appops get <package>                                   # uid-mode vs package-mode
adb shell dumpsys package <package> | grep enabled=              # 0=default 1=enabled 2=disabled
```

---

*English summary: on Chinese MagicOS the QR scanner UI and its agreement provider live inside `com.hihonor.magicvoice` — the same package that hosts the Yoyo voice engine. Keep the package enabled for the scanner, set `yoyo_auto_service=0`, pin `voice_interaction_service` to Google's GsaVoiceInteractionService, free the power key (`invoke_hivoice_keypress_type=none`) and neuter Yoyo via appops (`RECORD_AUDIO` uid ignore, hotword ignore, `SYSTEM_ALERT_WINDOW` deny). No root; fully reversible.*
