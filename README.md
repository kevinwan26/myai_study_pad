# AI 手搓学习机 · myai_study_pad

[English](README.en.md) · [下载安装包](https://github.com/kevinwan26/myai_study_pad/releases/tag/v1.0.0) · [灯控源码](https://github.com/kevinwan26/thinksmart-light-manager)

一台退役的 ThinkSmart Hub 11H0 能在客厅做什么？孩子点头像，复习错题、背唐诗、玩一局 24 点。学习结束，家人可以翻相册、看天气。屏幕闲下来，就留一块从沙发上也看得清的钟。

| 学习模式 | 家庭模式 |
| --- | --- |
| ![学习机桌面](Document/01/study.jpg) | ![家庭智能中心](Document/01/home.jpg) |

## 从哪一集开始

| 集数 | 跟着做 | 资料 |
| --- | --- | --- |
| [01 · 整机演示](Document/01/) | 先看家人怎么切换桌面，决定自己需要哪些应用 | [解说词](Document/01/script.md) |
| [02 · 128 GB 装双系统](Document/02/) | 验机、压缩卷、制作 U 盘，保留原装 Windows | [安装手册](Document/02/guide.md) |
| [03 · 关掉两盏灯](Document/03/) | 对照录像和日志，做出独立开关、音乐联动和开机关灯 | [命令与验收](Document/03/guide.md) |
| 04 · 学习机首页（筹备中） | 头像、学习入口、家庭模式、应用返回与设置 | 待发布 |

这台机器有 4 核 8 线程、8 GB 内存和 128 GB 固态盘。日常启动 Ubuntu 24.04 LTS，保留 Windows 作为对照环境。Ubuntu 负责桌面、触控、音频和 USB。Waydroid 在容器里运行兼容的 Android 应用。桌面入口、儿童账户权限和空闲回钟需要分别配置。

## 先试哪个程序

| 程序 | 设备 | 下载 |
| --- | --- | --- |
| 灯带管理 0.2.0 | Ubuntu 24.04 x86_64 | [tar.gz](https://github.com/kevinwan26/myai_study_pad/releases/download/v1.0.0/thinksmart-light-manager-0.2.0-ubuntu-x86_64.tar.gz) |
| 灯带管理 0.2.0 | Windows 10 / 11 x64 | [ZIP](https://github.com/kevinwan26/myai_study_pad/releases/download/v1.0.0/thinksmart-light-manager-0.2.0-windows-x86_64.zip) |
| 大头时钟 2.0.2 | ARM64 安卓手机或平板 | [APK · build 52](https://github.com/kevinwan26/myai_study_pad/releases/download/v1.0.0/BigFaceClock-2.0.2-build52-arm64-v8a.apk) |
| 大头时钟 2.0.2 | x86_64 安卓环境，如本机 Waydroid | [APK · build 53](https://github.com/kevinwan26/myai_study_pad/releases/download/v1.0.0/BigFaceClock-2.0.2-build53-x86_64.apk) |

[SHA-256 校验清单](https://github.com/kevinwan26/myai_study_pad/releases/download/v1.0.0/SHA256SUMS.txt) 中的文件名与下载链接一一对应。v1.0.0 是系列资料包版本。GitHub 自动生成的 Source code 压缩包只含本仓库资料。

### 大头时钟 · Big Face Clock

放在客厅横屏上，用大号数字或翻页钟，站远一点也能看清。放在书桌上竖着用，可以换成指针样式或带日历的布局。字体、字号和主题都可以按屏幕尺寸调整。

两个 APK 都要求 Android 7.0 或更高版本，包名均为 `com.kk.bigfaceclock`。按安卓系统架构任选一个。首次安装后先手动打开并调整方向、字号和日历。已有运行中的 x86_64 Waydroid 会话时，可在下载目录执行下列命令。

```sh
waydroid app install ./BigFaceClock-2.0.2-build53-x86_64.apk
waydroid app launch com.kk.bigfaceclock
```

### ThinkSmart 灯带管理

![同机位分时拍摄的四种灯态](Document/03/lights.jpg)

在 Ubuntu 上可以分别控制顶部小灯和底座灯环。顶灯关掉前可能闪约 40 秒。灯环可以跟着播放电平变化，麦克风需主动开启。家里的开机一次关灯另行配置。Windows 实机诊断观察到空闲、来电和常亮，独立开关与律动仍待适配。Windows 启动器未签名，新版小窗待真机复核。两端都需目视确认灯态。

## 后续开源计划

计划逐步开放整套自研软件。接下来先整理学习机首页与大头时钟源码，再拆解电子相册、动脑时光、错题本、诗词、学科学习、对话助手和家庭设备看板。每个应用会分别说明安装方式、权限和测试范围。目前可读灯控源码，时钟提供 APK，学习机桌面尚未发布。

欢迎在 [Issues](https://github.com/kevinwan26/myai_study_pad/issues) 留下型号、系统、版本和复现步骤。截图请先去掉序列号、账户和家庭数据。
