# Britney Glass

A cross-platform Liquid Glass UI framework by Britney Studio.

Britney Glass is a modern C++20 UI framework focused on bringing expressive, fluid, and highly interactive Liquid Glass interfaces to multiple platforms.

Built around a UIKit-inspired programming model, Britney Glass combines carefully crafted visual components, dynamic glass materials, responsive interactions, and GPU-accelerated rendering.

The project is developed and maintained by Britney Studio.

Features

* Liquid Glass Materials — translucent surfaces, dynamic blur, vibrancy, and layered glass effects.
* Liquid Lenses — interactive glass lenses with fluid magnification and responsive movement.
* Modern UI Controls — buttons, switches, sliders, steppers, segmented controls, tab bars, and more.
* Fluid Animations — spring-based animations, smooth transitions, and natural interaction physics.
* Advanced Gesture Handling — multi-touch input, gesture recognition, pointer interactions, and event arbitration.
* Dynamic Appearance — light and dark appearances, dynamic colors, and adaptive interface traits.
* Cross-Platform Architecture — designed for iOS, macOS, Android, and WebAssembly.

Rendering Technology

Britney Glass uses a GPU-oriented rendering architecture powered by IPR.

Supported rendering backends include:

Backend	Technology
Apple platforms	Metal
Android	Vulkan
Web	WebGPU
Web fallback	WebGL 2

The rendering pipeline operates directly on a layer-based architecture, minimizing unnecessary intermediate abstractions.

Architecture

Britney Glass follows a UIKit-inspired component architecture.

Core components include:

* View and Window hierarchy
* View Controllers and Navigation Controllers
* Gesture Recognizers and Responder Chains
* Native-style UI Controls
* Visual Effect and Glass Materials
* Spring Animation System
* Dynamic Traits and Appearance Management
* Layer-based GPU Rendering

Dependencies

Britney Glass uses IPR as its rendering engine.

IPR is automatically fetched during the initial configuration when it is not already available locally.

The dependency is stored in:

External/IPR

For more information about the rendering architecture and dependency configuration, see the IPR documentation.

Building

Requirements

* C++20 compatible compiler
* CMake
* Platform-specific development tools
* Git

Debug Build

cmake -S . -B .build/debug \
  -DCMAKE_BUILD_TYPE=Debug \
  -DBUILD_TESTING=OFF \
  -DUIUI_BUILD_APPKIT=OFF
cmake --build .build/debug

Release Build

cmake -S . -B .build/release \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_TESTING=OFF \
  -DUIUI_BUILD_APPKIT=OFF
cmake --build .build/release

Platform Support

Platform	Rendering
iOS	Metal
macOS	Metal
Android	Vulkan
WebAssembly	WebGPU / WebGL 2

Project Structure

BritneyGlass/
├── include/
│   └── UiUi/
├── Source/
├── External/
│   └── IPR/
├── KitGallery/
│   ├── Darwin/
│   ├── Android/
│   └── Web/
├── Documentation/
├── script/
├── LICENSE
└── README.md

Development

Britney Glass is developed by Britney Studio with a focus on visual quality, rendering performance, interaction design, and cross-platform consistency.

The project aims to provide a flexible foundation for modern interfaces featuring Liquid Glass materials and fluid animations.

Credits

Britney Glass is derived from the original UiUi project by ktiays.

The original implementation and applicable third-party components retain their respective copyright notices and licenses.

See THIRD_PARTY_NOTICES.md for additional information.

License

Britney Glass is distributed under the MIT License.

See LICENSE for details.

⸻

Britney Studio
Designing the next generation of interactive interfaces.
