<div align="center">
  <img src="images/egg.png" height="78" alt="奶蛋">
  &nbsp;&nbsp;<img src="images/little-frog.png" height="105" alt="小奶蛙">
  &nbsp;&nbsp;<img src="images/standing-belly.png" height="155" alt="抱着肚子的奶蛙">
  &nbsp;&nbsp;<img src="images/rabbit.png" height="112" alt="奶兔">
  &nbsp;&nbsp;<img src="images/cat.png" height="83" alt="奶猫">
  <h1>奶娃 · Naiwa 2.0</h1>
  <p>一只会盯着鼠标、吃完饼干捧腹大笑的桌宠。</p>
  <p><a href="https://github.com/bzjg6swm5t-byte/Naiwa/releases/download/v2.0.0/Naiwa-2.0.0-macOS.pkg"><strong>下载 macOS 版</strong></a>　·　<a href="https://github.com/bzjg6swm5t-byte/Naiwa/releases/download/v2.0.0/Naiwa-2.0.0-Windows-Setup.exe"><strong>下载 Windows 版</strong></a>　·　<a href="https://github.com/bzjg6swm5t-byte/Naiwa/releases/download/v2.0.0/SHA256SUMS.txt">SHA-256 校验值</a></p>
</div>

## 第一次见面

把奶娃拖到桌角，移动鼠标试试它的眼神。点头顶可以摸摸它，点肚皮看它的反应。右键点奶娃，可以喂奶、喂饼干、换造型，也可以让它在全屏时自动躲起来。

想看它怎么吃文件？先点 **试玩一下**。奶娃会跑过来，指着演示文件等你回答。整个过程使用模拟文件。

## 下载与安装

| 系统 | 安装包 | 安装后从哪里打开 |
| --- | --- | --- |
| macOS 14 及以上，Apple 芯片或 Intel | [Mac 安装器 · 52.4 MiB](https://github.com/bzjg6swm5t-byte/Naiwa/releases/download/v2.0.0/Naiwa-2.0.0-macOS.pkg) | 当前用户的「应用程序」文件夹 |
| Windows 10 / 11，.NET Framework 4.8 | [Windows 安装器 · 40.4 MiB](https://github.com/bzjg6swm5t-byte/Naiwa/releases/download/v2.0.0/Naiwa-2.0.0-Windows-Setup.exe) | 桌面快捷方式或开始菜单 |

升级前先从菜单栏或系统托盘退出旧版。两个安装器均未使用开发者证书签名，macOS 版未公证。可在[发布页](https://github.com/bzjg6swm5t-byte/Naiwa/releases/tag/v2.0.0)下载对应平台的安装器和校验文件。

## 养成与变身

摸头、喂食、打招呼和试玩都能积累好感。同一天重复互动有计分上限。右键打开 **形态切换**，可以查看下一只还差多少好感。

| 好感度 | 关系 | 累计解锁 |
| --- | --- | --- |
| 0 | 刚认识 | 奶蛙 |
| 12 | 熟面孔 | 5 种，新增奶蛋、小奶蛙、奶鼠和奶豆 |
| 28 | 好朋友 | 10 种，新增奶狗、奶粉、奶鸡、奶猫和奶屎 |
| 50 | 老搭档 | 全部 16 种，新增豆奶、奶兔、奶鱼、奶茶、奶瓶和西格玛奶蛙 |

奶蛙和粉色的奶粉可以切换「站立抱肚」和「抱肚半蹲」。使用 **键盘输入显示** 时，在弹出的输入框中填入想让它说的话。

## 让奶娃吃一个文件

打开 **选择文件…**，选一个普通文件，等奶娃提问后再决定。也可以通过文件右键菜单召唤它。Mac 在 Finder 的「服务」中选择，Windows 先在奶娃窗口点「启用右键菜单」，Windows 11 可在「显示更多选项」中找到入口。

**确认后，原文件会移到系统废纸篓或回收站。** 原位置的「奶屎」图标是还原入口。Mac 可以右键选择「还原奶娃吃掉的文件」。Windows 双击图标打开回收站，再选择「还原」。清空废纸篓或回收站后，图标无法恢复原文件。

## 两个可选功能

### WattScope 监控

默认关闭。右键点奶娃，勾选 WattScope 即可打开。关闭面板后，监控仍在后台运行。取消勾选即可停止采样，奶娃会记住开关状态。

- **macOS** 在菜单栏查看实时指标。面板提供功率流向、CPU、GPU、内存、温度、风扇转速和历史趋势。详细芯片功耗与增强散热可单独启用，首次安装辅助服务需要管理员授权。可用指标取决于机型。
- **Windows** 在系统托盘悬停查看 CPU、内存和供电状态。面板支持 1、2、5 秒刷新间隔，并在设备提供读数时显示电池充放电功率。

### Codex 桌宠

在奶娃中点 **接入 Codex 桌宠…**，再到支持本地桌宠的 Codex 设置中刷新并选择「奶娃」。导入的是桌宠动画，喂食、好感度和功耗面板仍在奶娃中使用。

## 关于项目

这里提供奶娃桌宠的安装包、使用说明和版本记录。形象参考奶蛙及奶家族角色，包含重新绘制的素材。Mac 版集成 WattScope，许可见 [WattScope MIT License](WattScope-LICENSE.txt)。

遇到问题时，欢迎在 [Issues](https://github.com/bzjg6swm5t-byte/Naiwa/issues) 留下系统版本、奶娃版本、操作步骤和实际表现。
