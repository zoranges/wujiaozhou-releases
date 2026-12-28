# 五角州 · 自由联机版

在常州大学西太湖校区的虚拟校园里，和朋友一起散步、看雨、合影。自由房间没有敌人、计分或时间限制，玩家之间不会造成伤害。

**[下载 Windows x64 完整客户端 · v0.6.2 · 1.30 GB](https://github.com/zoranges/wujiaozhou-releases/releases/download/v0.6.2/Wujiaozhou-0.6.2-FreeRoam-Windows-x64.zip)**

[版本说明](https://github.com/zoranges/wujiaozhou-releases/releases/tag/v0.6.2) · [SHA-256 校验文件](https://github.com/zoranges/wujiaozhou-releases/releases/download/v0.6.2/SHA256SUMS.txt)

## 和朋友一起玩

1. 每位玩家下载上方完整客户端并解压到独立文件夹。解压后约 1.59 GB，请保留所有子目录。
2. 打开 **自由联机.cmd** 或 **WujiaozhouOnline.exe**。公网开房需要房主权限。房主点击「创建房间」和「生成房间码」，把邀请码私发给好友，再点击「进入校园并开放房间」。
3. 等房主的大厅显示「房间已开放」，好友点击「加入房间」，粘贴邀请码，选择「加入并启动游戏」。游戏期间请保持大厅运行。房主离开后房间会关闭。

同一局域网内，房主运行 **自由开房.cmd**，好友运行 **加入自由房间.cmd** 并输入房主的局域网 IPv4 地址。局域网使用 UDP 7777。

独自探索时，双击 **自由模式.cmd**。

## 常用操作

| 按键 | 功能 |
| --- | --- |
| W A S D / Shift | 行走 / 奔跑 |
| F5 | 切换第一、第三人称 |
| F6 | 房主切换天气 |
| F7 | 访客回到房主身边 |
| Tab | 选择校园地标 |
| F8 / F10 | 隐藏界面 / 截图 |

房间最多容纳 35 人，含房主。开发测试版已通过同一台电脑上的公网中继双客户端、三客户端本地同场及访客重连测试，尚未完成 35 人并发测试。

如系统提示缺少 Visual C++ 运行库，请运行包内 Engine\Extras\Redist\en-us\vc_redist.x64.exe。更多按键和素材来源见包内《操作说明》《场景与声音》和《材质来源》。

本仓库用于发布 Windows 客户端。请从 [Releases](https://github.com/zoranges/wujiaozhou-releases/releases/latest) 下载完整游戏包。GitHub 自动生成的 Source code 压缩包仅包含本仓库的说明文件。
