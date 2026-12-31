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

### 核心特点

- **纯内核、宿主解耦**：`service` 线程持有唯一的 `glass-easel` 权威逻辑树，通过版本化 Bridge 与增量 `nodeOps` 同步至无模板宿主渲染层；内核与渲染层、组件库均解耦并由静态检查守卫依赖边界。
- **标准宿主组合层，多端易接入**：通过 `tiny-host` 提供跨端统一的 Service / WebView 组合接口（`@tiny-devkit/host-kit`）与移动端通用桥接胶水（`@tiny-devkit/host-native`），同一份编译产物可嵌入 Web（iframe / DOM）、iOS 原生（JavaScriptCore + WKWebView / Flutter Skyline）与 Android 原生（QuickJS + Android WebView / Flutter Skyline），页面栈、路由与 Bridge 会话由共享的 Rust HostCore（WASM / UniFFI）统一承载。
- **WebView + Skyline 双渲染架构**：对齐 WeChat WebView + `glass-easel` 基线，同时内置纯 Rust Skyline 引擎与跨端 Flutter 渲染层（纯 C ABI + `dart:ffi`）。
- **完整工具链与对拍验证**：提供 CLI、Web / Electron 桌面调试器，以及覆盖 WeChat Demo、Vant、WeUI、Taro、weapp-vite 等真实项目的自动化验收与微信行为对拍套件。

### 仓库导航

| 仓库 | 定位 |
| --- | --- |
| [**tiny**](https://github.com/tiny-devkit/tiny) | **核心引擎**：宿主无关编译器、双线程运行时、Bridge 协议、WXS、`wx.*` API、WebView/Skyline 内置组件与渲染层（`@tiny-devkit/renderer-webview` / Flutter Skyline）、Rust HostCore & Skyline Core（15 个核心包） |
| [**tiny-host**](https://github.com/tiny-devkit/tiny-host) | **宿主组合层**：跨端标准宿主装配接口（`@tiny-devkit/host-kit`）与原生客户端通用桥接胶水（`@tiny-devkit/host-native`），供 Web / iOS / Android 等多端宿主统一接入 |
| [**tiny-web**](https://github.com/tiny-devkit/tiny-web) | **Web 宿主与 SDK**：`@tiny-devkit/host-web`、`@tiny-devkit/web-sdk` 浏览器嵌入 SDK 及最小集成示例 |
| [**tiny-ios**](https://github.com/tiny-devkit/tiny-ios) | **iOS 原生宿主**：`TinyKit` Swift Package（WKWebView + Flutter Skyline + JSCore + Rust HostCore）、`TinyHost` 示例 App 与 `@tiny-devkit/host-ios` |
| [**tiny-android**](https://github.com/tiny-devkit/tiny-android) | **Android 原生宿主**：`TinyKit` Android Library（Android WebView + Flutter Skyline + QuickJS + Rust HostCore）、`TinyHost`（Tiny Explorer）Compose App 与 `@tiny-devkit/host-android` |
| [**tiny-devtool**](https://github.com/tiny-devkit/tiny-devtool) | **开发工具链**：`@tiny-devkit/cli`（`tiny build` / `tiny dev`）、Web 调试器、Electron 混合（WebView + Skyline）桌面调试器与 Skyline 桌面嵌入器 |
| [**tiny-tests**](https://github.com/tiny-devkit/tiny-tests) | **测试与对拍**：12+ 一致性验收小程序 fixtures（含双渲染 `parity-demo`）、Playwright 浏览器验收宿主与 WeChat 对拍脚本 |
| [**tiny-website**](https://github.com/tiny-devkit/tiny-website) | **文档与体验**：预渲染架构说明站点与内嵌在线 Playground（[在线访问](https://tiny-devkit.github.io/tiny-website/)） |

### 快速体验

- **在线试用**：直接打开 [**Tiny 调试器在线版**](https://tiny-devkit.github.io/tiny-website/devtool/index.html) 运行内置示例小程序，查看 Console、生命周期与元素树。
- **了解内部实现**：从 [**架构文档站点**](https://tiny-devkit.github.io/tiny-website/) 阅读编译器、双线程运行时、Bridge 协议与新宿主接入指南。
