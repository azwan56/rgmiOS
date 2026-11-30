# RGM iOS 原生 App (rgm-cn-ios)

本仓库为 **RGM（万跑）iOS 原生客户端** 的独立代码仓库，与 Web 网站端、微信小程序端（`rgm-cn`）完全隔离，独立进行版本管理、编译调试与 App Store 打包发布。

工程采用 **SwiftUI + Swift Concurrency (`async/await`) + HealthKit + Sign in with Apple** 纯原生构建，直接在 Mac 的 Xcode 中即可编译、真机调试与打包。

---

## 1. 架构与后端对接

本仓库仅包含 iOS 客户端原生代码，通过 HTTPS RESTful API 对接线上后端服务 (`https://rgm.vanpower.net`)：

- `/api/auth/*` — 账号认证（Sign in with Apple / 微信 / 佳明 / 高驰）
- `/api/sync/*` — 手表同步与 Apple HealthKit 运动/健康数据上传
- `/api/coach/*` — Canova AI 智能教练与训练计划
- `/api/profile/*` — 跑者生理指标、跑量目标与档案管理
- `/api/team/*` — 跑团、排行榜与战报动态

API 地址配置位于 `RGM/Services/APIService.swift`。

---

## 2. 如何在 Xcode 中打开与运行

### 第一步：打开工程
在仓库根目录运行：
```bash
open RGM.xcodeproj
```
或在 Xcode 菜单点击 `File` -> `Open...`，选择根目录下的 **`RGM.xcodeproj`**。

### 第二步：选择目标机型并运行
1. 在 Xcode 顶部工具栏选择您的 **iPhone 真机**或任意 **iOS Simulator**（需 iOS 16.0+）。
2. 按 `Cmd + R`（或点击 ▶️ Run 按钮）编译并运行。

### 命令行构建验证
```bash
xcodebuild -project RGM.xcodeproj -scheme RGM -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
```

---

## 3. 工程目录结构

```text
rgm-cn-ios/
├── RGM.xcodeproj/                  # Xcode 原生工程文件
├── RGM/
│   ├── App/
│   │   ├── RGMApp.swift            # App 主入口与生命周期
│   │   └── AppState.swift          # 全局响应式状态管理
│   ├── Models/
│   │   └── Models.swift            # 数据模型
│   ├── Services/
│   │   ├── APIService.swift        # RESTful API 客户端
│   │   ├── StorageManager.swift    # 本地持久化、会话与 HealthKit 管理
│   │   └── MorningBriefingManager.swift # 晨间简报管理
│   ├── Theme/
│   │   └── Theme.swift             # 暗黑科技风主题配色与组件样式
│   ├── Views/
│   │   ├── MainTabView.swift       # 原生底部导航栏
│   │   ├── Dashboard/              # 看板、运动列表、GPS 轨迹详情
│   │   ├── Coach/                  # Canova AI 教练对话与计划
│   │   ├── Analysis/               # 深度训练负荷与 VDOT 配速分析
│   │   ├── Recovery/               # 恢复与健康状态视图
│   │   └── Profile/                # 个人中心、Apple 登录与手表绑定
│   ├── Assets.xcassets/            # App 图标、启动页与配色资源
│   ├── Info.plist                  # 权限声明与 App 基础配置
│   └── RGM.entitlements            # 原生能力配置（Sign in with Apple / HealthKit 等）
├── project.yml                     # XcodeGen 工程配置文件
├── .gitignore
└── README.md
```

---

## 4. 使用 XcodeGen 重新生成工程（可选）

若新增或删除了 `RGM/` 下的 Swift 文件且使用 XcodeGen 管理工程，可在仓库根目录执行：
```bash
xcodegen generate
```
> 注意：运行 `xcodegen generate` 会按 `project.yml` 重新生成 `RGM.xcodeproj`，执行前请确认 `project.yml` 已同步最新的 Signing / Capabilities / Entitlements 配置。
