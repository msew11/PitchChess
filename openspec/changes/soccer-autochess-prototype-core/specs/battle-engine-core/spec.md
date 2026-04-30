## ADDED Requirements

### Requirement: 核心战斗循环 (Core Simulation Loop)
战斗引擎 SHALL 运行一个确定性的 Tick 系统（逻辑帧），不依赖于 Unity 的 Update。

#### Scenario: 逻辑帧递进
- **WHEN** 引擎接收到 Step 指令
- **THEN** 系统增加 Tick 计数，并按顺序执行 AP 增长、决策评估和动作执行逻辑

### Requirement: AP 驱动的决策触发
每个球员 MUST 拥有一个 AP (Action Points) 属性。只有当 AP 达到阈值（1000）且球员处于空闲状态时，才会触发行为决策。

#### Scenario: AP 达到阈值触发决策
- **WHEN** 球员 AP 累加达到 1000 且状态为 Idle
- **THEN** 引擎 SHALL 为该球员调用决策逻辑，并扣除相应 AP

### Requirement: 状态与表现分离 (State Separation)
战斗核心 MUST 将所有战斗数据存储在平直的数组（WorldState Snapshot）中，不持有任何 Unity 对象引用。

#### Scenario: 获取战斗快照
- **WHEN** 渲染层请求当前状态
- **THEN** 核心 SHALL 返回一个包含所有球员坐标、AP 和球权状态的数据结构

### Requirement: 确定性随机数
引擎 SHALL 使用种子随机数（Seeded Random），确保在相同输入和种子的前提下，多次模拟的结果完全一致。

#### Scenario: 重复模拟一致性
- **WHEN** 使用相同的 Seed 和初始状态运行两次模拟
- **THEN** 两次模拟产生的 WorldState 在任何 Tick 下均完全相等
