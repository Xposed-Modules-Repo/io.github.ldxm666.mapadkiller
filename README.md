<div align="center">

# MapAdKiller

**高德、百度、腾讯地图的广告精简、导航实况与界面定制。**

[![Version](https://img.shields.io/badge/version-2.4.4.1-2ea44f?style=flat-square)](https://github.com/Xposed-Modules-Repo/io.github.ldxm666.mapadkiller/releases/tag/24410-2.4.4.1)
[![libxposed](https://img.shields.io/badge/libxposed-API%20102-0969da?style=flat-square)](https://github.com/libxposed/api)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=flat-square)](LICENSE)
[![Telegram 交流群](https://img.shields.io/badge/Telegram-交流群-26A5E4?style=flat-square)](https://t.me/MapAdkiller)
[![Telegram 通知频道](https://img.shields.io/badge/Telegram-通知频道-0A84C1?style=flat-square)](https://t.me/MapAdkillerr)

</div>

**[下载模块 2.4.4.1（24410）](https://github.com/Xposed-Modules-Repo/io.github.ldxm666.mapadkiller/releases/tag/24410-2.4.4.1)** · [主仓库](https://github.com/ldxm666/MapAdKiller) · [全部安装包](https://github.com/ldxm666/MapAdKiller/releases/tag/v2.4.4.1) · [验证记录](https://github.com/ldxm666/MapAdKiller/blob/v2.4.4.1/docs/VALIDATION-2.4.4.md)

## 安装与设置

1. 使用 Android 8.0 或更高版本及支持现代 Xposed API 102 的框架。安装 `Mapadkiller-lsp-v2.4.4.1.apk`。从 `2.3.6` 或更早版本升级时，先备份配置，旧版签名无法直接覆盖。
2. 在框架中启用模块，勾选已安装的原版地图并重开地图。普通去广功能无需勾选「系统界面」；如需小米 HyperOS 3 / ColorOS 原生超级岛自定义展开卡，请额外勾选 `com.android.systemui` 并重启系统界面。使用免 Root 内置版时请勿重复加载模块。
3. 在模块的「配置」页按地图调整开关，在「备份」页导出或导入 JSON。导航实况入口位于模块首页「实况活动通知」。

| 地图 | 适配版本 | 本次更新 |
| --- | --- | --- |
| 高德地图 | 国内 `17.06.0.2020`、Play `17.06.0.2022` | 分开控制首页低价商品和地点确认任务卡 |
| 百度地图 | `22.4.0` | 分开控制首页快捷入口、搜索页分类和底部语音入口 |
| 腾讯地图 | `11.9.0` | 细分地铁、公交站、停车场和充电站等主页兴趣点 |

## 导航实况

选择「自动适配」并发送测试实况通知。默认「接力」样式提示当前路段和下一步换乘，还可选择多段进度条。「深午夜蓝 5 段卡」需要系统界面作用域和兼容环境。下图为自绘示意。

![地铁换乘公交的 Android 实况示意图](https://raw.githubusercontent.com/ldxm666/MapAdKiller/v2.4.4.1/docs/images/2.4.4/relay.png)

**真机实测（小米 13 Pro · HyperOS 3 / Android 16）：** 勾选 `com.android.systemui` 并重启系统界面后，模块主页确认「超级岛自定义展开卡（SystemUI 钩子已就绪）」，「接力（小米 14-2）」与「深午夜蓝 5 段卡（自定义展开卡）」均通过系统焦点通知渲染（`FocusPlugin: onAuthSuccess`）；全部 49 组 Android 单测与 115 组正式产物 DEX 回归通过。

## Star 趋势

<div align="center">

[![Star History Chart](https://api.star-history.com/svg?repos=ldxm666/MapAdKiller&type=Date)](https://star-history.com/#ldxm666/MapAdKiller&Date)

</div>

## 项目与反馈

[更新记录](https://github.com/ldxm666/MapAdKiller/blob/v2.4.4.1/CHANGELOG.md) · [构建说明](https://github.com/ldxm666/MapAdKiller/blob/v2.4.4.1/BUILD.md) · [提交问题](https://github.com/ldxm666/MapAdKiller/issues) · [通知频道](https://t.me/MapAdkillerr) · [交流群](https://t.me/MapAdkiller)

反馈时请附地图版本、系统版本、框架版本、所选平台和复现步骤。分享日志前请移除账号、位置与订单等个人信息。项目代码按 [GPL-3.0-or-later](LICENSE) 发布。
