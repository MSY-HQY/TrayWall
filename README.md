<h1 align="center">TrayWall</h1>

<p align="center"><img src="TrayWall_rollout.gif" width="800"></p>

<p align="center">壁纸轮播 + 动态壁纸 + 任务栏外观，三件事合在一个托盘小工具里</p>

<p align="center"><b>简体中文</b> | <a href="README_EN.md">English</a></p>

常驻系统托盘，不联网、不装驱动、不改系统设置，所有设置都写在它自己的配置里。主程序 218 KB，另带一个专门渲染视频的进程。

<h2 align="center">下载</h2>

- 安装包（GitHub）：https://github.com/MSY-HQY/TrayWall/releases/download/v1.0.3/TrayWall_1.0.3_Setup.exe
  （仓库首页右边栏点 **Releases** 也能找到；点绿色 Code → Download ZIP 下载的是仓库里的文档和截图，不含安装包）
- 夸克网盘：https://pan.quark.cn/s/241268d8fc0d
- 百度网盘：https://pan.baidu.com/s/1fek4lFHaBlT1gpt6H8IN6Q?pwd=Tray （提取码：`Tray`）

网盘里是按版本放的文件夹，以后更新会直接往里加新包，这两个链接不用换。链接失效请提 issue。

<h2 align="center">安装</h2>

用安装包（`TrayWall_1.0.3_Setup.exe`）的话一路下一步就行：

- 第一页选语言，中文和英文都在
- 装到当前用户目录，不用管理员权限
- 选完安装目录会多出一页，让你选**壁纸存放位置**，默认是你的文档文件夹。装完会在你选的位置建一个 `wallpaper` 文件夹，里面再分 `StatiWallpaper`、`LiveWallpaper`、`InteractiveWallpaper` 三个子文件夹，并把位置写进配置，程序一启动就认它
- 桌面快捷方式和开机自启自己勾

如果你机器上已经有 TrayWall 的配置，安装程序不会改它（怕覆盖你原来的设置），只在全新安装时才写。想换位置，程序菜单里「壁纸资源」随时能改。

不想装就用免安装版，解压到任意目录，双击 `TrayWall.exe` 就能用，壁纸文件夹自己建。

<h2 align="center">演示</h2>

<p align="center"><img src="demo.gif" width="720"></p>

<p align="center">完整版：<a href="demo.mp4">demo.mp4</a></p>

<h2 align="center">截图</h2>

<p align="center"><img src="screenshots/desktop-1.jpg" width="720"></p>

<p align="center"><img src="screenshots/desktop-2.jpg" width="720"></p>

<p align="center"><img src="screenshots/desktop-3.jpg" width="720"></p>

<h2 align="center">它能做什么</h2>

**静态壁纸轮播**

- 间隔预设 1 分钟到 1 小时，也能自定义（`45s / 10m / 2h / 1d`，纯数字按分钟算，最短 5 秒、最长 7 天）
- 三种切换方式：随机、按导入时间、按文件名
- 「不切换」是个开关，点一次暂停轮播，再点一次回到原来的间隔
- 换图可以淡入淡出，也可以直接切

**动态壁纸**

- 视频交给一个独立进程渲染，播完自动换下一个；也可以按固定时长换，或者干脆不换、一直重播当前这个
- 换片时新画面先铺满、旧画面再淡出，底下的静态壁纸不会露出来
- 渲染进程崩了主程序会自动把它拉起来接着播，不连累桌面图标和任务栏
- 智能暂停：窗口全屏、窗口最大化、用电池、锁屏、远程桌面，五个条件各自可勾，勾上就是启用自动检测，命中就暂停，条件消失自动接着播

**可交互壁纸（敬请期待）**

- 这一项还没做完：现在只在菜单里列出入口，点一下用浏览器打开，还算不上壁纸

**任务栏外观**

- 把任务栏分成七个场景：桌面、有窗口、窗口最大化、开始菜单、搜索、任务视图、节电模式
- 每个场景单独配一档外观（还原 / 不透明 / 透明 / 亚克力）和一个主题色，主题色可以调色相、明度、透明度
- 任务栏细线可以保留也可以隐藏
- 程序每 0.4 秒判一次当前是哪个场景，场景变了就换样式

**其它**

- 双击空白桌面隐藏或显示桌面图标（双击图标不算）
- 中英双语，浅色 / 深色 / 跟随系统三种主题
- 「关于」窗口里能打开使用说明、检查更新

<h2 align="center">怎么用</h2>

1. 解压到任意目录，双击 `TrayWall.exe`（首次运行 Windows SmartScreen 会拦一下，程序没签名，点"更多信息 → 仍要运行"）。
2. 右键托盘图标打开菜单。
3. 把壁纸放进根目录下的子文件夹，菜单里选对应的壁纸模式：

| 模式 | 文件夹 | 认哪些文件 |
|---|---|---|
| 静态壁纸 | `StatiWallpaper` | .jpg .jpeg .png .bmp |
| 动态壁纸 | `LiveWallpaper` | .mp4 .mkv .webm .avi .mov .m4v .flv .wmv .ts |
| 可交互壁纸（敬请期待） | `InteractiveWallpaper` | 还没做完 |

根目录默认是你的图片文件夹，可以在 `%AppData%\TrayWall\config.txt` 里改 `folder=`。

完整的说明在 [使用说明.pdf](使用说明.pdf)，中英双语，21 章。

<h2 align="center">常见问题</h2>

- **任务栏样式没变化**：注入件挂在资源管理器里，重启资源管理器或注销一次再看。
- **动态壁纸不播**：确认视频在 `LiveWallpaper` 里、扩展名对、文件不是 0 字节。
- **勾了智能暂停没反应**：它只管动态壁纸，只认有焦点的窗口，窗口化不满屏不算。
- **桌面图标被藏起来找不到入口**：双击桌面任意位置就恢复。
- **点「使用说明」没打开**：exe 同目录里没有 `使用说明.pdf`。

<h2 align="center">已知限制</h2>

- 程序没签名
- 任务栏外观靠把一小段自己的代码注入资源管理器实现，换 Windows 大版本可能失效；个别杀软会拦
- 注入件里那张表没有加锁：视觉树回调线程在增删、500 毫秒的定时器线程在遍历，两边同时碰上可能把表搞坏，崩的是 explorer.exe（整个桌面和任务栏）。**这一条还没修**，计划单独一轮改
- 退出后这段注入代码还留在资源管理器里（每 0.5 秒读一次样式文件），程序退出时已把样式写成还原档，任务栏会恢复正常；想彻底清掉要重启资源管理器或注销一次
- 多显示器只认主屏：副屏上的全屏窗口不会触发智能暂停，副屏的壁纸切换也是硬跳
- 动态壁纸会增加显卡和电池负担，插着电用更合适
- 智能暂停的锁屏判断靠系统事件，程序启动时屏幕已经锁着的话那一条不算

<h2 align="center">源码</h2>

https://github.com/MSY-HQY/TrayWall-src

<h2 align="center">开发初衷</h2>

因为商业化壁纸软件捆绑的生态太庞大、后台还有流氓捆绑，也因为 Windows 系统自带的壁纸轮播太糟糕。

<h2 align="center">致谢</h2>

- **HQY-MSY**（HaiQinYan）——共创作者。

<h2 align="center">许可</h2>

版权 © 2026 **MSY-HQY**（MarkSimon）与 **HQY-MSY**（HaiQinYan）共同所有。

GPL-3.0，见 [LICENSE](LICENSE)。

渲染进程用到的 libmpv 是 LGPL 许可，文本在 `第三方许可/` 里。
