# Fanta echo

白噪音 / 冥想声景播放器，内置「繁星」（115 条短环境音多轨混音）与「银河」（5 条长曲 + 38 张 O Relax 专辑）两页。Android，arm64。

**当前版本：2.2.1（build 23）** ・ [下载 APK](https://github.com/achikko111/Fanta-echo/releases/download/v2.2.1-23/fanta_echo-2.2.1%2B23-arm64.apk)

## 安装说明

- 全部为 arm64 单架构 Android 安装包，下载后用文件管理器打开安装。
- 若提示「禁止安装未知来源应用」，请在系统设置中允许文件管理器安装权限。
- 全部版本签名一致（SHA-1 `cc536f3e22f2ae1baea1d605b3b30d45a58ed80f`），可直接覆盖安装，不必先卸载。
- 每个 Release 内附 `SHA256SUMS.txt`，可 `sha256sum -c` 校验完整性。

## 全部版本（19 个）

按构建号升序排列，旧版本永久保留，不覆盖、不删除。

| 版本 | 构建 | 大小 | 下载 | 说明 |
|---|---|---|---|---|
| 2.2.1 **当前** | 23 | 293.3 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v2.2.1-23/fanta_echo-2.2.1%2B23-arm64.apk) | 应用图标再次更换为新的定制插画（2048×2048 方图居中）；旧式方图、圆形图标与自适应前景五档共 15 个资源同步更新；其余界面、动效与播放逻辑与 2.2.0 一致 |
| 2.2.0 | 22 | 293.3 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v2.2.0-22/fanta_echo-2.2.0%2B22-arm64.apk) | 应用图标换成耳机云朵插画（底色 #6170E6，主体居中）；其余界面、动效与播放逻辑与 2.1.0 一致 |
| 0.1.1 | 2 | 207.5 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v0.1.1-2/fanta_echo-0.1.1%2B2-universal.apk) | 新增整夜长音（26:12 无缝循环）与双实例交叉淡化引擎；修复 play() 挂死与主备交换残包 |
| 0.1.2 | 3 | 269.7 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v0.1.2-3/fanta_echo-0.1.2%2B3-universal.apk) | 银河页接入 O Relax 全量目录：38 张专辑 + 59 条音层，真实封面与官方配色 |
| 0.1.3 | 4 | 249.4 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v0.1.3-4/fanta_echo-0.1.3%2B4-universal.apk) | 繁星页雨声 21 条下线，改为 mi relax 四场景（夏雨/森林/海洋/炉火）25 条无缝循环 |
| 0.1.4 | 5 | 199.6 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v0.1.4-5/fanta_echo-0.1.4%2B5-arm64.apk) | O Relax 35 条视频壁纸补抓压至 8.3 MB，冷启动随机；独立音层下线 |
| 0.1.4 | 6 | 199.6 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v0.1.4-6/fanta_echo-0.1.4%2B6-arm64.apk) | 银河单曲独占、繁星与银河互不干扰；云朵图标与自适应图标；改纯 arm64 单包 |
| 0.1.5 | 7 | 199.6 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v0.1.5-7/fanta_echo-0.1.5%2B7-arm64.apk) | 浅色主页元素统一改深蓝 #0E2340；银河封面按 O Relax 1:1 复刻竖版卡 |
| 0.1.6 | 8 | 199.6 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v0.1.6-8/fanta_echo-0.1.6%2B8-arm64.apk) | 银河封面动效仅限被点卡；视频壁纸套高斯模糊；浅色导航栏改浅蓝 |
| 1.1.6 | 12 | 199.6 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v1.1.6-12/fanta_echo-1.1.6%2B12-arm64.apk) | 云朵耳机新图标（自适应，背景 #FEF5EC）；繁星分区卡底色 #55463D；导航栏浅蓝描边 |
| 1.2.0 | 13 | 301.4 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v1.2.0-13/fanta_echo-1.2.0%2B13-arm64.apk) | 38 张 O Relax 专辑原样替换官方原始文件；定时关闭上限 3h；修复数分钟静默停止 |
| 1.3.0 | 14 | 301.4 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v1.3.0-14/fanta_echo-1.3.0%2B14-arm64.apk) | 取消交叉淡化，改单播放器 LoopMode.one gapless 循环，连续不重叠无间隙 |
| 1.4.0 | 15 | 301.7 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v1.4.0-15/fanta_echo-1.4.0%2B15-arm64.apk) | 底栏可伸展并显示正在播放；后台播放与系统媒体通知；预设支持银河曲目；图标 Q 弹收窄 |
| 2.1.0 | 21 | 293.4 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v2.1.0-21/fanta_echo-2.1.0%2B21-arm64.apk) | 清理无引用的 35 条 O Relax MP4 视频壁纸（assets/videos 与 pubspec 声明、Wallpaper.assets 清单同步移除），包体积减少约 8.15 MiB；背景、动效、播放与音频互斥规则与 2.0.1 完全一致 |
| 2.0.1 | 20 | 301.6 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v2.0.1-20/fanta_echo-2.0.1%2B20-arm64.apk) | 音频互斥与蓝牙断开自动停止：识别蓝牙/外放输出，蓝牙断开时硬停并释放焦点；其他视频/音频应用抢占焦点一律停止共播（含 MAY_DUCK 升级为 pause），不自动恢复；无需新权限与依赖 |
| 2.0.0 | 19 | 301.6 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v2.0.0-19/fanta_echo-2.0.0%2B19-arm64.apk) | 低饱和马卡龙改版：奶油米白+粉彩配色、圆润浮窗；底栏保持同心圆双图标但重点色改用内圈（外圈描边恒在、两框同心）；主页不再显示正在播放条，长按底栏呼出混音台，新增一键「全部关闭」；再次点击预设只关闭该组合内音轨；繁星/银河删除两侧汉字索引列并居中 |
| 1.6.1 | 18 | 301.8 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v1.6.1-18/fanta_echo-1.6.1%2B18-arm64.apk) | 修复导航栏滑块溢出胶囊：描边从 Container 的 decoration 剥离为独立层，内容区恢复完整 62dp；滑块与两端圆弧严格同径同心，短条与长条、左端与右端四种形态实测间距 0 |
| 1.6.0 | 17 | 301.8 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v1.6.0-17/fanta_echo-1.6.0%2B17-arm64.apk) | 系统媒体控制修复：通知通道改为 DEFAULT 重要性（旧通道 LOW 不显示状态栏图标）、补回被资源压缩删除的 7 个通知按钮图标、主动申请通知权限；导航栏图标圆与胶囊端头改为同心同径 |
| 1.5.0 | 16 | 301.7 MB | [APK](https://github.com/achikko111/Fanta-echo/releases/download/v1.5.0-16/fanta_echo-1.5.0%2B16-arm64.apk) | 修复三项后台播放问题：通知栏/锁屏媒体控制正常出现；壁纸不再抢音频焦点，播放不再中途停止；退出与重进应用不中断播放 |

## 校验值

完整 SHA-256 见各 Release 内的 `SHA256SUMS.txt`。当前版本：

```
5b656839fc82fcdfefce2b0241ee73186c0cb2e3e6b01b0aa5aa736bbff73a47  fanta_echo-2.2.1+23-arm64.apk
88f504346dd90360520844d1fd2191eb54a551f8d8d2d87bf2086c1e1c8a9a55  fanta_echo-2.2.0+22-arm64.apk
be04728230f516243df0c91e886cea2eacc705b48969d0eb733e0a54c7281d23  fanta_echo-2.1.0+21-arm64.apk
d18818849056ecc6ee36f79e197b2585640b52b3d3bb0ce7127d9b297e50efeb  fanta_echo-2.0.1+20-arm64.apk
7c57456b8c603171c64828b606ef7403c9487c13644c7ef6463e9223f9d2bec5  fanta_echo-2.0.0+19-arm64.apk
5ab9b45f4a859f9dd8da055b33df66b4eaa48349e7266d320de60c72d7651534  fanta_echo-1.6.1+18-arm64.apk
7d3805105b032e256e7c9dd1a65f752fe0087530d255c78de1ebdc2eb2a09adc  fanta_echo-1.6.0+17-arm64.apk
9587c58bcc14618fce1b0da5de3757f8e85305404a77be6b38b04fa763f95065  fanta_echo-1.5.0+16-arm64.apk
```
