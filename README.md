# restore-awesun-xfce v1.2.7

Ubuntu 22.04 云主机 XFCE 桌面 + 向日葵远程控制 + 夸克网盘的一键恢复包。

## 包含

- 中文 XFCE 桌面（`zh_CN.UTF-8`）与 48 个桌面快捷方式
- 向日葵 16.8.0.34767、自动接受控制 watcher、登录自启
- 夸克网盘 Linux 客户端、登录态守护、无重启外观切换
- TeXdoctk、IDA Pro 9.5、Fcitx 5、Hiddify 等桌面程序依赖
- 桌面“一键恢复环境”图形入口

## 下载

从 [Releases](https://github.com/oooq18/restore-awesun-xfce/releases/tag/v1.2.7) 下载：

- `restore-awesun-xfce-v1.2.7.tar.gz`

SHA256：

```text
c7969172c153a06308fba96e9f9b1ab4eb27082d933012d1c3794fa3a874f74b  restore-awesun-xfce-v1.2.7.tar.gz
```

## 使用

```bash
tar -xzf restore-awesun-xfce-v1.2.7.tar.gz
cd restore-awesun-xfce-v1.2.7
sudo bash restore.sh
```

只检查不修改：

```bash
sudo bash restore.sh --check
```

也可以双击桌面上的“一键恢复环境”使用图形界面。

## 说明

- 仅适用于 Ubuntu 22.04 / 云主机 `:99.0`。
- `restore.sh` 会自动安装 `libwebkit2gtk-4.1-0`、`libayatana-appindicator3-1` 等运行库。
- 恢复流程会重启向日葵和 XFCE，正在远程连接的会话会短暂断开；请在可接受断线时运行。
- `user-data/oray-and-awesun.tar.gz` 含向日葵本机登录缓存，属于敏感数据，不要外传。
