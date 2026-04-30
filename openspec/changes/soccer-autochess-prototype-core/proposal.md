## Why

构建一个“足球自走棋”原型。核心目标是建立一个高性能、确定性且与表现层解耦的战斗引擎，为后续的策略对战、服务器校验和跨平台运行奠定基础。

## What Changes

- **核心数据结构**: 建立纯 C# 的 `WorldState`、`PlayerData` 和 `BallData`，使用整数坐标确保确定性。
- **AP 行动系统**: 实现基于 `PAC` (爆发) 属性的非线性决策触发机制。
- **效用评分 AI**: 构建基于权重的决策系统，支持球员进行射门、传球和盘带的智能化选择。
- **阵型系统**: 实现 `ScriptableObject` 驱动的阵型配置，支持 15x10 棋盘的战术映射。
- **表现层解耦**: 战斗逻辑不再依赖 Unity GameObject，仅通过数据同步进行渲染。

## Capabilities

### New Capabilities
- `battle-engine-core`: 纯 C# 实现的 ECS 战斗核心引擎。
- `formation-system`: 战术阵型定义与坐标映射系统。
- `player-ai-logic`: 基于效用评分（Utility Scoring）的球员行为树/决策系统。

### Modified Capabilities
<!-- 无 -->

## Impact

- **系统架构**: 采用逻辑与表现分离的模式，逻辑层可在独立 C# 环境运行。
- **性能**: 通过扁平数据结构提升大规模计算效率。
- **网络**: 极小的状态包体积，支持高性能的战斗同步与校验。
