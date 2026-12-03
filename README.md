# restore-awesun-xfce v1.2.8

在 **豆包云电脑**里一键恢复向日葵远程控制环境：把桌面还原到「中文 XFCE + 向日葵可被远端控制 + 常用程序依赖齐全」的可用状态。它是针对豆包云电脑桌面会话 `:99.0` 写的恢复脚本，**不是通用 Linux 安装器**。底层系统为 Ubuntu 22.04。

## 恢复完成后得到什么

- 中文 XFCE 图形桌面（`zh_CN.UTF-8`，菜单、桌面图标、系统提示均为中文）。
- 向日葵 16.8.0.34767；root 运行 `awesun_daemon` / `awesun --mod=service`，前台再启动用户态主界面。
- `libfake_sd.so` 会话伪造 + `libpre_enum.so`，已打补丁的 `sl-client-desktop.so`，桌面代理 wrapper `awesun_desktop`。
- **自动接受控制 watcher**：远端发起连接时，先清理 XFCE 屏保全屏遮挡层，再自动点「接受」，无需手动确认。
- 向日葵主窗口和 watcher 的用户登录自启；桌面上的中文「一键恢复环境」图形入口。
- XFCE 配置、全部 48 个桌面快捷方式、向日葵本机登录数据。
- 常用桌面程序依赖：TeXdoctk、IDA Pro 9.5、Fcitx 5、夸克网盘、Hiddify。
- 夸克网盘默认深色界面；顶部太阳/月亮按钮可切换浅色 / 深色 / 跟随系统，桌面另有「夸克外观切换」入口（无需重启客户端）。

## 使用前需要准备 / 先下载什么

### 豆包云电脑（被控制端）

1. **环境**：豆包云电脑桌面会话（底层 Ubuntu 22.04），能访问 Ubuntu 软件源，用于安装 XFCE、`xdotool`、ImageMagick、`xwininfo`、GTK Python 绑定等依赖。
2. **权限**：需要 root；脚本自动通过 `sudo` 提权，当前已是 root 时直接执行即可。
3. **恢复包文件**：仓库内的 `restore.sh`、`assets/`、`config/`、`scripts/` 需齐全。向日葵安装包已内置在 `assets/awesun_16.8.0.34767_amd64.deb`，**不需要单独下载向日葵**。
4. **登录缓存（脚本会读取，属敏感数据）**：`user-data/oray-and-awesun.tar.gz`，内含向日葵本机账号 / 登录缓存。**不要外传、不要打进公开 Release 包。**

### 你自己的手机 / 电脑（控制端）

1. 安装向日葵远程控制客户端（手机 App 或桌面版），使用向日葵账号登录。
2. 恢复完成后，在云电脑向日葵界面读取**本机识别码**（识别码由向日葵服务端分配，服务重启后可能变化；脚本不写死旧码）。
3. 用识别码 + 账号授权后即可连入云电脑桌面。

## 怎么运行

### 图形界面（推荐）

双击桌面上的 **「一键恢复环境」**，或运行：

```bash
/home/user/Doubao/chats/38457194346802946/restore-awesun-xfce-v1.2.8/scripts/launch_restore_gui.sh
```

### 命令行

```bash
cd /home/user/Doubao/chats/38457194346802946/restore-awesun-xfce-v1.2.8
sudo bash restore.sh
```

### 只检查、不修改系统

```bash
sudo bash restore.sh --check
```

## 脚本执行流程

1. 停止旧的向日葵 daemon / service / UI 和 watcher。
2. 检查并安装 XFCE、`xdotool`、ImageMagick、`xwininfo`、GTK Python 绑定等依赖。
3. 安装常用桌面程序依赖：`perl-tk`、`libxcb-cursor0`、`fcitx5-config-qt`、KDE / Qt 运行库等。
4. 配置 `zh_CN.UTF-8` 中文 locale，安装 XFCE 中文翻译，禁用 XFCE 屏保。
5. 确认 `Xvnc :99.0` 和 `/run/user/1234` 的 DBus session 可用，并补 `/run/user/1234/bus` 兼容别名。
6. 必要时安装同版本向日葵 deb；恢复 wrapper、X11 补丁插件、`/tmp` 下两个 shim。
7. 恢复向日葵账号 / 本地登录数据和 XFCE 配置。
8. 恢复全部桌面快捷方式、夸克网盘启动器、向日葵主窗口和 watcher 的登录自启；夸克正在运行时会重启一次清理旧实例状态。
9. 把 XFCE 交给 supervisord 托管，禁用 Openbox 自启。
10. 启动 root 向日葵服务，再启动可见的用户态主界面。
11. 启动新版自动接受 watcher，并生成中文「一键恢复环境」桌面入口。

