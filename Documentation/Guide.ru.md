# Официальная документация UiUi (RU)

**UiUi** — кроссплатформенный UI-фреймворк на **C++20** (пространство имён `uiui`), повторяющий архитектуру Apple **UIKit** (views, view controllers, responder chain, жесты, пружинные анимации, динамические цвета и материалы **Liquid Glass**). Отрисовка выполняется напрямую через графический движок [IPR](https://github.com/ktiays/IPR) (Metal, Vulkan, WebGPU и WebGL 2).

> **Важно:** UiUi — это C++-движок, а не CSS/JS-библиотека. В браузере интерфейс компилируется в WebAssembly и рендерится в `<canvas>` через WebGPU или WebGL 2.

---

## 1. Почему в галерее нет Siri?

На публичном сайте автора (`https://uikit.even.how`) может присутствовать дополнительное демо (например, анимация Siri), которого **нет в открытом репозитории `ktiays/UiUi`**. В исходном коде `KitGallery` ровно **22** стандартные страницы:

`TabBar`, `SegmentedControl`, `Switch`, `LiquidLens`, `ControlAndFlex`, `ImageView`, `View`, `Button`, `Text`, `ScrollView`, `Navigation`, `CollectionView`, `Alert`, `Slider`, `VisualEffect`, `ProgressView`, `ActivityIndicator`, `Stepper`, `PageControl`, `Pointer`, `PickerView`, `ContextMenu`.

В данном форке также добавлены:
- **8 оригинальных светлых/тёмных обоев** в [`KitGallery/Resources/KitGallery/Wallpapers/`](../KitGallery/Resources/KitGallery/Wallpapers/) (заменяют отсутствующие в upstream файлы из `KitGallery.json`).
- **57 векторных иконок** в [`Resources/OpenSymbols/`](../Resources/OpenSymbols/), сконвертированных из **Bootstrap Icons** (лицензия MIT, **не** Apple SF Symbols).

---

## 2. Подключение и сборка

### CMake (подключение в свой проект)

```cmake
add_subdirectory(UiUi)
target_link_libraries(my_app PRIVATE UiUi::UiUi)
```

Если в родительском проекте уже есть цель `IPRCore`, UiUi переиспользует её. Иначе зависимость [IPR](https://github.com/ktiays/IPR) скачается автоматически в `External/IPR` через `script/fetch_ipr.py`.

### Локальная сборка библиотеки

```sh
git clone https://github.com/tatietati627-crypto/UiUi.git
cd UiUi
cmake -S . -B .build/release -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF -DUIUI_BUILD_APPKIT=OFF
cmake --build .build/release
```

### Сборка веб-версии (`KitGallery Web`)

```sh
# Оба бэкенда (WebGPU + WebGL 2) со встроенными открытыми иконками:
python3 script/web/build.py --backend both --symbols-dir Resources/OpenSymbols --build-only --dist dist

# Только лёгкий WebGL 2:
python3 script/web/build.py --backend webgl --symbols-dir Resources/OpenSymbols --build-only --dist dist

# Локальный запуск с автопересборкой (http://127.0.0.1:8780/):
./script/run_web.sh --symbols-dir Resources/OpenSymbols
```

### Параметры URL веб-галереи

| Параметр | Значения | Описание |
| --- | --- | --- |
| `?backend=` | `webgpu`, `webgl`, `webgl2`, `auto` | Принудительно выбрать графический бэкенд |
| `?appearance=` | `light`, `dark` | Переопределить светлую или тёмную тему |
| `?component=` | имя страницы (например `Slider`, `LiquidLens`, `TabBar`) | Открыть нужную страницу сразу при загрузке |

### Основные флаги CMake

| Флаг | По умолчанию | Назначение |
| --- | --- | --- |
| `UIUI_BUILD_SYSTEM_RESOURCES` | `OFF` | Включает компиляцию системных векторных иконок (`UiUi.resources` / Web-архив) |
| `UIUI_SYSTEM_SYMBOLS_DIR` | `""` | Путь к папке с `<name>.json` (например `Resources/OpenSymbols`) |
| `UIUI_IPR_SOURCE_DIR` | `External/IPR` | Локальный путь к репозиторию IPR |
| `UIUI_FETCH_IPR` | `ON` | Автоматическое скачивание IPR при сборке |
| `UIUI_BUILD_TESTS` | — | Сборка юнит-тестов UiUi |

---

## 3. Жидкое стекло (Liquid Glass) и визуальные эффекты

### `GlassEffect` и `VisualEffectView`

Заголовки:
- `#include "UiUi/Views/VisualEffectView/VisualEffectView.h"`
- `#include "UiUi/VisualEffects/GlassEffect.h"`
- `#include "UiUi/VisualEffects/GlassContainerEffect.h"`
- `#include "UiUi/VisualEffects/BlurEffect.h"`
- `#include "UiUi/VisualEffects/VibrancyEffect.h"`

```cpp
#include "UiUi/Views/VisualEffectView/VisualEffectView.h"
#include "UiUi/Views/Label/Label.h"

auto glass = uiui::GlassEffect::effectWithStyle(uiui::GlassEffectStyle::Regular); // или Clear
glass->setInteractive(true);
glass->setTintColor(uiui::Color::systemBlue());

auto card = std::make_shared<uiui::VisualEffectView>(glass);
card->setFrame({24, 24, 280, 120});
card->setContinuousCornerRadius(24);
// При необходимости зафиксировать степень тонировки (0 — прозрачное, 1 — тонированное):
// card->setGlassTintAmountOverride(0.4);

auto label = std::make_shared<uiui::Label>();
label->setText("Liquid Glass");
label->setFrame({20, 44, 240, 32});
card->contentView()->addSubview(label);
```

### `GlassContainerEffect` (слияние нескольких стеклянных форм)

Объединяет вложенные `VisualEffectView` с `GlassEffect` в один общий SDF-контур с плавным переходом (`spacing`):

```cpp
auto containerEffect = uiui::GlassContainerEffect::effectWithSpacing(28.0);
auto container = std::make_shared<uiui::VisualEffectView>(containerEffect);
container->setFrame({0, 0, 320, 100});

auto leftPill = std::make_shared<uiui::VisualEffectView>(
    uiui::GlassEffect::effectWithStyle(uiui::GlassEffectStyle::Regular)
);
leftPill->setContinuousCornerRadius(24);
leftPill->setFrame({20, 26, 120, 48});

auto rightPill = std::make_shared<uiui::VisualEffectView>(
    uiui::GlassEffect::effectWithStyle(uiui::GlassEffectStyle::Regular)
);
rightPill->setContinuousCornerRadius(24);
rightPill->setFrame({156, 26, 120, 48});

container->contentView()->addSubview(leftPill);
container->contentView()->addSubview(rightPill);
```

### `BlurEffect` и `VibrancyEffect`

```cpp
// Стандартные стили: ExtraLight, Light, Dark, ExtraDark, Regular, Prominent,
// SystemUltraThinMaterial .. SystemChromeMaterial (и *Light / *Dark варианты).
auto blur = uiui::BlurEffect::effectWithStyle(uiui::BlurEffectStyle::SystemMaterial);
// Или произвольный радиус размытия:
auto customBlur = uiui::BlurEffect::effectWithBlurRadius(18.0);

auto blurView = std::make_shared<uiui::VisualEffectView>(blur);

auto vibrancy = uiui::VibrancyEffect::effectForBlurEffect(
    blur, uiui::VibrancyEffectStyle::Label
);
auto vibrancyView = std::make_shared<uiui::VisualEffectView>(vibrancy);
blurView->contentView()->addSubview(vibrancyView);
```

### `LiquidLensView`

Заголовок: `#include "UiUi/Views/LiquidLens/LiquidLensView.h"`

Интерактивная оптическая линза, используемая внутри `Switch`, `Slider`, `TabBar` и `SegmentedControl` (а также доступная напрямую):

```cpp
auto lens = std::make_shared<uiui::LiquidLensView>(uiui::LiquidLensStyle::Small); // или Large
lens->setLensGeometry({100, 32}, {56, 36}, {76, 48});
lens->setWarpsContentBelow(true);
lens->setLifted(true, /*animated=*/true);
```

---

## 4. Базовые контролы и обработка событий

Все интерактивные контролы наследуются от `uiui::Control` (`include/UiUi/Views/Control/Control.h`). Поддерживаются битовые флаги `ControlEvent`:
`TouchDown`, `TouchDownRepeat`, `TouchDragInside`, `TouchDragOutside`, `TouchDragEnter`, `TouchDragExit`, `TouchUpInside`, `TouchUpOutside`, `TouchCancel`, `ValueChanged`, `PrimaryActionTriggered`.

### `Button`

```cpp
#include "UiUi/Views/Button/Button.h"
#include "UiUi/Images/Image.h"

auto button = std::make_shared<uiui::Button>(uiui::ButtonType::System);
uiui::ButtonConfiguration config;
config.style = uiui::ButtonConfiguration::Style::Filled; // Plain, Gray, Tinted, Filled
config.title = "Сохранить";
config.subtitle = "Изменения применятся сразу";
config.image = uiui::Image::systemNamed("checkmark");
config.imagePlacement = uiui::ButtonImagePlacement::Leading;
config.imagePadding = 8.0;
config.cornerRadius = 12.0;
button->setConfiguration(config);

button->addAction([](std::shared_ptr<uiui::Control>) {
    // обработка нажатия
}, uiui::ControlEvent::TouchUpInside);
```

### `Switch`

```cpp
#include "UiUi/Views/Switch/Switch.h"

auto toggle = std::make_shared<uiui::Switch>();
toggle->setOn(true, /*animated=*/false);
toggle->setOnTintColor(uiui::Color::systemGreen());
toggle->addAction([](std::shared_ptr<uiui::Control> sender) {
    auto sw = std::static_pointer_cast<uiui::Switch>(sender);
    bool enabled = sw->isOn();
}, uiui::ControlEvent::ValueChanged);
```

### `Slider`

```cpp
#include "UiUi/Views/Slider/Slider.h"

auto slider = std::make_shared<uiui::Slider>();
slider->setMinimumValue(0.0f);
slider->setMaximumValue(100.0f);
slider->setValue(50.0f, /*animated=*/false);
slider->setSliderStyle(uiui::SliderStyle::Default); // или Thumbless
slider->setMinimumTrackTintColor(uiui::Color::systemBlue());
slider->addAction([](std::shared_ptr<uiui::Control> sender) {
    auto s = std::static_pointer_cast<uiui::Slider>(sender);
    float value = s->value();
}, uiui::ControlEvent::ValueChanged);
```

### `SegmentedControl`

```cpp
#include "UiUi/Views/SegmentedControl/SegmentedControl.h"

auto seg = std::make_shared<uiui::SegmentedControl>();
seg->setSegments({
    {"День", nullptr, true, 0},
    {"Неделя", nullptr, true, 0},
    {"Месяц", nullptr, true, 0},
});
seg->setSelectedSegmentIndex(0, /*animated=*/false);
seg->addAction([](std::shared_ptr<uiui::Control> sender) {
    auto sc = std::static_pointer_cast<uiui::SegmentedControl>(sender);
    auto idx = sc->selectedSegmentIndex();
}, uiui::ControlEvent::ValueChanged);
```

### `TabBar`

```cpp
#include "UiUi/Views/TabBar/TabBar.h"

auto tabBar = std::make_shared<uiui::TabBar>();
tabBar->setItems({
    {"home", "Главная", nullptr, true, nullptr},
    {"search", "Поиск", nullptr, true, nullptr},
});
tabBar->setSelectedIndex(0, /*animated=*/false);
tabBar->setSelectionChanged([](std::shared_ptr<uiui::TabBar>, size_t index) {
    // переключение вкладки
});
```

---

## 5. Цвета, темы и пружинные анимации

### Динамические цвета (`Color`)

Заголовок: `#include "UiUi/Colors/Color.h"`

Все системные цвета автоматически пересчитываются при смене светлой/тёмной темы и контрастности:
- Палитра: `Color::systemRed()`, `systemOrange()`, `systemYellow()`, `systemGreen()`, `systemMint()`, `systemTeal()`, `systemCyan()`, `systemBlue()`, `systemIndigo()`, `systemPurple()`, `systemPink()`, `systemBrown()`, `systemGray()` .. `systemGray6()`.
- Семантические цвета: `Color::label()`, `secondaryLabel()`, `tertiaryLabel()`, `quaternaryLabel()`, `link()`.
- Свой динамический цвет:

```cpp
auto surface = uiui::Color::dynamic([](const uiui::TraitCollection &traits) {
    return traits.userInterfaceStyle == uiui::UserInterfaceStyle::Dark
        ? uiui::Color(0.11f, 0.11f, 0.12f, 1.0f)
        : uiui::Color(0.95f, 0.95f, 0.97f, 1.0f);
});
```

### Пружинная физика (`Spring`)

Заголовок: `#include "UiUi/Animation/Spring.h"`

```cpp
// Пресеты:
auto s1 = uiui::Spring::smooth(0.5);
auto s2 = uiui::Spring::snappy(0.35, /*extraBounce=*/0.1);
auto s3 = uiui::Spring::bouncy(0.5);

// Или по времени затухания / отклику / физическим параметрам:
auto spring = uiui::Spring::fromSettlingDuration(0.5, 0.8);
// auto spring = uiui::Spring::fromResponse(0.4, 0.85);
// auto spring = uiui::Spring::fromPhysical(1.0, 180.0, 20.0);

double position = 0.0;
double velocity = 0.0;
spring.update(position, velocity, /*target=*/100.0, /*dt=*/1.0 / 60.0);
```

---

## 6. Свои иконки и обои

### Подключение векторных иконок

Флаг компиляции ресурсов `script/resources/build_resources.py` ожидает JSON-файл `<name>.json` для каждого имени из `Resources/System.json`:

```json
{
  "name": "checkmark",
  "variants": [
    {
      "weight": "regular",
      "scale": "medium",
      "contentSize": [1.05, 1.05],
      "alignmentRect": [0.0, 0.0, 1.05, 1.05],
      "baselineOffset": 0.14,
      "layers": [
        {
          "operation": "fill",
          "fillRule": "nonZero",
          "path": "M0.1 0.5 L0.4 0.8 L0.9 0.2 L0.8 0.1 L0.4 0.6 L0.2 0.4 Z"
        }
      ]
    }
  ]
}
```

> **Важно (несоответствие в upstream-описании):** реальный компилятор `script/resources/build_resources.py` требует:
> - `"operation"`: `"fill"` или `"clear"` (а не `"clear": false`)
> - `"fillRule"`: `"nonZero"` или `"evenOdd"` в camelCase
> - ось **Y направлена вверх** от нижнего левого угла (`0,0` — низ-лево).
> - **обязательно указывайте все 3 масштаба** `"scale": "small" | "medium" | "large"` — `ResourceArchive::vectorGlyph` подбирает ближайший `weight`, но `scale` требует **точного совпадения** (именно поэтому `large`-иконки в боковом меню и кнопке `Options` пропадают, если есть только `medium`).

Вызов в коде:

```cpp
auto icon = uiui::Image::systemNamed("sparkles");
// или из своего ResourceBundle:
auto bundle = uiui::ResourceBundle::fromResourceNamed("MyPack.resources");
auto custom = uiui::Image::named("MyIcon", *bundle);
```

### Подключение обоев

Положите изображения в `KitGallery/Resources/KitGallery/Wallpapers/` согласно манифесту `KitGallery/Resources/KitGallery.json` (`ipados17_waves_light/dark.jpg`, `circles_blue_light/dark.jpg`, `circles_pink_light/dark.jpg`, `mini_purple_light/dark.jpg`). При сборке CMake и Emscripten сами упакуют их в статический архив `KitGallery.resources`.

---

## 7. Архитектура, лицензии и владение

- Все `View` и контролы создаются через `std::make_shared`. Родитель владеет дочерними `View` сильно, обратные ссылки — слабые.
- Компоновка прямая (frame-based): переопределяйте `layoutSubviews()` и `sizeThatFits(ipr::Size)` — Auto Layout не используется.
- Все операции с UI и событиями выполняются последовательно в UI-потоке.
- **Лицензии:**
  - `UiUi` и `IPR` — **MIT License**.
  - `Resources/OpenSymbols/` — **Bootstrap Icons** (**MIT License**, см. [`Resources/OpenSymbols/NOTICE.md`](../Resources/OpenSymbols/NOTICE.md)).
  - `KitGallery/Resources/KitGallery/Wallpapers/` — оригинальные сгенерированные изображения без чужих логотипов и водяных знаков.
