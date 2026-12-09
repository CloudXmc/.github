<p align="center">
  <img src="assets/cloudxmc.png" width="200" alt="CloudXmc 云朵图标">
</p>

<h1 align="center">CloudXmc</h1>

<p align="center">
  <strong>把插件、模组与服务端玩法带进方块世界</strong>
</p>

<p align="center">
  Minecraft Java Edition · 服务端插件 · 客户端模组
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Minecraft-Java-62B47A?style=flat-square" alt="Minecraft Java">
  <img src="https://img.shields.io/badge/Folia-Paper-5865F2?style=flat-square" alt="Folia / Paper">
  <img src="https://img.shields.io/badge/Java-21%20%2F%2025-E08A20?style=flat-square" alt="Java 21 / 25">
</p>

<p align="center">
  <a href="https://github.com/CloudXmc/CloudXMusic">云朵音乐盒</a> ·
  <a href="https://github.com/CloudXmc/CloudFishing">云朵钓鱼</a> ·
  <a href="https://github.com/CloudXmc/CloudTeam">云朵团队</a> ·
  <a href="https://github.com/CloudXmc/.github/blob/main/profile/PROJECTS.md">全部项目</a>
</p>

CloudXmc 由 **xWtree** 维护，面向 Minecraft Java Edition 开发插件、客户端模组与服务端玩法。项目重点覆盖 Paper/Folia 兼容、中文交互体验、CraftEngine 内容包以及客户端与服务器的配套能力。

## 精选项目

| 项目 | 说明 |
| --- | --- |
| [CloudXMusic](https://github.com/CloudXmc/CloudXMusic) | 网易云、QQ 音乐与酷狗聚合播放器，支持歌单、逐字歌词、灵动岛和 3D 世界歌词。 |
| [CloudFishing](https://github.com/CloudXmc/CloudFishing) | 鱼竿、鱼饵、鱼池、小游戏与经济出售一体的服务端钓鱼玩法。 |
| [CloudTeam](https://github.com/CloudXmc/CloudTeam) | 支持人数档位、扩展玩法与配套能力的服务端团队系统。 |
| [CloudCAPE](https://github.com/CloudXmc/CloudCAPE) | Fabric 客户端与 Folia 服务端配套的披风系统。 |
| [CloudAircraft](https://github.com/CloudXmc/CloudAircraft) | 面向服务端的沉浸式飞行器玩法扩展。 |

## 服务端玩法

| 项目 | 方向 |
| --- | --- |
| [CloudGrowthLantern](https://github.com/CloudXmc/CloudGrowthLantern) | 生长灯笼玩法与 CraftEngine 内容。 |
| [CloudBreweryShop](https://github.com/CloudXmc/CloudBreweryShop) | 酿酒玩法与商店系统的服务端桥接。 |
| [CloudBank](https://github.com/CloudXmc/CloudBank) | 银行与经济系统。 |
| [CloudXmcAPI](https://github.com/CloudXmc/CloudXmcAPI) | 玩家身份、设备与配套服务的 API 扩展。 |

## 客户端与工具

| 项目 | 方向 |
| --- | --- |
| [CloudAutoFish](https://github.com/CloudXmc/cloudx-autofish) | 面向 Minecraft 新版本的 Fabric 客户端自动钓鱼模组。 |
| [CloudSkinLoader](https://github.com/CloudXmc/CloudSkinLoader) | 多版本 Fabric 客户端皮肤加载项目。 |
| [CloudXPointsShop](https://github.com/CloudXmc/CloudXPointsShop) | 基于 PlayerPoints 的点券箱子商店。 |
| [CloudUnbreakable](https://github.com/CloudXmc/CloudUnbreakable) | 物品耐久与不可破坏控制。 |
| [CloudHidePlayers](https://github.com/CloudXmc/CloudHidePlayers) | 隐藏服务器列表人数和悬浮玩家名单。 |
| [CloudSpawnControl](https://github.com/CloudXmc/CloudSpawnControl) | 区域刷怪、AI 间隔与实体数量控制。 |
Fabric 版本的 JAR 与反编译源码归档。 |

## 开发约定

- 以 Bukkit/Paper API 为基础，目标兼容 Paper 与 Folia。
- 配置、消息、指令、监听器和业务逻辑分层维护。
- 中文文本统一使用 MiniMessage，所有消息抽离到配置。
- 依赖优先通过构建文件或运行时加载，成品不随意打包公共库。
- 修改涉及 Folia 时，需要明确 Entity、Region 与 Global 上下文，并说明真实测试范围。

## 项目状态

各项目的 Minecraft 版本、Java 版本、构建方式和验证进度并不相同，请先阅读对应仓库的 README。公开源码、`folia-supported: true` 或历史构建记录均不能单独证明当前版本已经通过 Folia 实服测试。

## 参与贡献

欢迎提交可复现的问题和范围明确的改进。反馈时请附上项目版本、Java 版本、Minecraft 与服务端/加载器完整版本、复现步骤和脱敏日志。

[贡献说明](https://github.com/CloudXmc/.github/blob/main/CONTRIBUTING.md) ·
[全部公开项目](https://github.com/CloudXmc/.github/blob/main/profile/PROJECTS.md)
