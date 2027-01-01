<!-- <p align="center">
  <img src="./logo.png" width="88" alt="Tiny DevKit" />
</p> -->

<h2 align="center">Tiny DevKit</h2>

<p align="center">
  基于 <strong>glass-easel</strong> 的宿主无关小程序引擎、多端宿主与开发工具链<br/>
  <em>A host-independent mini-program engine, multi-platform hosts, and developer toolchain</em>
</p>

<p align="center">
  <a href="https://tiny-devkit.github.io/tiny-website/">架构文档</a> ·
  <a href="https://tiny-devkit.github.io/tiny-website/devtool/index.html">在线调试器</a> ·
  <a href="https://github.com/tiny-devkit/tiny">核心引擎</a>
</p>

---

### 架构总览

Tiny 按职责拆分为**多端宿主与工具链 → 标准宿主组合层 → 宿主无关纯内核**三层：核心引擎 `tiny-devkit/tiny` 零宿主全局依赖，渲染层与内置组件库平级解耦，所有平台能力均通过显式边界注入。

<p align="center">
  <img src="./architecture.png" width="100%" alt="Tiny DevKit 架构总览" />
</p>

### 核心特点

- **纯内核、单权威树、二进制零拷贝**：`service` 线程持有唯一的 `glass-easel` 权威逻辑树，通过紧凑二进制 `TSNO v1` 附件与版本化 Bridge 协议零拷贝同步至无模板渲染层；核心内核、渲染层与内置组件库三者边界清晰，由四重静态架构门禁持续守卫。
- **标准宿主组合层，多端无缝嵌入**：通过 `tiny-host` 提供跨端统一的 Service / WebView 组合入口（`@tiny-devkit/host-kit`）与原生 / 桌面通用桥接胶水（`@tiny-devkit/host-native`，含 Remote Canvas 2D / WebGL 1.0 与页面行为桥），同一份编译产物可嵌入 Web（iframe / DOM）、iOS 原生（JavaScriptCore + WKWebView / Flutter Skyline）、Android 原生（Google V8 11.0 + Android WebView / Flutter Skyline）与 Electron 桌面端（Guest `<webview>` + 无头 Flutter Skyline），页面栈、路由与 Perfetto Trace 由共享的 Rust HostCore（WASM / UniFFI）统一承载。
- **WebView + Skyline 双渲染管线**：完整对齐微信 WebView + `glass-easel` 语义（页面滚动、下拉刷新、`page-meta` 等双渲染器行为统一），同时内置纯 Rust Skyline 引擎（增量样式与结构化属性失效、`float-pigment-forest` 布局、Worklet）与跨端 Flutter 持久 `RenderObject` 渲染层（纯 C ABI + `dart:ffi` + 二进制 `RenderOp v1`），双渲染器均支持 Canvas 2D 与 WebGL 1.0。
- **桌面端 Companion IDE、全链路工具链与 1:1 对拍验证**：提供 macOS-first **Electron Companion IDE**（基于 `@tiny-devkit/host-native` 混合 WebView 与 `utilityProcess` 无头 Flutter Skyline + `JavaScriptCore` Worklet 渲染，内嵌真实 Chromium V8 DevTools 与 WXML / AppData / Network / Storage / Trace / Sensor 语义面板，并支持 `tiny open` / `tiny ide` 自动化）；`tiny dev --lan` 支持三层保态组件 HMR、iOS/Android Tiny Explorer 扫码热预览、5 泳道 Perfetto 录制与标准 CDP 调试；配套覆盖微信官方 Demo、ECharts、Vant、WeUI、Taro 3、weapp-vite 的自动化验收与微信行为对拍套件。

### 仓库导航

| 仓库 | 定位 |
| --- | --- |
| [**tiny**](https://github.com/tiny-devkit/tiny) | **核心引擎**：宿主无关编译器、双线程运行时（`glass-easel` 权威树 / `TSNO v1` / 组件 HMR）、Bridge 协议、WXS、`wx.*` API、组件无关的 WebView & Flutter Skyline 渲染层、内置组件库、Rust HostCore & Skyline Core（15 个核心包） |
| [**tiny-host**](https://github.com/tiny-devkit/tiny-host) | **宿主组合层**：跨端标准宿主装配接口（`@tiny-devkit/host-kit`）与原生 / 桌面通用桥接胶水（`@tiny-devkit/host-native`，含 Remote Canvas 2D / WebGL 1.0、页面行为与 Skyline 桥接），供 Web / iOS / Android / Electron 桌面端统一接入 |
| [**tiny-web**](https://github.com/tiny-devkit/tiny-web) | **Web 宿主与 SDK**：`@tiny-devkit/host-web`、`@tiny-devkit/web-sdk` 浏览器嵌入 SDK（支持严格 CSP 与预热池）及最小集成示例 |
| [**tiny-ios**](https://github.com/tiny-devkit/tiny-ios) | **iOS 原生宿主**：`TinyKit` Swift Package（JavaScriptCore + WKWebView + Flutter Skyline + Rust HostCore）、`TinyHost`（Tiny Explorer）示例 App 与 `@tiny-devkit/host-ios` |
| [**tiny-android**](https://github.com/tiny-devkit/tiny-android) | **Android 原生宿主**：`TinyKit` Android Library（Google V8 11.0 + Android WebView + Flutter Skyline AAR + Rust HostCore）、`TinyHost`（Compose Tiny Explorer）App 与 `@tiny-devkit/host-android` |
| [**tiny-devtool**](https://github.com/tiny-devkit/tiny-devtool) | **开发工具链**：`@tiny-devkit/cli`（`tiny build` / `tiny dev --lan` / `tiny open` / `tiny ide` · WS HMR · CDP · Perfetto）、Web 调试器、macOS-first Electron Companion IDE（混合 WebView + 无头 Flutter Skyline、内嵌 Chromium DevTools 与语义面板）及桌面 Skyline + `JavaScriptCore` Worklet N-API 嵌入器 |
| [**tiny-tests**](https://github.com/tiny-devkit/tiny-tests) | **测试与对拍**：11 个 WebView 验收小程序 fixtures + 双渲染 `parity-demo`（含页面行为、Canvas 2D & WebGL 1.0）、Playwright 浏览器验收宿主与微信对拍脚本 |
| [**tiny-website**](https://github.com/tiny-devkit/tiny-website) | **文档与体验**：预渲染架构技术站点与内嵌在线 Playground（[在线访问](https://tiny-devkit.github.io/tiny-website/)） |

### 快速体验

- **在线试用**：直接打开 [**Tiny 调试器在线版**](https://tiny-devkit.github.io/tiny-website/devtool/index.html) 运行内置真实编译示例，实时查看 Console、Lifecycle 与元素树。
- **深入架构**：从 [**架构文档站点**](https://tiny-devkit.github.io/tiny-website/) 阅读编译器、双线程内核、Bridge 协议、Skyline 渲染管线、桌面端 Companion IDE 与新宿主接入指南。
