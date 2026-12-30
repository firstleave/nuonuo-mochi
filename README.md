<p align="center">
  <img src="images/hero.webp" width="560" alt="宠物站在彩虹频谱和环形灯光构成的桌面舞台上打鼓">
</p>

<h1 align="center">糯糯团子 · 桌面有只小宠物</h1>
<p align="center"><strong>Nuonuo Mochi · A little pet on your desktop</strong></p>

<p align="center"><a href="README.en.md">English</a> · <strong>中文</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4" alt="Windows">
  <img src="https://img.shields.io/badge/version-0.4.49-blue" alt="version">
  <img src="https://img.shields.io/badge/free%20trial-yes-brightgreen" alt="free trial">
</p>

<p align="center">
  <a href="https://github.com/firstleave/nuonuo-mochi/releases/latest"><strong>⬇ 下载最新版本（Windows x64）</strong></a>
  &nbsp;·&nbsp;
  <a href="https://pet.stormyz.cn">官网</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/firstleave/nuonuo-mochi/releases">全部版本</a>
</p>

---

它住在你的 Windows 桌面上：扒着窗口边缘偷看鼠标，跟着你敲键盘，闲下来就趴着睡。
播放音乐的时候，它会站上桌面舞台打架子鼓，灯光和频谱跟着节奏走。

<p align="center">
  <img src="images/pet-nuonuo.png" width="200" alt="糯糯团子">
</p>

## 下载与安装

