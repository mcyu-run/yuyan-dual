<p align="center">
  <img src="docs/banner.png" alt="语燕输入法双屏版" width="100%">
</p>

<h1 align="center">语燕输入法双屏版</h1>

<p align="center">
  <strong>面向 AYN Thor 等双屏安卓掌机的语燕输入法维护版</strong><br>
  <sub>移除离线语音 · 修复远程桌面键盘 · 双屏布局精修 · 补全 Rime 词库</sub>
</p>

<p align="center">
  <img alt="Android" src="https://img.shields.io/badge/Android-8.0%2B%20arm64-1D1D1F?style=flat-square">
  <img alt="Rime" src="https://img.shields.io/badge/Engine-Rime-0071E3?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/License-GPL--3.0-6E6E73?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/mcyu-run/yuyan-dual/releases/download/v0.3.10-thor.1/yuyan-thor-touch-debug.apk"><strong>下载 AYN Thor 触控测试版 APK</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/RenJoyStars/yuyan-dual/releases/latest">上游正式版</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Maditer/YuyanDual">上游项目</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/RenJoyStars">维护者主页</a>
</p>

---

## AYN Thor 下屏输入触控修复

[测试版 v0.3.10-thor.1](https://github.com/mcyu-run/yuyan-dual/releases/tag/v0.3.10-thor.1) 针对下屏键盘弹出后，必须收起键盘才能点击其他区域的问题。修复代码见 [触控修复分支](https://github.com/mcyu-run/yuyan-dual/tree/fix/ayn-thor-touch-passthrough)。

- **上屏**：键盘移到下屏时，清除上屏残留的键盘视图，让应用继续接收点击和滑动。
- **下屏**：在 Android 13 及以上，只有键盘、短语编辑栏和弹出层的可见区域接收触摸，外侧空白区域的点击交给后面的应用。

**安装与验证**（ARM64 调试包，尚待 AYN Thor 真机验证）

1. 下载并安装 `yuyan-thor-touch-debug.apk`，在系统输入法设置中启用并选择「语燕双屏版（触控测试）」。测试包使用独立包名 `com.yuyan.pinyin.online.debug`，可与上游正式版共存。
2. 在上屏点开输入框，保持下屏键盘打开，尝试滚动上屏页面、切换输入框，再用下屏键盘打字和选词。
3. 如需验证下屏空白区域，在「双屏」设置中关闭「主屏激活时强制全屏」，调低键盘高度后，点击键盘外露出的应用区域。

## 上游核心改动（基于 [Maditer/YuyanDual](https://github.com/Maditer/YuyanDual)）

| 模块 | 说明 |
| :--- | :--- |
| **精简离线语音** | 移除 sherpa-ncnn 离线语音与录音权限，大幅缩减安装包体积 |
| **远程桌面修复** | 修复 UU 远程等应用内点击输入框不弹出键盘的问题，支持在下屏显示键盘 |
| **双屏界面整理** | 发送键改为胶囊形、按屏幕真实高度计算键盘高度、修复副屏切回主屏失灵与旋转重排 |
| **补全 Rime 词库** | 补回预编译 Rime 方案与词库文件，克隆源码即可直接编译出可用安装包 |
| **聊天回车即发送** | 微信、QQ、企业微信、钉钉、飞书内回车直接发送，长按回车保留换行（可在键盘设置开关） |

## 上游正式版安装说明

1. 前往 [Releases](https://github.com/RenJoyStars/yuyan-dual/releases/latest) 下载 `arm64-v8a` 安装包；
2. 安装后在「系统 → 语言和输入法」中启用并设为默认输入法；
3. 首次打开会解压词库（约十余秒）。

> 包名为 `com.yuyan.pinyin.online.release`，与官方版不兼容，安装前请先卸载官方版。

## 开源协议

基于 [GNU General Public License v3.0](LICENSE) 开源，完整遵循上游协议并致谢原作者。
