# 我的世界（Minecraft）开发指南

> 基于 GitHub 开源仓库整理的 Minecraft 开发技术栈与学习路径

## 目录

- [核心编程语言](#核心编程语言)
- [开发方向与技术栈](#开发方向与技术栈)
  - [服务器插件开发](#1-服务器插件开发)
  - [Mod 开发（Java版）](#2-mod-开发java版)
  - [基岩版开发](#3-基岩版开发)
  - [其他相关技能](#4-其他相关技能)
- [学习路径建议](#学习路径建议)
- [推荐资源](#推荐资源)
- [GitHub 热门仓库](#github-热门仓库)

---

## 核心编程语言

| 语言 | 用途 | 重要性 | 推荐程度 |
|------|------|--------|----------|
| **Java** | Java 版插件/Mod 开发 | ⭐⭐⭐ 必须掌握 | 🔥🔥🔥 |
| **Kotlin** | 替代 Java，更简洁现代 | ⭐⭐ 强烈推荐 | 🔥🔥🔥 |
| **JavaScript** | 基岩版行为包/脚本 | ⭐⭐ 基岩版必备 | 🔥🔥 |
| **JSON** | 配置文件、数据定义 | ⭐⭐ 通用 | 🔥🔥 |
| **YAML** | 插件配置、数据存储 | ⭐⭐ 通用 | 🔥🔥 |

---

## 开发方向与技术栈

### 1. 服务器插件开发

#### 主流 API 框架
- **Bukkit** - 基础插件 API
- **Spigot** - Bukkit 的分支，性能优化
- **Paper** - Spigot 的进一步优化，推荐首选
- **Purpur** - Paper 的分支，更多自定义功能

#### 构建工具
- **Gradle** + **Kotlin DSL**（推荐）
- **Maven**（传统选择）

#### 关键技术
```
- Bukkit/Spigot/Paper API 使用
- 事件系统（Event System）
- 命令系统（Command API）
- GUI 界面开发（Inventory GUI）
- 数据存储（YAML, SQLite, MySQL）
- NMS（net.minecraft.server）底层操作
```

#### 推荐学习资源
- [PaperMC 官方文档](https://docs.papermc.io/)
- [SpigotMC 教程](https://www.spigotmc.org/wiki/)

---

### 2. Mod 开发（Java版）

#### 主流 Mod 加载器
- **Forge** - 老牌 Mod 加载器，生态丰富
- **Fabric** - 轻量级，开发更现代，推荐新手
- **NeoForge** - Forge 的分支，未来趋势

#### 开发工具链
- **ForgeGradle** / **Fabric Loom** - 构建工具
- **MCP（Mod Coder Pack）** - 代码映射
- **Mixin** - 运行时代码修改框架

#### 关键技术
```
- 物品（Items）与方块（Blocks）注册
- 实体（Entities）与生物（Mobs）
- 世界生成（World Generation）
- 网络通信（Networking）
- 渲染与客户端（Rendering）
- 数据包（Data Packs）
```

#### 推荐学习资源
- [Forge 官方文档](https://docs.minecraftforge.net/)
- [Fabric Wiki](https://fabricmc.net/wiki/)
- [Minecraft Forge 社区](https://minecraftforge.net/)

---

### 3. 基岩版开发

#### 技术栈
- **JSON** - 行为包、资源包定义
- **JavaScript** - 游戏逻辑脚本
- **Molang** - 微软表达式语言（动画、渲染）

#### 开发类型
- **行为包（Behavior Packs）** - 修改游戏逻辑
- **资源包（Resource Packs）** - 修改材质、模型、声音
- **脚本 API** - 使用 JavaScript 编写游戏逻辑
- **Addon** - 组合行为包和资源包

#### 关键技术
```
- 实体行为定义（Entity Behaviors）
- 方块与物品组件（Components）
- 配方与合成（Recipes）
- 脚本事件系统
- 自定义 UI 界面
```

#### 推荐学习资源
- [微软官方文档](https://learn.microsoft.com/en-us/minecraft/creator/)
- [Bedrock Wiki](https://wiki.bedrock.dev/)

---

### 4. 其他相关技能

| 技能 | 用途 | 学习难度 |
|------|------|----------|
| **Git/GitHub** | 版本控制、协作开发 | ⭐⭐ 容易 |
| **Gradle/Maven** | 项目构建与依赖管理 | ⭐⭐⭐ 中等 |
| **TCP/网络编程** | 开发代理、自定义服务端 | ⭐⭐⭐⭐ 较难 |
| **Rust/C++** | 高性能服务端开发（进阶） | ⭐⭐⭐⭐⭐ 困难 |
| **数据库（SQL）** | 玩家数据、插件配置存储 | ⭐⭐⭐ 中等 |

---

## 学习路径建议

### 第一阶段：入门（1-2个月）
1. **Java 基础**
   - 语法、面向对象、集合框架
   - Lambda 表达式、Stream API
   
2. **第一个插件**
   - 搭建 Paper 服务器
   - 学习 Bukkit API 基础
   - 开发简单的命令插件

### 第二阶段：进阶（2-4个月）
3. **深入插件开发**
   - 事件系统与监听器
   - GUI 界面开发
   - 数据持久化（文件/数据库）
   
4. **学习 Kotlin**（强烈推荐）
   - 语法糖与协程
   - 用 Kotlin 重写插件

### 第三阶段：专精（4-8个月）
5. **Mod 开发**（选 Forge 或 Fabric）
   - 物品与方块注册
   - 世界生成与维度
   - 网络同步与客户端渲染
   
6. **NMS 底层操作**
   - 反射与版本兼容
   - 数据包操作
   - 自定义实体与AI

### 第四阶段：大师（持续学习）
7. **基岩版开发**
   - 行为包与资源包
   - JavaScript 脚本 API
   
8. **服务端开发**
   - 自定义服务端核心
   - 高性能网络编程
   - 分布式架构

---

## 推荐资源

### 官方文档
- [PaperMC 文档](https://docs.papermc.io/)
- [Fabric Wiki](https://fabricmc.net/wiki/)
- [Forge 文档](https://docs.minecraftforge.net/)
- [微软 Creator 文档](https://learn.microsoft.com/en-us/minecraft/creator/)

### 社区与论坛
- [SpigotMC](https://www.spigotmc.org/) - Java 版插件社区
- [PaperMC Discord](https://discord.gg/papermc) - Paper 官方 Discord
- [Fabric Discord](https://discord.gg/v6v4pMv) - Fabric 社区
- [Minecraft Forge 论坛](https://forums.minecraftforge.net/)

### 视频教程
- YouTube 搜索："Minecraft Plugin Tutorial"
- Bilibili 搜索："我的世界插件开发"

---

## GitHub 热门仓库

### 插件开发工具
- [run-task](https://github.com/jpenilla/run-task) - Gradle 插件，简化服务器测试
- [ManaDrop](https://github.com/Iltotore/ManaDrop) - Minecraft 开发的 Gradle 插件
- [PluginUtils](https://github.com/Exortions/PluginUtils) - Spigot 插件开发工具库

### 资源列表
- [awesome-minecraft](https://github.com/LiteDevelopers/awesome-minecraft) - Minecraft 开发资源大集合

### IDE 工具
- [MCIDE](https://github.com/MC-IDE/MCIDE) - 基于 IntelliJ 的 Minecraft 开发 IDE
- [ModPublish](https://github.com/404Setup/ModPublish) - 自动发布 Mod 到 CurseForge/Modrinth

### 基岩版工具
- [mc-debug-tools](https://github.com/gassayping/mc-debug-tools) - 基岩版调试工具

### 服务端实现
- [CactusMC](https://github.com/Cactus-minecraft-server/CactusMC) - Rust 编写的 Minecraft 服务端

---

## 总结

成为 Minecraft 开发者的关键：

1. **掌握 Java** - 这是最重要的基础
2. **选择方向** - 插件、Mod 或基岩版
3. **实践为王** - 多写代码，多做项目
4. **加入社区** - Discord、论坛、GitHub
5. **持续学习** - Minecraft 版本更新快，要跟上节奏

> 💡 **建议**：初学者从 **Paper 插件开发** 入手，Java 基础 + Kotlin 进阶，然后转向 Mod 开发。

---

*最后更新：2026-05-16*

*本指南由 OpenCode AI 整理生成，基于 GitHub 开源项目分析*
