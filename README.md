# 🎙️ travma_mic for exteraGram

[English](#english) | [Русский](#русский)

---

## Русский

Плагин для **exteraGram** (Android 10+), который решает проблему глухого звука «как из ведра» в голосовых сообщениях на Android-смартфонах.

### Зачем это нужно?
По умолчанию Telegram на Android запрашивает системный профиль разговорного микрофона (`VOICE_COMMUNICATION` / `DEFAULT`), из-за чего прошивки (ColorOS, OneUI, HyperOS, Pixel UI и др.) включают агрессивное шумоподавление, режут частоты и используют только один нижний микрофон. Кроме того, штатный кодек сжимает звук в низкий битрейт (32–48 кбит/с).

**travma_mic** перехватывает жизненный цикл записи (`AudioRecorderV2`), параллельно записывает чистый поток через системный `MediaRecorder` с профилем видеокамеры (`CAMCORDER`, 48 кГц, до 320 кбит/с Opus) и бесшовно подменяет аудиофайл прямо перед отправкой.

### Возможности
* **100% нативный интерфейс:** работает со штатной кнопкой микрофона, паузой, прослушиванием, отменой и родной звуковой волной.
* **Выбор профиля микрофона:**
  * `CAMCORDER (5)` — профиль видеокамеры (задействует все микрофоны устройства, объёмное стерео без телефонного шумодава).
  * `MIC (1)` — чистый диктофонный профиль (отлично подходит для шумных мест).
  * `UNPROCESSED (9)` и `VOICE_RECOGNITION (6)`.
* **Высокий битрейт Opus:** выбор от `64` до `320 кбит/с` при частоте дискретизации `48 кГц`.
* **Автоматический откат на Моно:** если устройство не поддерживает стерео-захват для выбранного профиля, плагин автоматически переключается на 1 канал.
* **Без лишних разрешений:** временные файлы хранятся во внутреннем кэше приложения и сразу удаляются после отправки или отмены.

### Установка
1. Скачайте файл `travma_mic.plugin` из раздела [Releases](../../releases) (или из репозитория).
2. В **exteraGram** перейдите в *Настройки → Настройки exteraGram → Плагины*, нажмите на шестерёнку сверху и разрешите **Неизвестные источники** (*Unknown sources*).
3. Отправьте файл `travma_mic.plugin` в любой чат (например, в «Избранное»), нажмите на него и выберите **Установить плагин**.
4. Активируйте **travma_mic** в списке и при необходимости настройте профиль микрофона и битрейт.

### Требования
* **exteraGram** версии `11.9.0` или выше (с поддержкой Python Plugins SDK).
* **Android 10 (API 29)** или выше (для нативного кодирования `OutputFormat.OGG` + `AudioEncoder.OPUS`).

---

## English

A plugin for **exteraGram** (Android 10+) that fixes the muffled, low-quality "tin can" voice message issue on Android devices.

### Why is this needed?
By default, Telegram on Android uses the voice call audio profile (`VOICE_COMMUNICATION` / `DEFAULT`), causing OEM firmware (ColorOS, OneUI, HyperOS, etc.) to apply aggressive noise suppression, cut frequencies, and use only a single bottom microphone. On top of that, standard voice notes are encoded at a low bitrate (32–48 kbps).

**travma_mic** hooks into Telegram's `AudioRecorderV2` lifecycle, records a clean audio stream via `MediaRecorder` using the camcorder profile (`CAMCORDER`, 48 kHz, up to 320 kbps Opus), and seamlessly replaces the recorded file right before sending.

### Features
* **100% Native UI:** Works directly with the standard microphone button, pause, preview, swipe-to-cancel, and native waveform generation.
* **Selectable Audio Sources:**
  * `CAMCORDER (5)` — uses the camera microphone array for rich stereo sound without voice-call filtering.
  * `MIC (1)` — clean voice recorder profile (great for noisy environments).
  * `UNPROCESSED (9)` and `VOICE_RECOGNITION (6)`.
* **High Bitrate Opus:** Selectable bitrate up to `320 kbps` at `48 kHz`.
* **Auto Mono Fallback:** Automatically falls back to 1-channel recording if the device hardware does not support stereo capture for the selected source.
* **Zero Extra Permissions:** Uses the app's internal cache directory and cleans up temporary files immediately.

### Installation
1. Download `travma_mic.plugin` from [Releases](../../releases).
2. Open **exteraGram**, go to *Settings → exteraGram Settings → Plugins*, tap the gear icon, and enable **Unknown sources**.
3. Send `travma_mic.plugin` to your Saved Messages, tap on it, and select **Install plugin**.
4. Enable **travma_mic** and customize your preferred audio source and bitrate in its settings.

### Requirements
* **exteraGram** `11.9.0+` (with Python Plugins SDK).
* **Android 10 (API 29)+** (required for native `OutputFormat.OGG` + `AudioEncoder.OPUS`).