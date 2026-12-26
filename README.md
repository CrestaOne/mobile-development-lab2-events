# Лабораторная работа 2. События в приложении

Дисциплина: «Разработка мобильных приложений»  
Учебное заведение: Кемеровский государственный университет (КемГУ)  
Выполнил: Вовк Глеб Алексеевич, группа ПИз-241  
Год: 2026

## Цель работы

Познакомиться со свойствами и методами (событиями) объектов и их обработчиками,
логируя процесс их работы. В работе реализованы три самостоятельных приложения
из задания. Идентификаторы проектов сохранены по заданию, а отображаемые
названия и весь пользовательский текст локализованы на русский язык:
**«Обработчик Toast»** (`ToastHandler`), **«Логирование»** (`Logging`) и
**«Атрибуты»** (`Attributes`).

## Требования и средства разработки

- Язык: Kotlin, разметка интерфейса: XML.
- Минимальная версия Android для всех трёх приложений: **8.0 (API 26)**.
- `compileSdk = 37`, `targetSdk = 34`, `buildToolsVersion = "36.0.0"`.
- Android Gradle Plugin 9.5.3, Gradle 9.9.4 (в каждом проекте есть Gradle Wrapper).
- Для приложения `Logging` подключён Timber **5.0.1** — актуальная версия
  `com.jakewharton.timber:timber` из Maven Central.
- Проверка выполнена на эмуляторе Android 8.0.0 (API 26), экран 1080×1920,
  плотность 420 dpi.

## Состав репозитория

| Папка | Приложение | Назначение |
|---|---|---|
| `ToastHandler/` | Обработчик Toast | Обработчик нажатия `OnClickListener` показывает `Toast` с текстом «Кнопка ОК» |
| `Logging/` | Логирование | Ввод текста в `EditText` и запись verbose-сообщений через `android.util.Log` и Timber |
| `Attributes/` | Атрибуты | Шесть обработчиков меняют `textColor`, `textSize` и `background` у `EditText` |
| `docs/` | — | Скриншоты с эмулятора и сохранённый вывод logcat |

Каждый проект можно открыть в Android Studio как отдельный каталог. Исходники
активностей находятся в:

```text
ToastHandler/app/src/main/java/com/example/toasthandler/MainActivity.kt
Logging/app/src/main/java/com/example/logging/MainActivity.kt
Attributes/app/src/main/java/com/example/attributes/MainActivity.kt
```

Разметка каждого экрана расположена в
`app/src/main/res/layout/activity_main.xml` соответствующего проекта.
Каталоги сборки и локальные файлы IDE исключены из репозитория через
`.gitignore`.

## 1. Обработчик Toast (проект `ToastHandler`) — событие нажатия

В `activity_main.xml` создан вертикальный `LinearLayout` с кнопкой
`@+id/button_ok`, текстом «ОК» и фиолетовым фоном. В `MainActivity.onCreate`
кнопка находится через `findViewById<Button>(R.id.button_ok)`, после чего ей
назначается `OnClickListener`:

```kotlin
val button = findViewById<Button>(R.id.button_ok)
button.setOnClickListener {
    Toast.makeText(this, "Кнопка ОК", Toast.LENGTH_SHORT).show()
}
```

`Toast.LENGTH_SHORT` отображает уведомление около двух секунд. На эмуляторе
кнопка нажата, после чего на скриншоте видно всплывающее сообщение
«Кнопка ОК».

<img src="docs/screenshots/ToastHandler.png" width="300" alt="Обработчик Toast: после нажатия кнопки показано всплывающее сообщение «Кнопка ОК»">

## 2. Логирование (проект `Logging`) — Log и Timber

На вертикальной линейной компоновке расположены пустой `EditText`
(`@+id/editText`) и две кнопки:

- `button_log` — «Логирование Log»;
- `button_timber` — «Логирование Timber».

В `app/build.gradle.kts` добавлена зависимость:

```kotlin
dependencies {
    implementation("com.jakewharton.timber:timber:5.0.1")
}
```

В `onCreate` инициализируется Timber: `Timber.plant(Timber.DebugTree())`.
Обработчики кнопок:

```kotlin
buttonLog.setOnClickListener {
    Log.v("From EditText", editText.text.toString())
}

buttonTimber.setOnClickListener {
    Timber.v(editText.text.toString())
}
```

При проверке в поле было введено `Log and Timber`. После нажатия
«Логирование Log» появилась запись с тегом `From EditText`. После нажатия
«Логирование Timber» Timber вывел сообщение без явно заданного тега: `DebugTree`
автоматически подставил имя класса `MainActivity`. Фактический вывод adb
logcat:

```text
12-26 07:22:00.711  4102  4102 V From EditText: Log and Timber
12-26 07:22:01.897  4102  4102 V MainActivity: Log and Timber
```

Полный вывод logcat для процесса приложения сохранён в
[docs/logs/logcat_Logging.txt](docs/logs/logcat_Logging.txt).
Скриншот экрана с введённым текстом и обеими кнопками:

<img src="docs/screenshots/Logging.png" width="300" alt="Логирование: поле с тестовым текстом и кнопки записи журнала">

## 3. Атрибуты (проект `Attributes`) — изменение свойств `EditText`

В корневом вертикальном `LinearLayout` находятся `EditText` с текстом
«Пример текста» и шесть кнопок, расположенных в два столбца и три ряда.
Исходно текст белый на белом фоне, поэтому на экране видны только поле и его
серая линия; после изменения цвета текст становится видимым.

