## ADDED Requirements

### Requirement: 效用评分评估 (Utility Scoring)
球员决策 MUST 通过对比多个动作（射门、传球、盘带）的效用分来选择最优行为。

#### Scenario: 射门倾向性
- **WHEN** 球员持球进入禁区且射门分（基于属性与距离）高于传球分
- **THEN** 球员决策 SHALL 选择射门动作

### Requirement: 动态视野权重 (Dynamic FOV Weighting)
传球决策系统 SHALL 根据球员的 PAS (传导) 属性动态调整远近队友的权重。

#### Scenario: 高 PAS 球员的长传发现
- **WHEN** 远端队友处于空档且持球人 PAS 属性较高
- **THEN** 系统 SHALL 降低距离造成的负面权重，允许球员选择长传
