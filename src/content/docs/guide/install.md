---
title: 安装
description: "安装 MujoVerse 四个模组，或直接下载博物馆整合包。"
---

[在线播放两部中文教学视频](/guide/videos/)

## 下载生态整合包 RC1

[下载十模组整合包（.mrpack）](https://github.com/MujoVerse/ecosystem/releases/download/v1.21.1-rc.1/MujoVerse-Ecosystem-1.21.1-rc.1.mrpack)，在 Prism Launcher 或 Modrinth App 中导入为**新实例**。需要 Java 21 和 Minecraft Java 账号。启动后打开 **MujoVerse Museum** 参观 34 件展品，或进入 **MujoVerse FPV Airfield** 练飞；也可以新建创造模式世界，试驾四种实时机器人。

[手装十个 JAR](https://github.com/MujoVerse/ecosystem/releases/download/v1.21.1-rc.1/MujoVerse-Ecosystem-mods.zip) · [108 秒生态教学](https://github.com/MujoVerse/ecosystem/releases/download/v1.21.1-rc.1/MujoVerse-Ecosystem-Guide.zh-CN.mp4) · [115 秒 Go1 入门](https://github.com/MujoVerse/ecosystem/releases/download/v1.21.1-rc.1/MujoVerse-Go1-Guide.zh-CN.mp4) · [独立模组、SDK、模板和 VS2](https://github.com/MujoVerse/ecosystem/releases/tag/v1.21.1-rc.1)。手装时另加 Fabric API 0.116.17+1.21.1。VS2 只装在**独立的 1.20.1 实例**。

T2 展品和舞蹈可直接使用。实时 T2 需自备合法匹配资产；适配模板不带模型和策略权重。

## 你需要什么

| 项目 | 要求 |
|---|---|
| Minecraft | Java 版 **1.21.1** |
| 加载器 | **Fabric Loader 0.16.10** 或更新 |
| 前置 | **Fabric API**（1.21.1 版本） |
| 系统 | Windows x64、Linux x64、macOS（Apple 芯片） |
| 内存 | 建议给游戏分配 **4 GB** 以上 |

物理引擎和四台公开机器人的控制器已经打包。

:::caution[Windows 用户]
G1、K1、T1、Go1 用到的神经网络运行库需要「Microsoft Visual C++ 2015–2022 可再发行组件 (x64)」，大多数电脑已经装过。如果缺少，生成这些机器人时游戏会提示你，不会崩溃；其他功能不受影响。
:::

## 方式一：只装模组

1. 用你常用的启动器（官方启动器、Modrinth App、Prism、PCL、HMCL 等）创建 Fabric 1.21.1 实例。
2. 把下列 jar 放进实例的 `mods` 文件夹：

| 模组 | 作用 | 必需？ |
|---|---|---|
| MujoCraft | 物理引擎 | 必需 |
| MujoBots | 机器人核心 | 必需（依赖 MujoCraft） |
| 机器人包：G1、K1、T1、Go1、展品 | 每个包一台机器人或一组展品，按需安装 | 至少装一个 |
| MujoBots ONNX Runtime | 神经网络运行库 | G1、K1、T1、Go1 需要 |
| MinePilot | 驾驶机器人，程序与 AI 接口 | 推荐 |
| MineArena | 机器人足球 | 可选（依赖 MujoBots） |
| Fabric API | 前置 | 必需 |

3. 启动游戏，新建一个**创造模式**世界，打开创造物品栏里的 **MujoBots** 标签页和「工具与实用物品」。

## 方式二：博物馆整合包

想先看看能做什么，就下载[博物馆桌面试玩](/guide/museum/)。把 `.mrpack` 导入为新实例即可获得存档和匹配的模组；已有配套模组的实例可以只下载存档 ZIP。

## 常见问题

- **机器人生成后不走？** 它默认原地站立。手持 机器人遥控器右键它，或用 [MinePilot](/guide/driving/) 坐进驾驶位亲自开。
- **画面卡？** 每台实时机器人都在不停地计算物理和动作，数量多了会占用 CPU。展品机器人（图鉴里的）不做物理，几乎不占性能。