| Кнопка | ID | Действие | Использованный set-метод |
|---|---|---|---|
| ЧЁРНЫЙ ТЕКСТ | `button_black_text` | Чёрный цвет текста | `setTextColor(Color.BLACK)` |
| КРАСНЫЙ ТЕКСТ | `button_red_text` | Красный цвет текста | `setTextColor(Color.RED)` |
| РАЗМЕР - 8SP | `button_size_8sp` | Размер текста 8 sp | `setTextSize(TypedValue.COMPLEX_UNIT_SP, 8f)` |
| РАЗМЕР - 24SP | `button_size_24sp` | Размер текста 24 sp | `setTextSize(TypedValue.COMPLEX_UNIT_SP, 24f)` |
| БЕЛЫЙ ФОН | `button_white_background` | Белый фон поля | `setBackgroundColor(Color.WHITE)` |
| ЖЁЛТЫЙ ФОН | `button_yellow_background` | Жёлтый фон поля | `setBackgroundColor(Color.YELLOW)` |

Например, красный текст и жёлтый фон:

```kotlin
findViewById<Button>(R.id.button_red_text).setOnClickListener {
    editText.setTextColor(Color.RED)
}
findViewById<Button>(R.id.button_yellow_background).setOnClickListener {
    editText.setBackgroundColor(Color.YELLOW)
}
```

Все шесть обработчиков проверены на эмуляторе. На итоговом скриншоте после
нажатий «КРАСНЫЙ ТЕКСТ», «РАЗМЕР - 24SP» и «ЖЁЛТЫЙ ФОН» поле содержит красный
«Пример текста» увеличенного размера на жёлтом фоне:

<img src="docs/screenshots/Attributes_yellow_background.png" width="300" alt="Атрибуты: результат — красный текст 24sp на жёлтом фоне">

### Скриншоты всех состояний приложения «Атрибуты»

| Состояние | Скриншот |
|---|---|
| Исходное: белый текст на белом фоне | <img src="docs/screenshots/Attributes_initial.png" width="220" alt="Атрибуты: исходный экран с невидимым текстом"> |
| После «ЧЁРНЫЙ ТЕКСТ» | <img src="docs/screenshots/Attributes_black_text.png" width="220" alt="Атрибуты: чёрный текст"> |
| После «КРАСНЫЙ ТЕКСТ» | <img src="docs/screenshots/Attributes_red_text.png" width="220" alt="Атрибуты: красный текст"> |
| После «РАЗМЕР - 8SP» | <img src="docs/screenshots/Attributes_size_8sp.png" width="220" alt="Атрибуты: текст уменьшен до 8sp"> |
| После «РАЗМЕР - 24SP» | <img src="docs/screenshots/Attributes_size_24sp.png" width="220" alt="Атрибуты: текст увеличен до 24sp"> |
| После «БЕЛЫЙ ФОН» | <img src="docs/screenshots/Attributes_white_background.png" width="220" alt="Атрибуты: белый фон, красный текст 24sp"> |
| После «ЖЁЛТЫЙ ФОН» | <img src="docs/screenshots/Attributes_yellow_background.png" width="220" alt="Атрибуты: жёлтый фон, красный текст 24sp"> |

При проверке также измерены границы текста: высота области `EditText`
уменьшилась со 118 px до 84 px после 8 sp и увеличилась до 140 px после 24 sp.
Цвета на скриншотах соответствуют нажатым кнопкам: `#FF000000` для чёрного,
`#FFFF0000` для красного и `#FFFFFF00` для жёлтого фона.

## Сборка и запуск

Требуется Android SDK с платформой 37 и build-tools 36.0.0, а также JDK 17 или
новее (сборка проверена на JDK из Android Studio). Если `JAVA_HOME` и
`ANDROID_HOME` уже настроены, из корня репозитория в Windows:

```powershell
cd ToastHandler
.\gradlew.bat assembleDebug

cd ..\Logging
.\gradlew.bat assembleDebug

cd ..\Attributes
.\gradlew.bat assembleDebug
```

Для Linux / macOS используется `./gradlew assembleDebug`. Готовый APK каждого
проекта находится в `app/build/outputs/apk/debug/app-debug.apk`.

Установка и запуск на подключённом эмуляторе или устройстве:

```powershell
adb install -r ToastHandler\app\build\outputs\apk\debug\app-debug.apk
adb shell am start -n com.example.toasthandler/.MainActivity

adb install -r Logging\app\build\outputs\apk\debug\app-debug.apk
adb shell am start -n com.example.logging/.MainActivity

adb install -r Attributes\app\build\outputs\apk\debug\app-debug.apk
adb shell am start -n com.example.attributes/.MainActivity
```

Также каждый проект можно открыть в Android Studio и запустить кнопкой Run.

## Результаты проверки

| Проверка | Результат |
|---|---|
| `ToastHandler: assembleDebug` | BUILD SUCCESSFUL |
| `Logging: assembleDebug` | BUILD SUCCESSFUL |
| `Attributes: assembleDebug` | BUILD SUCCESSFUL |
| `aapt dump badging` для всех APK | `sdkVersion:'26'`, `targetSdkVersion:'34'`, `compileSdkVersion='37'` |
| Обработчик Toast на эмуляторе Android 8.0 | Нажатие «ОК» показывает Toast «Кнопка ОК» (см. скриншот) |
| Логирование на эмуляторе Android 8.0 | В logcat есть `V From EditText: Log and Timber` и `V MainActivity: Log and Timber` |
| Атрибуты на эмуляторе Android 8.0 | Проверены все 6 кнопок; цвета, размеры и фон изменяются (см. таблицу состояний) |

Скриншоты получены непосредственно с эмулятора Android 8.0.0 (API 26) после
установки итоговых сборок.
