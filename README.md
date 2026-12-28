# 五角州 · 自由联机版

在常州大学西太湖校区的虚拟校园里，和朋友一起散步、看雨、合影。自由房间没有敌人、计分或时间限制，玩家之间不会造成伤害。

**[下载 Windows x64 完整客户端 · 开镜优化版 · 1.30 GB](https://github.com/zoranges/wujiaozhou-releases/releases/download/v0.6.2-aim/Wujiaozhou-0.6.2-Aim-FreeRoam-Windows-x64.zip)**

[开镜更新说明](https://github.com/zoranges/wujiaozhou-releases/releases/tag/v0.6.2-aim) · [SHA-256 校验文件](https://github.com/zoranges/wujiaozhou-releases/releases/download/v0.6.2-aim/SHA256SUMS.txt) · [下载原版 v0.6.2](https://github.com/zoranges/wujiaozhou-releases/releases/tag/v0.6.2)

**开镜灵敏度更新**　按 **F2** 分别设置常规视角、普通开镜和 M24。按住右键瞄准时，用 **− / =** 微调当前瞄具，松开后设置仍会保留。

<p align="center">
  <img src="media/v0.6.2/south-plaza.jpg" alt="五角州宣传概念图，三名队员集结在夕阳下的弧形主楼前" width="100%"><br>
  <sub>《南广场集结》 · AI 生成的宣传概念图</sub>
</p>

## 0.6.2 实机画面

<table>
  <tr>
    <td width="50%" align="center"><img src="media/v0.6.2/meet-up.jpg" alt="双人联机实机截图，小雨中两名玩家在南广场见面，左上角显示 2 人在线" width="100%"><br><strong>南广场初见</strong></td>
    <td width="50%" align="center"><img src="media/v0.6.2/rain-reunion.jpg" alt="双人联机实机截图，访客回到房主身边，两人在学生公寓外会合" width="100%"><br><strong>大雨中按 F7 集合</strong></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="media/v0.6.2/first-person.jpg" alt="单人自由模式实机截图，在常州大学主楼前查看 AK-47 的木质护手和机匣" width="100%"><br><strong>第一人称 · 检视 AK-47</strong></td>
    <td width="50%" align="center"><img src="media/v0.6.2/third-person.jpg" alt="单人自由模式实机截图，玩家手持 M24 站在湖边道路上" width="100%"><br><strong>第三人称 · M24</strong></td>
  </tr>
</table>

上排来自双人联机，下排来自单人自由模式。按 **F5** 切换视角，按 **F8** 隐藏界面，再按 **F10** 拍一张自己的校园合影。

## 调整开镜灵敏度

在大厅或游戏中按 **F2**，拖动滑块即可调节。也可以按 **4 / 5 / 6** 选中一行，再按 **← / →** 微调。按住 **Shift** 一次调整 10 格，按 **Home** 恢复三项默认值。

| 设置项 | 默认值 | 调节范围 | 每格变化 |
| --- | ---: | ---: | ---: |
| 常规视角 | 0.158 | 0.055–0.420 | 0.001 |
| 普通开镜 | 58% | 10%–120% | 1 个百分点 |
| M24 狙击镜 | 10.0% | 2.0%–50.0% | 0.1 个百分点 |

百分比以常规视角为基准。鼠标移动相同距离时，普通开镜设为 58%，完全开镜后的转角就是常规视角的 58%。设置自动保存在本机。

**实机调节示例**　先在设置页调整三项数值，再按住鼠标右键，用主键盘的减号键和等号键，或小键盘的减号键和加号键，直接调整当前瞄具。

<img src="media/v0.6.2-aim/sensitivity.jpg" width="100%" alt="F2 游戏设置中的常规视角、普通开镜和 M24 三个灵敏度滑块">

<table>
  <tr>
    <td width="50%" align="center"><img src="media/v0.6.2-aim/rifle-ads.jpg" alt="普通开镜时微调到 56%，主楼前的红点瞄具" width="100%"><br><strong>普通开镜 · 56%</strong></td>
    <td width="50%" align="center"><img src="media/v0.6.2-aim/m24-scope.jpg" alt="M24 瞄准镜十字线下方显示微调后的 10.2%" width="100%"><br><strong>M24 狙击镜 · 10.2%</strong></td>
  </tr>
</table>

## 和朋友一起玩

1. 下载上方完整客户端，解压到新文件夹，保留全部子目录。解压后约 1.59 GB。升级时请使用新文件夹里的联机启动器和游戏程序。
2. 打开 **自由联机.cmd** 或 **WujiaozhouOnline.exe**。公网开房需要房主权限。房主点击「创建房间」和「生成房间码」，把邀请码私发给好友，再点击「进入校园并开放房间」。
3. 等房主的大厅显示「房间已开放」，好友点击「加入房间」，粘贴邀请码，选择「加入并启动游戏」。游戏期间请保持大厅运行。房主离开后房间会关闭。

同一局域网内，房主运行 **自由开房.cmd**，好友运行 **加入自由房间.cmd** 并输入房主的局域网 IPv4 地址。局域网使用 UDP 7777。

独自探索时，双击 **自由模式.cmd**。

## 常用操作

| 按键 | 功能 |
| --- | --- |
| W A S D / Shift | 行走 / 奔跑 |
| F2 | 设置画质和灵敏度 |
| 右键瞄准时按 − / = | 调整当前瞄具的灵敏度 |
| F5 | 切换第一、第三人称 |
| F6 | 房主切换天气 |
| F7 | 访客回到房主身边 |
| Tab | 选择校园地标 |
| F8 / F10 | 隐藏界面 / 截图 |

本次更新保留 0.6.2 联机协议，已在同一台电脑上验证更新版能加入原版的自由房。原版通过了公网中继双客户端、本地三客户端同场及访客重连测试。房间上限 35 人，含房主，尚未完成 35 人并发测试。

如系统提示缺少 Visual C++ 运行库，请运行包内 Engine\Extras\Redist\en-us\vc_redist.x64.exe。更多按键和素材来源见包内《操作说明》《场景与声音》和《材质来源》。

本仓库用于发布 Windows 客户端。请从 [Releases](https://github.com/zoranges/wujiaozhou-releases/releases/latest) 下载完整游戏包。GitHub 自动生成的 Source code 压缩包包含本仓库的说明和图片，不含游戏客户端。

## 宣传概念图

<table>
  <tr>
    <td width="50%" align="center"><img src="media/v0.6.2/storm-bridge.jpg" alt="五角州宣传概念图，雨夜的桥灯在路面上倒映，闪电划过主楼" width="100%"><br><strong>雨夜过桥</strong></td>
    <td width="50%" align="center"><img src="media/v0.6.2/tree-lined-road.jpg" alt="五角州宣传概念图，阳光穿过树冠，队员沿林荫道奔跑" width="100%"><br><strong>林荫突进</strong></td>
  </tr>
</table>

以上两幅海报由 AI 生成。游戏中的场景、天气和角色外观请参考上方的实机画面。
