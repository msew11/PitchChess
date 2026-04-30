## ADDED Requirements

### Requirement: 阵型锚点定义 (Formation Anchors)
系统 SHALL 支持定义 11 个逻辑位置，每个位置对应棋盘上的一个坐标。

#### Scenario: 阵型镜像生成
- **WHEN** 载入 4-4-2 阵型模板
- **THEN** 系统 SHALL 为 Team A 生成原始坐标，并为 Team B 自动计算镜像后的坐标

### Requirement: 球员位置锚定行为 (Positional Anchoring)
球员在无球且远离球权时，其行为逻辑 SHALL 产生一个向“阵型锚点”移动的权重。

#### Scenario: 归位跑位
- **WHEN** 球员离开锚点超过 1 格且球在远端
- **THEN** 球员决策 SHALL 包含返回锚点坐标的意向权重
