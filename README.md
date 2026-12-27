# YAMT v4.0 简体中文界面版

PS Vita / PSTV 存储挂载工具 **YAMT（Yet another (re)mount tool）v4.0** 的设置界面简体中文版。

- 原版项目：https://github.com/SKGleba/yamt-vita （v4.0，2020-08-09）
- 仅汉化界面文本，挂载逻辑、内核补丁与选项行为与上游 v4.0 完全一致

## 文件

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| `yamt_cn.suprx` | 19,596 B | 设置界面简体中文版，替换设备中的 `yamt.suprx` |

## 前置条件

- 已破解并启用 enso，**仅支持固件 3.60 / 3.65**（上游限制）；
- 已安装 YAMT v4.0（本文件是界面模块，不含 `yamt.skprx` 内核模块）。

## 使用

1. 备份设备 `ur0:/tai/yamt.suprx`；
2. 用 VitaShell 或 FTP 把 `yamt_cn.suprx` 覆盖为 `ur0:/tai/yamt.suprx`；
3. 重启设备生效。

上游安装位置说明（供核对）：`yamt.skprx` 加入 enso 的 boot 配置，`yamt.suprx` 加入 `tai config.txt` 的 `*NPXS10015` 段。

## 回退

把备份的原版 `yamt.suprx` 覆盖回去并重启即可。

## 署名

原版版权归 SKGleba；本仓库只做界面汉化，不做功能改动。
