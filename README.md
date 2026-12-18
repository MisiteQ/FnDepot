# MisiteQ 的 FnDepot 应用源

本仓库是 [FnDepot](https://github.com/EWEDLCM/FnDepot) 外部应用源（V2 规范），提供飞牛 fnOS 第三方应用的安装索引。在 FnDepot 客户端中添加本仓库地址后，即可搜索并一键安装 / 升级其中的应用。

## 📥 如何添加本应用源

1. 在飞牛 fnOS 上安装并打开 **FnDepot** 客户端
2. 进入「应用源 / 源管理」，选择添加 GitHub 仓库源
3. 填入本仓库地址：
```
https://github.com/MisiteQ/FnDepot
```
4. 保存后即可在应用列表中搜索到本源提供的应用

也可以直接添加 `fnpack.json` 直链： `https://raw.githubusercontent.com/MisiteQ/FnDepot/main/fnpack.json`

## 📦 源内应用

| 应用 | 说明 | 架构 |
|---|---|---|
| [惬意阅读 (QYRead)](https://github.com/MisiteQ/FnDepot/blob/main/qyread/README.md) | 飞牛上的私人书库与阅读中心：多格式书库（TXT/EPUB/MOBI/AZW3/PDF/CBZ/CBR/CB7）、小说聚合搜索下载（可暂停/继续/取消）、沉浸阅读、Edge 听书、批注笔记与阅读统计 | x86 / arm |
| [飞牛监控 (fnMonitor)](https://github.com/MisiteQ/FnDepot/blob/main/fnmonitor/README.md) | fnOS 系统监控面板：实时监控 CPU / 内存 / 磁盘 / 网络 / 温度 / 功耗 / GPU 与 Docker，支持流量统计、功耗统计、历史趋势与数据持久化 | x86 / arm |
| [GitHub++ 加速器 (github-plus-plus)](https://github.com/MisiteQ/FnDepot/blob/main/github-plus-plus/README.md) | 飞牛 NAS 上的 GitHub / Docker 加速器：智能测速自动择优加速通道，支持 Git 克隆、网页加速、Release/raw 下载与 Docker 拉取加速，内置 Web 控制台 | x86 / arm |
| [时钟天气 QTWeather](https://github.com/MisiteQ/FnDepot/blob/main/com.qweather.widget/README.md) | 飞牛桌面时钟+天气小部件：大号时钟（秒/公历/农历）与实时天气、5 天预报可独立开关，设置中心支持全透明、配色、字号与自定义字体，中国天气网数据无需 API Key | x86 / arm |
| [QLink2Desktop](https://github.com/MisiteQ/FnDepot/blob/main/qlink2desktop/README.md) | 把本机端口、Docker 容器、局域网或公网服务一键放到飞牛桌面：自动发现本机端口与容器一键注册为原生桌面应用，支持反向代理、SSH 隧道、四层端口转发（TCP/UDP）、网页快捷方式、文字图标生成、自动抓取站点图标（查找过程可见）、外网访问四模式可选（飞牛 ID / 仅内网 / fnOS 反代 / 自定义公网反代），飞牛统一网关零端口接入 | x86 / arm |
| [炸弹杰克 (bombjackgame)](https://github.com/MisiteQ/FnDepot/blob/main/bombjackgame/README.md) | 经典 FC 游戏《Mighty Bomb Jack》（Tecmo/Tehkan，1986 街机/1987 FC）完全离线版：桌面窗口直接游玩，6 槽位磁盘存档、自定义按键、暂停、截图、音量、全屏，无端口无后台 | x86 / arm |
| [QDD 文档分发](https://github.com/MisiteQ/FnDepot/blob/main/qdocumentdistributor/README.md) | fnOS 文档分发与授权工具：多目录扫描自动分类、全类型在线预览（图片/PDF/Office/音视频）、批量打包 / Excel 导出、多用户目录授权 | x86 / arm |
| [QReNamer 批量重命名](https://github.com/MisiteQ/FnDepot/blob/main/QReNamer/README.md) | fnOS 批量文件重命名工作台：规则链（替换/删除/插入/序号/大小写/简繁/元数据）、实时预览、冲突检测、预设保存，对标桌面端 renamer 交互 | x86 |

## 🗂 仓库结构

```
FnDepot/
├── fnpack.json              # FnDepot V2 应用源索引（根目录，文件名固定）
├── README.md                # 本说明
├── qyread/                  # 惬意阅读应用目录
│   ├── ICON.PNG             # 应用图标
│   ├── README.md            # 应用详情说明
│   └── fpk/                 # 各架构安装包
│       ├── qyread-0.1.30-x86.fpk
│       └── qyread-0.1.30-arm.fpk
├── fnmonitor/               # 飞牛监控应用目录
│   ├── ICON.PNG             # 应用图标
│   ├── README.md            # 应用详情说明
│   ├── docs/screenshots/    # 设置页等截图
│   └── fpk/                 # 安装包（x86 / arm 分架构）
│       ├── fnmonitor-2.42.35-x86.fpk
│       └── fnmonitor-2.42.35-arm.fpk
├── github-plus-plus/        # GitHub++ 加速器应用目录
│   ├── ICON.PNG             # 应用图标
│   ├── README.md            # 应用详情说明
│   └── fpk/                 # 各架构安装包
│       ├── github-plus-plus-1.0.7-x86.fpk
│       └── github-plus-plus-1.0.7-arm.fpk
├── com.qweather.widget/     # 时钟天气 QTWeather 应用目录（内部标识沿用 com.qweather.widget）
│   ├── ICON.PNG             # 应用图标
│   ├── README.md            # 应用详情说明
│   └── fpk/                 # 各架构安装包
│       ├── com.qweather.widget-3.0.8-x86.fpk
│       └── com.qweather.widget-3.0.8-arm.fpk
├── bombjackgame/            # 炸弹杰克应用目录
│   ├── ICON.PNG             # 应用图标
│   ├── README.md            # 应用详情说明
│   └── fpk/                 # 各架构安装包（纯 WebAssembly，x86/arm 通用核心）
│       ├── bombjackgame-1.0.5-x86.fpk
│       └── bombjackgame-1.0.5-arm.fpk
├── qlink2desktop/           # QLink2Desktop 应用目录
│   ├── ICON.PNG             # 应用图标
│   ├── README.md            # 应用详情说明
│   └── fpk/                 # 各架构安装包
│       ├── qlink2desktop-1.2.10-x86.fpk
│       └── qlink2desktop-1.2.10-arm.fpk
└── qdocumentdistributor/   # QDD 文档分发应用目录
    ├── ICON.PNG             # 应用图标
    ├── README.md            # 应用详情说明
    └── fpk/                 # 各架构安装包
        ├── qdocumentdistributor-1.0.8-x86.fpk
        └── qdocumentdistributor-1.0.8-arm.fpk
```
`fnpack.json` 中的资源与安装包均使用相对路径定位，随仓库一起分发。

## 🔧 规范

本源遵循 [FnDepot 外部应用源 V2 编写说明](https://github.com/EWEDLCM/FnDepot/blob/main/README.md)：根目录 `fnpack.json` 包含 `schema_version: "2"`、`source_info` 与 `apps`，应用键名与 FPK manifest 的 `appname` 一致。

## ⚠️ 说明

外部源由用户自行添加，仅在用户本地客户端中生效。应用的代码、安装包安全性与运行稳定性由应用开发者负责。
