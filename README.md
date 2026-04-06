# Minecraft 26.1 源码阅读笔记

> 通过阅读 Minecraft 26.1 (Java 版) 源码，学习 Java 和大型项目架构。

## 简介

本仓库记录了我从零开始阅读 Minecraft 源码的过程。基于 Fabric 开发环境，使用 IntelliJ IDEA 进行源码分析。笔记以 Markdown 格式编写，按模块分类。

## 环境要求

- Java 25 (Eclipse Temurin 推荐)
- IntelliJ IDEA (或任意支持 Gradle 的 IDE)
- Fabric 示例模组模板 (基于 Minecraft 26.1)

## 大纲

1. **宏观骨架** – 包结构、核心继承树、注册表系统
2. **世界与方块** – Level, Block, BlockEntity
3. **实体与玩家** – Entity, LivingEntity, Player, Avatar
4. **物品与合成** – Item, ItemStack, Recipe
5. **资源与数据驱动** – ResourceManager, Tag, LootTable
6. **网络与双端分离** – Packet, MinecraftServer / Minecraft

> 详细计划请参考 `docs/Outline.md` (如有)

## 使用

```bash
# 克隆本仓库
git clone https://github.com/iampeiru/minecraft-source-reading-notes.git

# 使用 IDEA 打开项目（自动识别 Gradle）
# 阅读笔记：进入 docs/ 文件夹
```

## 备注

- 笔记基于 Minecraft **26.1** (Java 25) 和 Fabric Loom 1.15.5
- 部分类名或包结构可能与旧版本不同，请以当前源码为准
