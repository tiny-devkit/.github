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

```mermaid
flowchart TB
    subgraph HOSTS["多端宿主与开发工具 · Hosts & Tooling"]
        direction LR
        WEB["tiny-web<br/>web-sdk · iframe / MessageChannel"]
        IOS["tiny-ios<br/>TinyKit · JSCore · WKWebView / Flutter"]
        AND["tiny-android<br/>TinyKit · V8 11.0 · WebView / Flutter"]
        DEV["tiny-devtool<br/>CLI · HMR · CDP · Web & Electron"]
        WEB ~~~ IOS ~~~ AND ~~~ DEV
    end

    subgraph HOST_LAYER["标准宿主组合层 · tiny-devkit/tiny-host"]
        direction LR
        HKIT["@tiny-devkit/host-kit<br/>跨端 Service / WebView 标准组合 · Realm 隔离"]
        HNATIVE["@tiny-devkit/host-native<br/>移动端原生桥接 · 预热池 · Remote Canvas 2D / WebGL 1.0"]
        HNATIVE -->|"基于"| HKIT
    end

    subgraph CORE["宿主无关核心引擎 · tiny-devkit/tiny（15 个核心包 · 零宿主全局）"]
        direction TB
        subgraph CORE_TOP["编译 · 逻辑树 · 协议与调度"]
            direction LR
            COMP["@tiny-devkit/compiler<br/>WXML · WXSS · .fpcssb → manifest v2"]
            LOGIC["Service 单权威树<br/>runtime (glass-easel / HMR) · api · wxs"]
            PROTO["Bridge & Rust HostCore<br/>二进制 TSNO v1 · 页面栈 · 路由 · Trace"]
            COMP -.->|"产物"| LOGIC -->|"TSNO v1"| PROTO
        end

        subgraph CORE_BOT["双渲染管线 & 平级解耦内置组件"]
            direction LR
            WV["WebView 渲染<br/>renderer-webview（无模板 DOM 镜像）"]
            SKY["Skyline 渲染<br/>skyline-core (Rust) → TSRO → skyline-flutter (Dart)"]
            COMPS["内置组件库（由 host 层装配）<br/>components-web · components-skyline → behaviors"]
            WV ~~~ SKY ~~~ COMPS
        end

        CORE_TOP -->|"TSNO v1 零拷贝分发（WASM / UniFFI / pure C ABI）"| CORE_BOT
    end

    HOSTS -->|"Web / DevTools → host-kit · iOS / Android → host-native"| HOST_LAYER
    HOST_LAYER ==>|"按边界注入：transport · renderer · apiHost · 资源"| CORE

    classDef hostNode fill:#f3e8ff,stroke:#8b5cf6,color:#1e293b,stroke-width:1.2px
    classDef compNode fill:#fef3c7,stroke:#d97706,color:#1e293b,stroke-width:1.2px
    classDef buildNode fill:#e8f4fd,stroke:#3b82f6,color:#1e293b,stroke-width:1.2px
    classDef coreLogic fill:#dcfce7,stroke:#16a34a,color:#1e293b,stroke-width:1.2px
    classDef coreProto fill:#e0e7ff,stroke:#4f46e5,color:#1e293b,stroke-width:1.2px
    classDef coreRender fill:#ffe4e6,stroke:#e11d48,color:#1e293b,stroke-width:1.2px
    classDef coreBehav fill:#f1f5f9,stroke:#64748b,color:#1e293b,stroke-width:1.2px

    class WEB,IOS,AND,DEV hostNode
    class HKIT,HNATIVE compNode
    class COMP buildNode
    class LOGIC coreLogic
    class PROTO coreProto
    class WV,SKY coreRender
    class COMPS coreBehav

    style HOSTS fill:transparent,stroke:#8b5cf6,stroke-width:1.5px,stroke-dasharray:4 3
    style HOST_LAYER fill:transparent,stroke:#d97706,stroke-width:1.5px,stroke-dasharray:4 3
    style CORE fill:transparent,stroke:#16a34a,stroke-width:2px
    style CORE_TOP fill:transparent,stroke:#4f46e5,stroke-width:1px,stroke-dasharray:3 3
    style CORE_BOT fill:transparent,stroke:#e11d48,stroke-width:1px,stroke-dasharray:3 3
```

### 核心特点

