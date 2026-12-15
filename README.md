# SMPL Desk — официальные сборки для Windows и macOS

**SMPL Desk** — настольное приложение для работы с вашей комнатой **SMPL** (`app.smplai.ru`) и безопасного подключения локальных папок к ассистенту.

> **Важно:** текущие сборки (`v0.3.0`) распространяются **без подписи разработчика** (Windows SmartScreen и macOS Gatekeeper покажут стандартное предупреждение при первом запуске). Ниже описано, как безопасно установить и открыть приложение, а также как сверить контрольные суммы `SHA-256`.

---

## Скачать последнюю версию

Актуальные файлы доступны на странице [Releases](https://github.com/Project5-commits/smpl-desk-download/releases/latest):

- **Windows (64-bit, Windows 10 / 11):** `SMPL_Desk_0.3.0_x64-setup.exe` — установщик для Windows
- **macOS (Universal — Apple Silicon M1–M4 и Intel):** `SMPL_Desk_0.3.0_universal_macos.app.zip`
- **Контрольные суммы:** `SHA256SUMS.txt`

---

## Установка на Windows

1. Скачайте файл установщика `SMPL_Desk_0.3.0_x64-setup.exe` из раздела [Releases](https://github.com/Project5-commits/smpl-desk-download/releases/latest).
2. Запустите установщик. Если появится окно **«Система Windows защитила ваш компьютер» (SmartScreen)**:
   - нажмите **«Подробнее»**;
   - затем нажмите **«Выполнить в любом случае»**.
3. Следуйте шагам мастера установки и запустите **SMPL Desk** из меню «Пуск» или с рабочего стола.

---

## Установка на macOS (Apple Silicon и Intel)

1. Скачайте архив `SMPL_Desk_0.3.0_universal_macos.app.zip` из раздела [Releases](https://github.com/Project5-commits/smpl-desk-download/releases/latest).
2. Распакуйте архив (двойной щелчок в Finder) и перетащите **SMPL Desk.app** в папку **«Программы» (`/Applications`)**.
3. При первом запуске:
   - сделайте двойной щелчок по **SMPL Desk.app** → в окне **«Apple не может проверить…»** нажмите **«ОК»**;
   - откройте **«Системные настройки» → «Конфиденциальность и безопасность»** (на macOS 12 — **«Защита и безопасность» → «Основные»**) → нажмите **«Открыть всё равно»** (на macOS 12 кнопка называется **«Подтвердить вход»**) → **«Открыть»**;
   - это нужно сделать один раз — дальше приложение будет открываться как обычно.
4. Если приложение не открывается совсем, выполните в **Терминале**:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/SMPL Desk.app"
   ```

---

## Проверка контрольных сумм (SHA-256)

Сверить скачанный файл с файлом `SHA256SUMS.txt` из релиза (или из корня этого репозитория):

**Windows (PowerShell):**
```powershell
Get-FileHash ".\SMPL_Desk_0.3.0_x64-setup.exe" -Algorithm SHA256
```

**macOS (Терминал):**
```bash
shasum -a 256 SMPL_Desk_0.3.0_universal_macos.app.zip
```

Сравните полученную строку со значением в `SHA256SUMS.txt` — они должны совпадать полностью.
