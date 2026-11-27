# Project github-ready 

 Created at 2026-11-27 10:58:25 
 folder D:\COOL\ZCODE\折纸\github-ready�� Android 应用。本项目提供源代码，用户可自行构建 APK。

## 📁 项目结构

```
github-ready/
├── www/                      # 网站静态资源 (核心)
│   ├── index.html            # 应用入口
│   ├── manifest.webmanifest  # PWA 配置
│   ├── sw.js                 # Service Worker
│   ├── config.js             # 应用配置
│   └── assets/               # CSS, JS, Ruffle 播放器，图标
│       ├── css/
│       ├── js/
│       ├── ruffle/           # Flash 模拟器
│       └── icons/
├── android/                  # Android 原生工程
│   ├── app/
│   │   ├── src/main/
│   │   │   ├── AndroidManifest.xml
│   │   │   ├── java/         # 原生 Java/Kotlin 代码
│   │   │   └── res/          # 资源文件
│   │   └── build.gradle      # 应用构建配置
│   ├── build.gradle          # 项目构建配置
│   ├── gradle.properties     # Gradle 全局配置
│   ├── gradle-wrapper.properties  # Gradle Wrapper 配置
│   ├── variables.gradle      # 变量定义
│   ├── settings.gradle       # Gradle 设置
│   └── gradlew / gradlew.bat # Gradle Wrapper 脚本
├── capacitor.config.json     # Capacitor 配置
├── package.json              # npm 依赖和脚本
├── package-lock.json         # 依赖锁定文件
├── LICENSE                   # MIT 许可证
└── .gitignore                # Git 忽略配置
```

## 🔧 环境要求

### 必需软件
- **Node.js** 16.x 或更高版本
- **npm** 或 **Yarn**
- **Android SDK** (API 34+)
- **JDK** 17.x 或更高版本

### 可选软件
- **capacitor-cli** (可通过 npm 全局安装)
- **Android Studio** (用于调试和可视化编辑)

## 🚀 构建 APK 步骤

### 1. 安装 Node.js 依赖
```bash
cd github-ready
npm install
```

### 2. 同步 Android 资源
```bash
npx cap sync android
```

### 3. 配置本地 SDK (首次运行)
创建 `local.properties` 文件在 `android/` 目录：
```properties
sdk.dir=/path/to/your/AndroidSDK
```

### 4. 构建 Debug APK
```bash
cd android
# Windows
gradlew.bat assembleDebug

# Linux / macOS
./gradlew assembleDebug
```

构建完成后，APK 位于：
`android/app/build/outputs/apk/debug/app-debug.apk`

## 📱 安装运行

### 在 Android 设备上安装
1. 将生成的 APK 传输到手机
2. 启用 "未知来源应用安装"
3. 点击 APK 文件安装
4. 打开应用即可使用

### 在 Android Studio 中运行
1. 打开 `android/` 文件夹到 Android Studio
2. 等待 Gradle 同步完成
3. 选择运行设备
4. 点击运行按钮

## 🎨 功能特点

- **离线使用**：无需网络连接即可查看所有折纸教程
- **PWA 支持**：支持添加到桌面，像原生应用一样运行
- **全屏体验**：长按动画画面可全屏横屏播放
- **收藏功能**：可收藏喜欢的教程，离线缓存
- **快速搜索**：支持按名称、分类快速查找教程

## 🏗️ 构建选项

### 清洁构建 (推荐)
```bash
cd android
gradlew clean assembleDebug
```

### 释放版构建
```bash
cd android
gradlew assembleRelease
```

### 使用 Ruffle 自托管播放器
Ruffle 播放器已内嵌在 `www/assets/ruffle/` 目录，无需额外配置。

## 🔍 项目说明

### 网站架构
- **单页应用 (SPA)**：采用 Hash 路由技术
- **原生 HTML/CSS/JS**：无框架，轻量级设计
- **PWA 支持**：支持离线缓存和桌面安装
- **Ruffle 集成**：Flash SWF 动画模拟播放

### 数据源
内容从 `cn.origami-club.com` 和 `en.origami-club.com` 抓取并镜像到本地，包含：
- 折纸教程图文
- SWF 动画文件
- 分类索引和搜索数据

### 版权说明
本项目的文字、图片、动画等内容版权归原网站作者所有。本项目仅作为个人学习和研究用途，**不部署到公网**。网站内保留了原站的署名与来源链接。

## 🗑️ 已清理的内容

以下文件/目录未上传，需要用户自行构建：

- `node_modules/` - Node 依赖包 (通过 `npm install` 安装)
- `*.apk` - 已编译的 APK 安装包
- `android/build/` - Android 构建产物
- `android/.gradle/` - Gradle 缓存
- `local.properties` - 本地 SDK 路径配置 (需用户自行创建)

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！请确保：

1. 保持代码风格一致
2. 添加必要的注释
3. 更新相关文档
4. 测试功能是否正常

## 🔄 GitHub Actions 自动构建

本项目配置了 GitHub Actions 自动构建 APK：

### 触发方式

1. **推送 Tag** 时自动构建（推荐）：
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```
   
2. **手动触发**：在 GitHub 仓库页面点击 "Actions" → "Build and Release APK" → "Run workflow"

### 构建产物

- **Debug APK**：包含完整日志，适合测试
- **Release APK**：优化签名，适合发布

### 下载 APK

构建完成后，APK 文件会在 GitHub Release 页面自动上传：
https://github.com/your-username/origami-club/releases

## 📄 许可证

[MIT License](LICENSE)

---

**最后更新**: 2024 年 11 月 27 日  
**维护者**: 折纸社团队
