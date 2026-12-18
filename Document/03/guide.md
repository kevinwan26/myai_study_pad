# 从会议指示灯到客厅灯环

本集用 Lenovo ThinkSmart Hub 11H0。这里说的「驱动」是调用现有 HID 和 USB 接口的用户态程序。全过程保留原驱动和固件。其他型号先核对 USB 标识。

[系列下载](https://github.com/kevinwan26/myai_study_pad/releases/tag/v1.0.0) · [灯控源码](https://github.com/kevinwan26/thinksmart-light-manager) · [联想规格](https://psref.lenovo.com/syspool/Sys/PDF/ThinkSmart/ThinkSmart_Hub/ThinkSmart_Hub_Spec.html) · [联想拆装资料](https://smartsupport.lenovo.com/us/en/products/smart/smart-collaboration/thinksmart-hub-teams/solutions/ht511061-removal-and-replacement-videos-thinksmart-hub-11h0-11h1-11h2-11h3-11hg-11hh)

## 01　先看清两盏灯

把机器放在光线稳定的地方，固定相机，让屏幕顶部和底座前沿同时入镜。先录几秒空闲灯态。每次只改一个条件，记录动作时刻，最后恢复空闲再比对。跑马灯经过背面也会看起来像熄灭，要看连续画面。

## 02　核对型号和接口

在 Ubuntu 终端分别执行以下两行。找不到设备时先检查型号、连接和系统枚举，暂停写入。

```sh
lsusb -d 17ef:60de
lsusb -d 17ef:a025
```

| USB ID | 这台 11H0 的观察 |
| --- | --- |
| 17ef:60de | 独立 LED 板，原装 Windows 绑定 Hub60LedDrv |
| 17ef:a025 | 音频设备，固定预设走 HID，Ubuntu 灯环格数走直接 USB |

## 03　把失败也记进测试表

早期照搬 Hub 500 的方案，在 0x1E 处遇到控制传输超时，状态字段为 0x00。脚本中间项目跳过，所以原定 50 秒的测试提前结束。另一轮 46 秒的来电测试让灯变色，但第 2、4 项末尾仍有闪动。两轮都不能算关灯成功。

## 04　用 Windows 做对照

完整解压 Windows x86_64 ZIP，核对 SHA-256 后打开「ThinkSmart 灯带管理.exe」。启动器未签名。先在 PowerShell 用演示模式看界面。

```powershell
& '.\ThinkSmart 灯带管理.exe' --demo ready
```

原机诊断记录中，10.7 秒发空闲 `02 00 00`，18.2 秒发来电 `02 02 00`，29.9 秒恢复空闲。视频能看到对应变化，也观察到测试期间的常亮。这里只列对照数据，其他型号勿直接套用。Windows 新窗口仍待真机复核，独立关灯、双关、律动待适配。

## 05　在 Ubuntu 分开验收

下载 0.2.0 Ubuntu x86_64 包，在下载目录用校验清单里对应的一行比对，再解压。下面的命令从解压后的程序目录执行。先关掉演示窗口，再打开真实模式。

```sh
sudo apt install python3-tk pulseaudio-utils
./thinksmart-light-manager --demo ready
./thinksmart-light-manager
```

刷新检查设备和当前账户的 HID、USB 访问权限。若提示无权限，请管理员按设备 ID 检查当前桌面用户的授权，勿全局放开 USB 权限。演示模式使用模拟设备，不会点亮实物。

关闭窗口后也可逐行运行。每行完成后先观察，再执行下一行。

```sh
python3 app/thinksmart-led.py state idle
python3 app/thinksmart-led.py ring-level 0
python3 app/thinksmart-led.py off --target both --wait
python3 app/thinksmart-led.py ring-level 12
python3 app/thinksmart-led.py state idle
```

1. 先记录空闲时两灯的样子。
2. 底部归零后，看顶灯是否保留。
3. 双关期间可能闪红约 40 秒。等待结束后多观察几秒。
4. 只恢复底部 12 格，看顶部是否保持熄灭。
5. 最后复位，回到原来的空闲预设。

## 06　小窗里哪些信息可信

刷新查连接与权限。界面显示操作目标和指令回执，目前无法回读实际灯态。顶灯关闭过渡时仍可点底部开关，过渡结束按最后一次选择执行。开启顶部会先恢复空闲，再恢复底部目标，底部可能短暂变化。1 到 20 格控制亮起的范围，独立调光和自定义颜色待验证。

排查问题时点「复制状态」。Ubuntu 日志默认在 `~/.local/state/thinksmart-light-manager/manager.log`，Windows 在 `%LOCALAPPDATA%\thinksmart-light-manager\manager.log`。分享前删去账户和本地路径。

## 07　音乐联动怎么验

选择「系统播放」和电平模式，启动联动，保持系统音量滑块不动，依次播放静音、轻声和强节拍片段。再暂停播放，改选麦克风并主动启动，在旁边拍手。最后停止联动或退出，释放音源。工具只分析电平，不保存录音。

这次四档测试中，系统播放的格数中位数为 0、10、16、19，麦克风为 4、8、11、12。这些来自日志，摄像头只能看到前方一段弧。数值会随输入增益和环境声变化。

## 08　每次启动只关一次

家中另配了 GNOME 用户服务。手动关灯通过后，再考虑以下顺序。安装包默认不添加开机任务。

1. 等待图形会话、设备及访问权限，最多等 60 秒。超时记录原因并退出。
2. 读取 `/proc/sys/kernel/random/boot_id`。用用户级锁防止并发，同一启动编号已执行就跳过。
3. 运行上面的双关命令并等待结束，记录本次编号与返回结果。退出服务，保留手动开灯和音乐联动。
4. 真实重启日志中，23:38:29 就绪，23:38:31 发出双关，23:39:11 返回 0。该次重启仅有日志，双灯熄灭的画面来自单独录像。

## 09　安装到菜单或移除

Ubuntu 在解压目录执行以下命令。安装到菜单和开机任务互相独立。

```sh
./install-user
gtk-launch thinksmart-light-manager.desktop
```

移除用户菜单入口用 `./install-user --remove`。只用便携版时，先停止联动、复位并退出，再移除解压目录。Windows 便携版同样完整退出后再移除。