- **纯内核、单权威树、二进制零拷贝**：`service` 线程持有唯一的 `glass-easel` 权威逻辑树，通过紧凑二进制 `TSNO v1` 附件与版本化 Bridge 协议零拷贝同步至无模板渲染层；核心内核、渲染层与内置组件库三者边界清晰，由四重静态架构门禁持续守卫。
- **标准宿主组合层，多端无缝嵌入**：通过 `tiny-host` 提供跨端统一的 Service / WebView 组合入口（`@tiny-devkit/host-kit`）与移动端通用胶水（`@tiny-devkit/host-native`，含 Remote Canvas 2D / WebGL 1.0），同一份编译产物可嵌入 Web（iframe / DOM）、iOS 原生（JavaScriptCore + WKWebView / Flutter Skyline）与 Android 原生（Google V8 11.0 + Android WebView / Flutter Skyline），页面栈、路由与 Perfetto Trace 由共享的 Rust HostCore（WASM / UniFFI）统一承载。
- **WebView + Skyline 双渲染管线**：完整对齐微信 WebView + `glass-easel` 语义，同时内置纯 Rust Skyline 引擎（CSS / `float-pigment-forest` 布局 / Worklet）与跨端 Flutter 持久 `RenderObject` 渲染层（纯 C ABI + `dart:ffi` + 二进制 `RenderOp v1`），双渲染器均支持 Canvas 2D 与 WebGL 1.0。
- **全链路工具链与 1:1 对拍验证**：`tiny dev --lan` 支持三层保态组件 HMR、iOS/Android Tiny Explorer 扫码热预览、5 泳道 Perfetto 性能录制与标准 CDP 调试；配套 Web / Electron 混合桌面调试器，以及覆盖微信官方 Demo、ECharts、Vant、WeUI、Taro 3、weapp-vite 的自动化验收与微信行为对拍套件。

### 仓库导航

| 仓库 | 定位 |
| --- | --- |
| [**tiny**](https://github.com/tiny-devkit/tiny) | **核心引擎**：宿主无关编译器、双线程运行时（`glass-easel` 权威树 / `TSNO v1` / 组件 HMR）、Bridge 协议、WXS、`wx.*` API、组件无关的 WebView & Flutter Skyline 渲染层、内置组件库、Rust HostCore & Skyline Core（15 个核心包） |
| [**tiny-host**](https://github.com/tiny-devkit/tiny-host) | **宿主组合层**：跨端标准宿主装配接口（`@tiny-devkit/host-kit`）与移动端通用桥接胶水（`@tiny-devkit/host-native`，含 Remote Canvas 2D / WebGL 1.0 与 Skyline 桥接） |
| [**tiny-web**](https://github.com/tiny-devkit/tiny-web) | **Web 宿主与 SDK**：`@tiny-devkit/host-web`、`@tiny-devkit/web-sdk` 浏览器嵌入 SDK（支持严格 CSP 与预热池）及最小集成示例 |
| [**tiny-ios**](https://github.com/tiny-devkit/tiny-ios) | **iOS 原生宿主**：`TinyKit` Swift Package（JavaScriptCore + WKWebView + Flutter Skyline + Rust HostCore）、`TinyHost`（Tiny Explorer）示例 App 与 `@tiny-devkit/host-ios` |
| [**tiny-android**](https://github.com/tiny-devkit/tiny-android) | **Android 原生宿主**：`TinyKit` Android Library（Google V8 11.0 + Android WebView + Flutter Skyline AAR + Rust HostCore）、`TinyHost`（Compose Tiny Explorer）App 与 `@tiny-devkit/host-android` |
| [**tiny-devtool**](https://github.com/tiny-devkit/tiny-devtool) | **开发工具链**：`@tiny-devkit/cli`（`tiny build` / `tiny dev --lan` · WS HMR · CDP · Perfetto）、Web 调试器、Electron 混合（WebView + Skyline）桌面调试器与无头 Flutter Skyline 嵌入器 |
| [**tiny-tests**](https://github.com/tiny-devkit/tiny-tests) | **测试与对拍**：11 个 WebView 验收小程序 fixtures + 双渲染 `parity-demo`（含 Canvas 2D & WebGL 1.0）、Playwright 浏览器验收宿主与微信对拍脚本 |
| [**tiny-website**](https://github.com/tiny-devkit/tiny-website) | **文档与体验**：预渲染架构技术站点与内嵌在线 Playground（[在线访问](https://tiny-devkit.github.io/tiny-website/)） |

### 快速体验

- **在线试用**：直接打开 [**Tiny 调试器在线版**](https://tiny-devkit.github.io/tiny-website/devtool/index.html) 运行内置真实编译示例，实时查看 Console、Lifecycle 与元素树。
- **深入架构**：从 [**架构文档站点**](https://tiny-devkit.github.io/tiny-website/) 阅读编译器、双线程内核、Bridge 协议、Skyline 渲染管线与新宿主接入指南。
