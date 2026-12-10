# 口袋奇兵国际版助手

面向《口袋奇兵》国际版 H5 玩法的辅助工具，提供 Windows 上的 Microsoft Edge 扩展和 Android APK。两端共用 PocketCC 游戏内功能面板，按需开启日常领取、联盟协作、采集、打野、雷达及活动等功能。

本项目适配从 [国际版入口](https://online.567hcst.com/index.html) 进入、在 `h5.567hcst.com/index.html` 运行的游戏。请按平时的方式登录自己的区服和角色。

## 下载

| 平台 | 当前版本 | 安装包 | 对应源码 |
| --- | --- | --- | --- |
| Windows · Microsoft Edge | v0.3.0 | [Edge 扩展 ZIP](./PocketCC-Edge-0.3.0.zip) | [Edge 源码 ZIP](./PocketCC-Edge-0.3.0-source.zip) |
| Android 8.0 及以上 | v0.3.0 测试 3 | [Android APK](./PocketCC-Android-0.3.0-test3.apk) | [Android 源码 ZIP](./PocketCC-Android-0.3.0-test3-source.zip) |

点击上表的链接进入文件页，然后点击 **Download raw file** 保存单个文件。单文件下载报错时，可以下载整库 ZIP，解压后找到所需的安装包。 [下载整库 ZIP](https://github.com/hulinjie2005-collab/topwar-international-assistant/archive/refs/heads/main.zip)

下载后可核对 [SHA-256 校验值](./SHA256SUMS.txt)。

## Edge 扩展

### 首次安装

1. 下载并解压 **Edge 扩展 ZIP**。在解压目录里找到 `edge-extension`，确认里面直接有 `manifest.json`。
2. 在 Edge 地址栏输入 `edge://extensions`，开启「开发人员模式」，点「加载解压缩的扩展」并选择这个 `edge-extension` 文件夹。
3. 从常用入口进入游戏，登录并进入角色主城。点 Edge 工具栏的扩展图标，打开「口袋奇兵国际版 · 联盟助手」。
4. 在工具栏弹窗里点「打开 PocketCC 功能面板」。游戏页里的 PocketCC 浮动图标也可以开关面板。

需要对照浏览器的菜单和按钮时，可查看 [Microsoft Edge 本地安装说明](https://learn.microsoft.com/microsoft-edge/extensions/getting-started/extension-sideloading)。

### 设置键盘快捷键

在 Edge 地址栏输入 `edge://extensions/shortcuts`，找到「口袋奇兵国际版 · 联盟助手」，给「激活扩展」设置一个组合键。在游戏标签页按这个组合键即可打开工具栏弹窗，再点「打开 PocketCC 功能面板」。

### 覆盖更新

1. 将新版 ZIP 解压到临时位置。
2. 将新版 `edge-extension` **里面**的文件及 `panel` 子文件夹复制到 Edge 原先加载的目录，选择替换同名文件。保留原加载目录的路径。
3. 回到 `edge://extensions`，在原来的扩展卡片上点「重新加载」，再刷新游戏标签页。
4. 重新打开工具栏弹窗，在右上角确认版本号。

## Android 安卓助手

### 安装与登录

1. 在安卓手机上下载 APK，或从电脑把 APK 传到手机。从手机的「下载」目录或文件管理器打开它。
2. 如果系统要求允许安装此来源的应用，按提示对当前打开 APK 的浏览器或文件管理器授权，再返回安装页面。
3. 安装后打开「口袋奇兵国际版助手」，点「去玩」，再按平时的方式登录。助手内的登录会话单独保存，首次打开时请在助手里登录一次。
4. 进入角色主城后，点顶部「面板」或游戏画面里的 PocketCC 浮动图标。助手可以和原游戏 App 同时安装。

入口页跳转卡住时，可点顶部「菜单 → 直达游戏 H5 页」。需要回到入口时，点「菜单 → 返回游戏入口」。在游戏内使用系统返回键或侧边返回手势时，会优先收起当前打开的菜单、面板或弹窗。

### 覆盖更新

下载新版 APK 后直接打开，按系统提示更新。旧版和新版使用相同包名及签名时，可覆盖安装。本仓库当前 APK 的包名为 `local.pocketcc.intl`，版本号为 `0.3.0-android.3`。如系统报告签名不一致，请先在旧版面板导出设置，再决定是否卸载重装。卸载会清除该 App 的本地设置和登录状态。 [Android 应用更新条件](https://developer.android.com/google/play/app-updates#how-android-handles-app-updates)

## 使用游戏内功能

面板按玩家、联盟、活动、CQ26 印石、战斗和系统分组。新装时自动任务默认关闭。第一次使用可先打开一个常用功能，在对应玩法开启时确认游戏内的实际效果，再开启其他功能。

Edge 工具栏弹窗还可以查看联盟帮助、联盟礼物和邮件概览，也能打开背包或切换主城和大地图。需要操作游戏内的帮助或礼物按钮时，先在游戏里打开相应面板。

### 将 Edge 设置导入安卓

1. 在 Edge 游戏内的 PocketCC 面板里打开「系统设置 → 设置备份」，点「导出设置」。
2. 将导出的 `pocketcc-*.json` 传到安卓手机。
3. 在安卓助手登录对应角色、进入主城，打开 PocketCC 的「系统设置 → 设置备份 → 导入设置」。
4. 选中 JSON 文件并确认同名设置的覆盖。备份包含功能开关和参数，登录状态、当日计数及运行记录各自保留在原设备上。

## 验证情况

Edge 扩展的上一版已有用户反馈可用。当前 v0.3.0 的六个设置页已在 Edge 本地测试环境打开。安卓测试 3 的安装包签名已校验，登录后的启动、返回手势和设置导入逻辑已有本地测试。各区服的活动开放情况和具体自动操作仍以游戏内结果为准。

## 上游项目与许可

游戏内功能面板及相关模块改编自 **oldmanpushcart** 的 [PocketCC](https://github.com/oldmanpushcart/pocketcc)，本项目基于 [上游提交 8a5c015](https://github.com/oldmanpushcart/pocketcc/tree/8a5c015955f759f1521f1443a6eaa3a6c2e2a0f9) 进行国际版适配。上游的原始入口及登录说明见原项目。本仓库的使用教程对应上面列出的国际版入口。

项目沿用 **GNU GPL v3**，许可全文见 [LICENSE](./LICENSE)。两端的对应源码及各自的构建说明可在上面的下载表取得。
