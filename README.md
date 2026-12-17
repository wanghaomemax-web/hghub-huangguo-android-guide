# 黄果短剧还不会下的！！我手把手教你，奶妈级教程

![黄果短剧奶妈级教程](assets/cover.png)

不用到处找安装包，也不用猜插件地址。照着下面 6 步做，装好 HGhub、导入黄果短剧插件，返回主页就可以看。

> 本教程包含成人内容显示开关的设置，仅供成年人使用。请遵守你所在地的法律法规。

## 先看清楚：你下载的是什么

| 项目 | 内容 |
| --- | --- |
| 应用名称 | HGhub |
| 应用版本 | `0.0.6` |
| Android 包名 | `com.hghub.player` |
| 安装包 | `HGhub-0.0.6-arm64-v8a.apk` |
| 支持架构 | `arm64-v8a` |
| 系统要求 | Android 7.0 或更高版本 |
| 文件大小 | 约 13.1 MiB |
| SHA-256 | `d58d2e8484bf8a2eef090286a0df4b184e743fd488ec0d816d618d28691f775f` |

插件信息：

| 项目 | 内容 |
| --- | --- |
| 插件名称 | 黄果短剧 |
| 插件 ID | `hghub.huangguo` |
| 插件版本 | `1.0.1` |
| 插件来源 | [brady2037/hghub-plugin](https://github.com/brady2037/hghub-plugin) |

## 奶妈级操作步骤

### 1. 下载安装包

打开本仓库的 [Releases](../../releases/latest)，或直接点击下面的安装包下载：

[下载 HGhub-0.0.6-arm64-v8a.apk](https://github.com/wanghaomemax-web/hghub-huangguo-android-guide/releases/download/v0.0.6/HGhub-0.0.6-arm64-v8a.apk)

下载完成后不要改文件名，先确认文件大小正常。需要核对文件是否完整时，可以校验上面的 SHA-256。

### 2. 把应用安装到手机桌面并打开

1. 在手机文件管理器或浏览器下载记录里找到刚下载的 APK。
2. 点击 APK 并按系统提示完成安装。
3. 如果系统提示不允许安装未知应用，只对你正在使用的浏览器或文件管理器开启“允许安装未知应用”，装完后可以再关掉。
4. 安装成功后，回到手机桌面打开 **HGhub**。
5. 第一次打开时首页会提示“添加片源后开始观看”，先不要点中间的按钮，直接点右下角 **我的**，位置看下图红框。

<p align="center">
  <img src="assets/screenshots/01-open-my.jpg" width="360" alt="打开 HGhub 后点击右下角我的">
</p>

### 3. 先打开“显示成人内容”

进入 **我的** 页面后，点击右上角的 **设置齿轮**，位置看下图红框。

<p align="center">
  <img src="assets/screenshots/02-open-settings.jpg" width="360" alt="在我的页面点击右上角设置齿轮">
</p>

进入设置后向下滑动，找到 **插件与内容 → 显示成人内容**，点击右侧开关把它打开。下图截图里开关还是灰色的关闭状态，点完以后变成蓝色才算打开成功；黄色框就是要点的开关。

<p align="center">
  <img src="assets/screenshots/03-enable-adult-content.jpg" width="360" alt="在设置中打开显示成人内容开关">
</p>

这一步要放在导入插件之前。黄果短剧插件带有成人内容标记，如果没先打开这个开关，导入时可能看不到插件，或者导入后不显示。

### 4. 打开插件中心

返回 **我的** 页面，点击 **插件中心**，位置看下图红框。

<p align="center">
  <img src="assets/screenshots/04-open-plugin-center.jpg" width="360" alt="在我的页面点击插件中心">
</p>

### 5. 填入插件订阅地址

进入插件中心后，先点顶部的 **导入与订阅**。然后在“从网址导入插件或订阅列表”的输入框里，完整粘贴下面这一整行，不要多空格，也不要漏掉最后的 `manifest.json`：

```text
https://raw.githubusercontent.com/brady2037/hghub-plugin/main/manifest.json
```

粘贴完成后，点击 **读取列表或插件**。要点的标签页、输入框和按钮都已经在下图框出来了。

<p align="center">
  <img src="assets/screenshots/05-import-subscription.jpg" width="360" alt="在导入与订阅页面粘贴插件地址并点击读取列表或插件">
</p>

### 6. 导入插件并返回首页

读取成功后，页面下方会出现 **HGhub 黄果短剧插件** 预览。确认 **黄果短剧** 前面的复选框已经勾选，插件 ID 是 `hghub.huangguo`、版本是 `v1.0.1`，然后点击左下角蓝色的 **导入所选插件（1）**。确认区域看红框，导入按钮看黄框。

<p align="center">
  <img src="assets/screenshots/06-import-plugin.jpg" width="360" alt="确认勾选黄果短剧并点击导入所选插件">
</p>

导入完成后返回 **首页**。能看到推荐内容，并能点击 **观看完整作品**，就说明已经装好了，之后从首页、搜索或分类进入观看即可。

<p align="center">
  <img src="assets/screenshots/07-home-success.jpg" width="360" alt="导入成功后返回首页观看">
</p>

到这里就装完了。以后插件更新时，回到 **插件中心 → 导入与订阅** 刷新订阅即可，不需要重新安装 APK。

## 常见问题

### 粘贴地址后导入失败

先检查三件事：

1. **显示成人内容** 是否已经打开。
2. 地址是否完整复制，尤其是最后的 `manifest.json`。
3. 手机网络能否正常打开 GitHub Raw。

如果 GitHub Raw 打不开，可以改用 jsDelivr 镜像地址：

```text
https://cdn.jsdelivr.net/gh/brady2037/hghub-plugin@main/manifest.json
```

两个地址指向同一个插件清单，任选一个能成功导入的即可，不要重复导入两个版本。

### 导入后主页没有黄果短剧

先确认插件中心里黄果短剧处于已启用或已就绪状态，再完全退出 HGhub 后重新打开。若仍不显示，检查 **我的 → 设置 → 显示成人内容** 是否被关掉；打开后再重新导入一次。

### 本地导入时应该选哪个文件

如果你不用订阅地址，而是下载文件后本地导入，Android 端请直接选择：

```text
huanguo-source.js
```

不要在 Android 本地导入时选择本地 `manifest.json`。当前 Android 文件选择方式不能读取清单同目录下的相对路径插件文件；上面的订阅地址方式不受这个问题影响。

### APK 安装失败或提示解析包错误

这个安装包只包含 `arm64-v8a` 原生库，需要 Android 7.0 或更高版本。老旧的 32 位设备、部分模拟器或系统版本过低的手机可能装不上。

如果你的手机符合要求，删除损坏的下载文件后重新从 Releases 下载，并核对 SHA-256 是否与本文一致。

### 能打开详情，但视频播放不了

先换一集或重新进入详情页再试。不同设备对 H.264、HEVC 等编码的解码支持不一样，插件能解析出播放地址，也不代表所有手机都能解码每一条线路。

## 安全提醒

- 只从本仓库 Releases 下载本文对应的 APK，不要下载群聊或网盘里被改过文件名的同名包。
- 安装前核对版本号、文件大小和 SHA-256；对不上就不要安装。
- 插件订阅地址只填本文给出的 GitHub Raw 或 jsDelivr 地址，不要把来历不明的清单地址导入 HGhub。
- 任何页面如果要求你输入支付密码、银行卡信息或短信验证码，先停下来核实，不要直接填写。

## 来源与说明

- 本仓库是 HGhub Android 安装与黄果短剧插件导入教程，不是 HGhub 或黄果短剧的官方仓库。
- 插件由 [brady2037/hghub-plugin](https://github.com/brady2037/hghub-plugin) 提供，插件功能、更新和可用线路以该上游仓库为准。
- 应用、插件、封面及相关内容的权利归各自权利人所有。如权利人认为本仓库的整理或分发方式不合适，请通过 Issues 联系维护者处理。

## 一句话版

```text
下载 APK → 安装 HGhub → 我的 → 设置 → 打开显示成人内容
→ 插件中心 → 导入与订阅 → 粘贴 manifest.json 地址
→ 导入所选插件 → 返回主页观看
```
