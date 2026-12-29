# Apple macOS 26 — KP_LiquidGlass 预设

[中文](#中文说明) · [English](#english)

**直接下载 / Download:** [v1.0.0 Release](https://github.com/TuraCyn-zHan/KP-LiquidGlass-Apple-Preset/releases/tag/v1.0.0) · [`Apple macOS 26.ffx`](https://github.com/TuraCyn-zHan/KP-LiquidGlass-Apple-Preset/releases/download/v1.0.0/Apple.macOS.26.ffx)

> **本仓库只包含 After Effects 效果预设（`.ffx`）、说明和对比截图。**
> **不包含 KP_LiquidGlass 的插件源码或二进制，也不包含任何修改、重命名或中文化的插件版本。**

## 中文说明

### 这是什么

这是一个面向开源 After Effects 插件 **KP_LiquidGlass** 的「Apple macOS 26 / Liquid Glass」风格参数预设，参数取自 After Effects 2025 的合成 `04_Apple_Glass_Dock_Anime_2048x1280`。

本预设是独立制作的**非官方社区预设**，和原插件作者没有隶属或背书关系。

### 原插件 / 致谢

| 项目 | 信息 |
| --- | --- |
| 插件名称 | **KP_LiquidGlass** |
| 作者 | **Viktor Kopeikin**（GitHub: [@viktorkpkn](https://github.com/viktorkpkn)） |
| 原仓库 | [https://github.com/viktorkpkn/KP_LiquidGlass](https://github.com/viktorkpkn/KP_LiquidGlass) |
| 许可证 | MIT（Copyright © 2026 Viktor Kopeikin） |
| 获取方式 | 请前往上面的原仓库获取源码、构建说明和最新版本 |

本预设只调用原插件本身，不包含它的代码。请从原仓库安装插件；macOS 上原始构建需要 Xcode 和 **Adobe After Effects SDK 25.6**，具体见原仓库 README。

> 版权归原作者所有。如果原作者希望修改或移除本仓库中的致谢或引用，请告诉我，我会立即处理。

### 文件

- [`presets/Apple macOS 26.ffx`](<presets/Apple macOS 26.ffx>) — After Effects 效果预设，匹配原版 `KP KP_LiquidGlass`。
- `docs/images/` — 真实 macOS 效果与本预设的对比截图。

### 真实 macOS 与我们的效果

同一棋盘格背景下的对比（真实 macOS 26.7.3 / Apple Silicon）：

![真实 macOS 26 Dock 与我们的预设](docs/images/compare-macos26-dock-vs-our-preset.jpg)

真实 `NSGlassEffectView`（Clear / Regular）与我们的预设：

![真实 NSGlassEffectView 与我们的预设](docs/images/compare-nsglass-vs-our-preset.jpg)

单图：

- [真实 macOS 26 Dock 截图](docs/images/real-macos26-dock-over-checker.jpg)
- [Apple NSGlassEffectView Clear](docs/images/apple-nsglass-clear.jpg)
- [Apple NSGlassEffectView Regular](docs/images/apple-nsglass-regular.jpg)
- [我们的预设，棋盘格测试背景](docs/images/our-preset-over-checker.jpg)

说明：macOS 系统截图为系统实时渲染的参考；我们的效果来自 KP_LiquidGlass，不是系统 `NSGlassEffectView`。它无法做到与 Apple 私有实现逐像素一致，但参数和形态按真实 macOS 26 的外观调校。

### 使用方法

1. 安装原版 **KP_LiquidGlass**，并重启 After Effects。
2. 把 [`presets/Apple macOS 26.ffx`](<presets/Apple macOS 26.ffx>) 复制到：
   ```
   ~/Documents/Adobe/After Effects 2025/User Presets/
   ```
   然后重启 After Effects（或直接把 `.ffx` 拖进「效果和预设」面板）。
3. 在合成中新建一个**调整图层**，给它添加 KP_LiquidGlass 效果。
4. 在「效果控件」面板里应用预设：在「效果和预设 → 用户预设」中找到 **Apple macOS 26**，双击或把它拖到该 KP_LiquidGlass 效果上。
5. 选择你的玻璃轮廓/遮罩层作为 `Glass Shape`（这份预设保存时该参数为空，因为图层索引在不同合成中无法通用）。如果你使用原插件 README 里的 Option 2，建议把提供轮廓的图层不透明度设为 0%，这样它只充当形状蒙版。
6. 该预设在调整图层模式下工作：`调整模式 / Adjustment Mode` 和 `下层合成 / Underlying Composite` 已经打开，所以它会把调整图层下方的所有层合成为玻璃背景。如果使用形状图层直接应用插件，请自行把 `背景图层 / Background Layer` 设为要折射的背景层。
7. 确认 After Effects 使用 **Mercury GPU Acceleration (Metal)**；按原插件说明，CPU 渲染是直通，不产生效果。

### 预设参数

| 参数 | 值 |
| --- | --- |
| Adjustment Mode（采样下方图层） | 开 |
| Background Layer | 无（调整图层模式下不适用） |
| Background Edges | 关 |
| Glass Shape | 空；应用后手动选择你的轮廓/遮罩层 |
| Underlying Composite（叠加上方） | 开 |
| Refraction | 347% |
| Softness | 3.8 |
| Thickness | 24 |
| Spread | 100% |
| Zoom | 100% |
| Edge Blur | 3 |
| Roughness | 10 |
| Dispersion | 0% |
| Tint Color | 白 |
| Tint Opacity | 3% |
| Light Angle | -45° |
| Light Color | 白 |
| Light Intensity | 45 |
| Stroke Width | 1.5 |
| Inner Shadow Opacity | 12% |
| Inner Shadow Direction / Distance / Softness / Mode | 0° / 89 / 152 / Multiply |
| Outer Shadow Intensity / Distance / Softness / Mode | 18% / 40 / 160 / Multiply |
| Caustics Intensity | 0% |

上面列出的是主要参数；完整数值以 `.ffx` 文件为准（应用到效果后可在 After Effects 中查看）。预设是针对 **1200×400 棋盘格测试背景、900×200 圆角 60 的玻璃轮廓**调校的；换到更大或更小的画面上，`Glass Shape` 的几何尺寸会改变折射的观感，请按你的构图微调。

### 兼容性

- 已验证环境：macOS 26.7.3 (Apple Silicon) + Adobe After Effects 2025 (25.6) + 原版 `KP_LiquidGlass` 1.0 (build 12)。
- 预设的 `Effects Match Name` 是 `KP KP_LiquidGlass`。
- 如果你使用其他名称/匹配名的修改版插件，本预设不能直接应用；这也符合本仓库不发布插件本体或修改版插件的原则。
- 其他 After Effects / 插件版本是否兼容请自行测试。

### 许可

本仓库中的预设、说明和对比截图由 **TuraCyn-zHan** 制作，采用 MIT 许可证，见 [LICENSE](LICENSE)。

- 原插件 **KP_LiquidGlass** 的版权和许可证属于 Viktor Kopeikin，MIT；本仓库没有复制或再分发其代码。
- Apple、macOS 是 Apple Inc. 的商标；本仓库与 Apple 无关。系统截图仅作为兼容性/外观对比参考，相关系统界面权利归 Apple Inc. 所有。

### 反馈

- 本预设的问题、参数建议或使用反馈：欢迎在本仓库开 Issue。
- 插件本身的问题（构建、Metal/GPU 渲染、平台支持）：请到原插件仓库反馈。

---

## English

**Apple macOS 26 Liquid Glass preset for the open-source After Effects plugin KP_LiquidGlass.**

[Download v1.0.0](https://github.com/TuraCyn-zHan/KP-LiquidGlass-Apple-Preset/releases/tag/v1.0.0)

This repository contains **only** an After Effects `.ffx` effect preset, documentation, and comparison images. It does **not** contain the plugin source, plugin binaries, or any modified/renamed build.

### Original plugin

- **Plugin:** KP_LiquidGlass
- **Author:** Viktor Kopeikin ([@viktorkpkn](https://github.com/viktorkpkn))
- **Source / download:** https://github.com/viktorkpkn/KP_LiquidGlass
- **License:** MIT (Copyright © 2026 Viktor Kopeikin)

This is an unofficial community preset, not affiliated with or endorsed by the plugin author. Please obtain and build the plugin from the original repository.

### Usage

1. Install the original KP_LiquidGlass plugin and restart After Effects.
2. Copy `presets/Apple macOS 26.ffx` into `~/Documents/Adobe/After Effects 2025/User Presets/`, then restart AE (or drag the `.ffx` into the Effects & Presets panel).
3. Add KP_LiquidGlass to an **adjustment layer**, then apply the preset from **Effects & Presets → User Presets → Apple macOS 26**.
4. Set `Glass Shape` to your matte/rounded-shape layer. The preset stores no layer reference, because layer indices are composition-specific. With the upstream Option 2 workflow, set the matte layer's opacity to 0%.
5. `Adjustment Mode` and `Underlying Composite` are enabled in the preset, so it samples all layers below the adjustment layer. Make sure Mercury GPU Acceleration (Metal) is enabled; CPU rendering is a passthrough in the upstream plugin.

### Notes

- Verified with macOS 26.7.3 (Apple Silicon), After Effects 2025 25.6, and KP_LiquidGlass 1.0 (build 12).
- Preset effect match name: `KP KP_LiquidGlass`.
- The preset was tuned for a 1200×400 checkerboard test comp with a 900×200 rounded (r=60) glass shape. Adjust geometry/parameters for other compositions.
- The real macOS Dock and NSGlassEffectView captures are reference renders of the system UI, not output of this preset.
- Preset, docs, and comparison images are MIT-licensed; see [LICENSE](LICENSE). Apple and macOS are trademarks of Apple Inc.

### License

MIT © 2026 TuraCyn-zHan for the preset, documentation, and comparison images. The KP_LiquidGlass plugin is © 2026 Viktor Kopeikin and remains under its own MIT license.