1. 打开 [Releases](https://github.com/firstleave/nuonuo-mochi/releases/latest)，下载 `Nuonuo-Mochi-0.4.49-windows-x64.zip`（约 57.5 MB）
2. 解压到任意目录（建议不要放在系统目录里）
3. 双击 `Nuonuo Mochi.exe` 运行，不需要安装

## 首次运行：Windows 会弹「已保护你的电脑」

这个安装包**没有购买代码签名证书**，所以 Windows 第一次运行时会拦一下：弹窗标题是「Windows 已保护你的电脑」，发布者显示「未知发布者」。它说的是「这个程序没有经过可信发布者签名」，不是查到了病毒。

三步放行：

1. 点弹窗里的「更多信息」
2. 点「仍要运行」
3. 之后每次打开都不会再提示（Windows 会记住这台机器上的选择）

**怎么确认文件没被改过**

用 Release 页面给出的 SHA-256 对一下下载到的 ZIP：

```powershell
Get-FileHash .\Nuonuo-Mochi-0.4.49-windows-x64.zip -Algorithm SHA256
```

哈希完全一致就说明是你下载到的原包。同样的哈希也写在官网下载页（https://pet.stormyz.cn/downloads）。

**包里面到底是什么**

只有 `Nuonuo Mochi.exe` 和 `nuonuo-mochi-release.json` 两个文件：没有安装器、不写注册表、不装服务，解压即用，删目录即卸载。

**一直提示 / 直接被拦下来**

- 右键 ZIP → 属性 → 勾「解除锁定」后再解压，可以去掉「从网络下载」的标记。
- 公司电脑如果启用了组策略（“只允许运行签名的程序”），需要 IT 放行；这一点客户端本身绕不过去。
- 想要彻底没有提示，只能给 Windows 代码签名证书付费签名，后续版本会考虑。
后续版本直接解压覆盖旧目录，设置会保留。

## 它会做什么

| | |
|---|---|
| <img src="images/feature-edge.webp" width="380"> | **桌面陪伴**<br>窗口边露头、拖动与睡觉。它会在桌面游走，眼睛跟随鼠标，闲置时休息。拖动换个位置，或者从右键菜单选「钉住」，把它留在工作区旁。 |
| <img src="images/feature-typing.webp" width="380"> | **跟打与乐器**<br>你敲键盘，它也动手。宠物跟随键鼠操作做动作，键盘声音可以调整或关闭；想弹曲子时可以用星键钢琴，载入曲谱或导入自己的 MIDI。 |
| <img src="images/feature-concert.webp" width="380"> | **音乐演出**<br>一放音乐，它就登台。可选桌面小舞台或全屏演出，射灯、节拍光环、频谱会随音乐变化，也可以换上自己布置的舞台。 |
| <img src="images/feature-weather.webp" width="380"> | **天气与桌面特效**<br>给桌面加点天气：雨、云、风都能显示，也可以在右键「特效」里挑视觉效果。 |
| <img src="images/feature-feeding.webp" width="380"> | **文件投喂**<br>把文件拖到宠物嘴边，看它张嘴、咀嚼、吞咽 —— 文件会被送进系统回收站，顺手清理不需要的东西。 |
| <img src="images/feature-live.webp" width="380"> | **直播互动**<br>观众发弹幕，它来表演。连接直播桥接后，关注、礼物和弹幕都能触发动作，还能在工坊里把关键词和指定动作绑在一起。 |
| <img src="images/feature-face.webp" width="380"> | **摄像头面追**<br>眨眼、张嘴、转头，宠物跟着你做。2D / 3D 宠物都支持，可选实体摄像头或 OBS 虚拟摄像头，灵敏度可调。视频画面只在本机处理。 |
| <img src="images/feature-game.webp" width="380"> | **出气筒**<br>右键选择「出气筒」进入桌面解压小游戏，换道具看宠物的夸张表情和逃跑动作。 |
| <img src="images/feature-tools.webp" width="380"> | **桌面工具**<br>陪伴之外也能提醒你休息：记事本、闹钟、喝水打卡、久坐提醒、定时关机。 |

## 演示视频

84 秒演示（桌面陪伴、跟打键盘、音乐演出、文件投喂、直播互动）放在官网首页，点这里看：https://pet.stormyz.cn

## 教程：自己造一只宠物

宠物可以自己做：一张立绘或一个带骨骼的 3D 模型，加一套舞台，就是一只属于你的桌宠。

| 教程 | 内容 |
| --- | --- |
| **[2D 工坊使用指南](docs/tutorial-2d.md)** | 立绘导入、16 个锚点、关键帧动作、粒子特效、事件触发、舞蹈绑定、片段编排，七个页签一路做完 |
| **[3D 工坊使用指南](docs/tutorial-3d.md)** | 导入带骨骼的 FBX / GLB、模型调正、动画片段、骨骼变换校正、弹幕绑定、骨骼映射、动作编排、特效挂点 |
| **[舞台工坊使用指南](docs/tutorial-stage.md)** | 舞台底子、观众与投屏、烟雾、灯光、道具、烟花、飘落与泡泡、光束与水波、频谱，九个页签逐个调 |
| **[直播联动使用指南](docs/tutorial-live.md)** | 浏览器辅助插件安装配对、九个直播平台各能读到什么、弹幕关键词绑动作、排查顺序与隐私边界 |

| <img src="images/workshop-2d.png" width="300"> | <img src="images/workshop-3d.png" width="300"> | <img src="images/workshop-stage.png" width="300"> |
| --- | --- | --- |
| 2D 工坊 | 3D 工坊 | 舞台工坊 |

做好的宠物可以打包成 `.pet` 文件，双击就能导入到客户端 —— 程序会自动把它装进当前运行的实例里。

## 系统要求

- Windows 10 / 11，64 位
- 需要系统有正常的音频输出（音乐演出依赖系统实际播放的声音）

## 常见问题

**为什么放音乐它没反应？**
宠物只在实际有声音输出时进入演出状态。确认没有静音、输出设备正常，并且音乐确实通过系统声卡在播放。

**安装包会不会是病毒？杀毒软件报了呢？**
主程序没有签名，所以部分杀软会对「未签名 + 刚出现的新文件」报警，这是启发式判断，不是查到了具体行为。用发布页的 SHA-256 核对下载到的 ZIP 是否一致，一致就是原包；也可以上传到 VirusTotal 自己看一眼。介意的话可以先在虚拟机里试。

**怎么退出？**
右键托盘图标 → 退出。

**怎么换宠物？**
右键菜单进入工坊，或者从宠物商店下载；也可以直接双击 `.pet` 文件导入。

**同时开两个会怎样？**
程序是单实例的，第二次启动会把已经开着的窗口唤到前面，不会再开一个进程。

**设置存在哪？**
`%APPDATA%\Godot\app_userdata\DesktopPet`，卸载时删掉这个目录即可彻底清除。

## 关于本仓库

本仓库只放下载说明和演示图，**不包含程序源码**。
Release 附件是官方构建的 Windows 客户端，请优先从这里或官网下载，其他来源的安装包无法保证未被改动。

---

官网：https://pet.stormyz.cn