## 自动接受说明

旧版自动接受失败的原因不是 watcher 没开，而是 **XFCE 屏保 `xfce4-screensaver` 的全屏输入窗口盖在控制请求弹窗上面**，点击被屏保层截走。

v1.2.8 的处理：

- 不把 XFCE 屏保加入系统自启动；
- 关闭 `/saver/enabled` 和 `/lock/enabled`；
- watcher 发现请求时，再按完整路径清理一次 `xfce4-screensaver`；
- 点击「接受」按钮中心 `356,151`，不再使用旧的 `347,143`。

如果恢复后仍有旧屏保窗口，脚本 / watcher 会自动清理，不需要手动点。

## 注意事项

- 本项目为 **豆包云电脑桌面会话 `:99.0`（底层 Ubuntu 22.04）** 定制，不适用于其他发行版或裸机桌面。
- 运行时会重启向日葵服务和 XFCE，**当前远程会话会短暂断开**，请在可接受断线的时候运行。
- **本机识别码由向日葵服务端分配，服务重启后可能变化**；脚本不写死旧码，以恢复后界面显示为准。
- 脚本备份自动放在 `/home/user/.restore-backups/<时间戳>/`。
- `user-data/oray-and-awesun.tar.gz` 含向日葵本机账号 / 登录缓存，属于敏感数据，不要外传；打包发布前应排除 `user-data` 目录，并核对 Release 资产中不含该缓存。

## 目录结构

```
restore-awesun-xfce-v1.2.8/
├── restore.sh                    # 一键入口
├── VERSION                       # 1.2.8
├── README.md
├── MANIFEST.md
├── assets/
│   ├── awesun_16.8.0.34767_amd64.deb
│   ├── awesun_desktop.bin
│   ├── awesun_desktop.wrapper
│   ├── sl-client-desktop.so.patched
│   ├── libfake_sd.so
│   ├── libpre_enum.so
│   ├── fake_sd.c
│   └── pre_enum.c
├── config/
│   ├── bin/quark-drive-complete
│   ├── bin/quark-theme-toggle
│   ├── bin/quark-login-guard
│   ├── autostart/awesun-gui.desktop
│   ├── autostart/awesun-auto-accept.desktop
│   ├── autostart/xfdesktop.desktop
│   ├── supervisord/xfce.conf
│   ├── supervisord/vnc.conf
│   ├── supervisord/dbus.conf
│   ├── supervisord/fcitx5.conf
│   ├── locale/zh_CN/*.mo
│   ├── xfce4/xfce4-config.tar.gz
│   └── desktop/*.desktop
├── scripts/
│   ├── watch_accept.sh
│   ├── restore_gui.py
│   └── launch_restore_gui.sh
└── user-data/oray-and-awesun.tar.gz
```

## 版本记录

- v1.0.0：首个可执行版本，已验证完整恢复 XFCE + 向日葵 + 自动接受。
- v1.1.0：增加中文桌面 / 中文一键恢复界面；修复 XFCE 屏保遮挡导致自动接受失败的问题。
- v1.2.4：补齐 48 个桌面快捷方式、常用桌面程序依赖、夸克启动器、向日葵 / 自动接受登录自启，补 VNC / DBus / Fcitx supervisor 配置，夸克默认深色主题并自动清理旧实例，修复 DBus 单实例路径；修复「文件系统」入口打不开，新增根目录快捷方式和 Thunar 前置脚本；新增夸克外观切换脚本。
- v1.2.5：修复夸克「有时正常、有时回到登录页」的竞态。启动器改为 `flock` 串行启动，已有窗口只聚焦不重复开实例；外观切换改为 TERM 退出并等待进程消失后再改数据库 / 重启；新增 `quark-login-guard`，在有账号但 `secrets.json` 丢失 / 半截时自动从快照补齐，并在恢复后保存登录态快照。
- v1.2.6：夸克外观切换改为**无重启**。用 `xdotool` 点主界面顶部工具栏的太阳 / 月亮按钮，按 `dark -> system -> light -> dark` 的顺序循环点击直到目标主题，客户端 PID 不变、登录态不变；不再 `pkill` / 重启。
- v1.2.8（当前）：在 v1.2.6 的无重启切换前再补一步「先激活夸克窗口」，避免桌面快捷方式在夸克被其他窗口遮住时，点击落到别的窗口上；仍不重启客户端。
