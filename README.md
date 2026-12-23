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
  <a href="https://github.com/mcyu-run/yuyan-dual/releases/download/v0.3.10-thor.3/yuyan-thor-touch-3.apk"><strong>下载 AYN Thor 双屏测试版 3 APK</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/RenJoyStars/yuyan-dual/releases/latest">上游正式版</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Maditer/YuyanDual">上游项目</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/RenJoyStars">维护者主页</a>
</p>

---

## AYN Thor 下屏打字，上屏可触控

[双屏测试版 3](https://github.com/mcyu-run/yuyan-dual/releases/tag/v0.3.10-thor.3) 修复了下屏键盘打开后上屏无法触控的问题。现在可以保持键盘打开，在上屏点击按钮、滚动页面或切换输入框。也修复了测试版 2 在部分情况下把键盘退回上屏的问题。

**安装与升级**

1. 已安装测试版 1 或 2 的用户请先备份需要保留的设置和词库。签名已更换，请卸载旧测试版再安装，卸载会清除旧测试版的本地数据。上游正式版可以保留。
2. 下载并安装 `yuyan-thor-touch-3.apk`（ARM64 调试包，包名 `com.yuyan.pinyin.online.debug`）。
3. 在系统输入法设置中启用并选中「语燕双屏版（双屏测试 3）」。

**真机验证**　已在 AYN Thor（Android 13）上通过 ADB 验证上屏点击、滚动、切换输入框、下屏九键中文选词和同屏输入。连续收起再打开键盘 10 次，上屏点击均正常。默认九键界面与修复前的仓库版本截图逐像素一致。游戏和远程桌面应用尚未逐一验证。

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
