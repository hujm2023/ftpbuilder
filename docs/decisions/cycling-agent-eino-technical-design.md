# 骑行训练分析 Agent 技术方案

> 版本：v0.1
> 后端语言：Go
> Agent 框架：CloudWeGo Eino
> 优先模型供应商：OpenAI、DeepSeek
> 接入方式：Web / CLI
> 核心原则：**确定性计算 + Agent 编排 + 结构化输出 + 规则校验**

---

## 1. 背景与目标

本项目旨在构建一个面向骑行训练场景的智能 Agent，支持用户上传骑行运动数据文件，分析个人运动状态，并基于用户当前能力、历史训练负荷和目标，生成以若干周为周期的训练建议和训练计划。

该 Agent 运行在后端，通过 Web 页面或 CLI 接入。Agent 由大模型驱动，但大模型不直接负责运动指标计算，而是通过后端工具获取结构化数据，再进行解释、建议生成和计划组织。

CloudWeGo Eino 是 Go 语言 LLM 应用开发框架，提供 `ChatModel`、`Tool`、`Retriever`、`ChatTemplate` 等组件，并支持 ADK、工具调用、多 Agent 协作、上下文管理、interrupt/resume、graph/workflow 组合等能力；本方案将其作为 Agent runtime 和编排框架。

参考资料：

- CloudWeGo Eino GitHub: https://github.com/cloudwego/eino
- CloudWeGo Eino 文档: https://www.cloudwego.io/docs/eino/

---

## 2. 核心功能范围

### 2.1 MVP 功能

第一阶段重点实现以下能力：

1. 上传并解析 `.fit` 文件；
2. 生成单次骑行活动的结构化指标；
3. 分析功率、心率、踏频、速度、爬升、强度分布；
4. 基于结构化数据生成自然语言分析；
5. 支持 CLI 与 Web 调用同一套后端 API；
6. 接入 OpenAI 和 DeepSeek；
7. 使用 Eino Agent 调用后端工具完成任务。

MVP 边界必须保持收敛：第一阶段只交付单次 FIT 活动分析，不开放训练计划生成、近期训练状态分析、用户档案更新、主观反馈记录等能力。这些能力可以在代码结构上预留接口，但不应注册到 MVP Agent runner，也不应暴露为可用 API。

---

### 2.2 中期功能

1. 建立用户骑行档案；
2. 管理 FTP、最大心率、心率区间、功率区间；
3. 分析最近 4 / 6 / 12 周训练状态；
4. 估算训练负荷、疲劳、恢复趋势；
5. 自动识别训练间歇；
6. 根据用户目标生成 X 周训练计划；
7. 对训练计划做规则校验和安全降级。

---

### 2.3 长期功能

1. 动态调整训练计划；
2. 结合主观疲劳、睡眠、HRV、静息心率等恢复指标；
3. 接入 Garmin、Strava、Wahoo、COROS、Intervals.icu 等平台；
4. 多 Agent 协作，例如：
   - 活动分析 Agent；
   - 训练计划 Agent；
   - 恢复状态 Agent；
   - 数据质量 Agent；
5. 支持训练计划日历化、导出、提醒和复盘。

---

## 3. 非目标

第一阶段不做以下内容：

1. 不做医学诊断；
2. 不替代专业教练或医生；
3. 不直接接入第三方运动平台；
4. 不实现完整 TrainingPeaks / GoldenCheetah 级别指标体系；
5. 不让 LLM 直接解析 FIT 文件；
6. 不让 LLM 直接计算关键训练指标；
7. 不让 Agent 直接访问数据库；
8. 不把训练计划完全交给模型自由生成；
9. 不信任客户端传入的 `user_id` 作为授权依据；
10. 不在日志中保存完整 FIT 原始数据、GPS 轨迹或未经脱敏的健康/训练文本。

---

## 4. 设计原则

### 4.1 数值计算确定性

所有运动指标必须由后端确定性代码计算，包括：

- 时长；
- 距离；
- 爬升；
- 平均功率；
- 最大功率；
- 平均心率；
- 最大心率；
- 踏频；
- 功率区间分布；
- 心率区间分布；
- 训练负荷；
- 疲劳趋势；
- 间歇识别。

LLM 不允许凭空生成数值。

---

### 4.2 Agent 只做编排和解释

Eino Agent 的职责是：

- 理解用户意图；
- 选择合适工具；
- 调用后端工具；
- 汇总工具结果；
- 生成解释；
- 生成训练建议；
- 输出结构化训练计划草案。

业务计算逻辑不放进 Prompt，也不依赖模型自由发挥。

---

### 4.3 训练计划必须校验

LLM 生成的训练计划草案必须经过规则引擎校验，包括：

- 周训练时长是否超出用户可用时间；
- 高强度训练是否过多；
- 是否存在连续高强度日；
- 是否安排恢复周；
- 周负荷增长是否过快；
- 长距离训练增长是否合理；
- 是否符合用户当前能力；
- 是否考虑伤病、疲劳和恢复状态。

---

### 4.4 Web 与 CLI 共用后端

Web 和 CLI 都只是入口层，不实现核心业务逻辑。

```text
Web UI  -> Backend API -> Agent Service -> Domain Services
CLI     -> Backend API -> Agent Service -> Domain Services
```

---

### 4.5 身份、权限与数据隔离

骑行数据包含 GPS 轨迹、健康指标和训练状态，必须按隐私数据处理：

- `user_id` 只能从认证上下文派生，不能由 Web、CLI、Agent 输入或 Tool 参数直接指定；
- 所有 `file_id`、`activity_id`、`plan_id` 查询都必须在领域服务或 repository 层校验归属用户；
- Agent Tool 只能看到当前请求上下文允许访问的数据，不能绕过后端授权边界；
- Agent run 日志和 Tool call 日志默认脱敏，避免记录完整轨迹、健康描述、伤病详情和大段模型上下文；
- 对象存储中的 FIT 文件必须使用用户隔离的 object key 命名，并通过后端签名/代理访问，不能暴露裸存储路径。

---

## 5. 总体架构

```mermaid
flowchart TD
    A[Web UI] --> C[Backend API]
    B[CLI] --> C[Backend API]

    C --> D[Agent Service]

    D --> E[Eino ADK / Runner]
    E --> F[ChatModelAgent]
    F --> G[ToolsNode]

    F --> H[LLM Provider Adapter]
    H --> H1[OpenAI]
    H --> H2[DeepSeek]

    G --> I[Activity Tools]
    G --> J[Training Tools]
    G --> K[Profile Tools]
    G --> L[Plan Tools]

    I --> M[Domain Services]
    J --> M
    K --> M
    L --> M

    M --> N[FIT Parser]
    M --> O[Metrics Engine]
    M --> P[Training Load Engine]
    M --> Q[Plan Engine]
    M --> R[Plan Validator]

    M --> S[(PostgreSQL)]
    M --> T[(Object Storage)]
    M --> U[(Optional TimescaleDB)]
```

---

## 6. 分层设计

### 6.1 接入层

负责暴露 Web API 和 CLI 能力。

#### Web API

主要职责：

- 文件上传；
- 用户档案管理；
- 活动列表；
- 活动分析；
- Agent 问答；
- 训练计划查看；
- 训练反馈提交。

#### CLI

CLI 仅作为 API client，不直接实现业务逻辑。

示例命令：

```bash
cycling-agent upload ./ride.fit

cycling-agent analyze --activity latest

cycling-agent status --last 6w

cycling-agent ask "最近两周训练是不是太猛了？"

cycling-agent plan \
  --goal ftp \
  --weeks 8 \
  --hours-per-week 7 \
  --days tue,thu,sat,sun
```

---

### 6.2 Agent 层

Agent 层基于 CloudWeGo Eino 实现。

Eino 提供 ChatModelAgent、ToolsNode、Graph、Workflow、Callback、Interrupt / Checkpoint、ADK 等能力，适合用来实现工具型 Agent、固定流程编排和可观测的 Agent 执行链路。

Agent 层职责：

1. 接收用户自然语言请求；
2. 判断意图；
3. 构建上下文；
4. 调用后端工具；
5. 汇总工具返回；
6. 输出自然语言解释；
7. 在需要时生成结构化计划草案；
8. 触发计划校验工具；
9. 返回最终结果。

---

### 6.3 工具层

工具层将领域服务包装成 Eino Tool。

工具层只做薄封装：

```text
Eino Tool
  -> 参数校验
  -> 调用 Domain Service
  -> 返回结构化 JSON
```

不允许在 Tool 中写复杂业务逻辑。

---

### 6.4 领域服务层

领域服务层负责核心业务逻辑，包括：

- FIT 文件解析；
- 活动指标计算；
- 训练负荷计算；
- 训练状态判断；
- 间歇识别；
- 训练计划生成；
- 训练计划校验。

---

### 6.5 存储层

存储层负责：

- 原始 FIT 文件保存；
- 活动概要保存；
- 时序数据保存；
- 用户档案保存；
- 训练计划保存；
- Agent run 日志保存；
- 工具调用日志保存。

---

## 7. Eino Agent 设计

### 7.1 Agent 形态

第一阶段采用：

```text
ChatModelAgent + ToolsNode
```

适合处理：

- 单次骑行分析；
- 基础训练建议；
- 用户自然语言问答。

第一阶段不处理近期训练状态分析和训练计划生成。相关能力需要等用户档案、训练负荷算法、计划校验和安全降级闭环完成后再注册到 Agent。

Eino 官方示例中展示了通过 `ChatModelAgent` 配置 `ChatModel` 和工具，并由 `Runner` 驱动执行的方式。

---

### 7.2 后续复杂流程

当训练计划生成逻辑复杂后，升级为：

```text
Workflow / Graph + ChatModel + Tools + Validator
```

例如生成 8 周训练计划时，不建议让 ReAct Agent 完全自由发挥，而应使用固定流程：

```mermaid
flowchart TD
    A[接收目标] --> B[读取用户档案]
    B --> C[读取最近训练历史]
    C --> D[计算训练状态]
    D --> E[判断目标可行性]
    E --> F[生成训练计划草案]
    F --> G[规则校验]
    G --> H{校验通过?}
    H -- 否 --> I[修订训练计划]
    I --> G
    H -- 是 --> J[LLM 生成解释]
    J --> K[返回用户]
```

---

### 7.3 不建议第一版使用 Plan-Execute 作为主流程

Plan-Execute 适合复杂、多步骤、动态重规划任务。

但本项目早期的主要任务具有明确业务路径：

```text
上传文件 -> 解析 -> 计算指标 -> 分析 -> 输出建议
```

因此第一版应优先保证：

- 可复现；
- 可测试；
- 可观测；
- 可校验；
- 可回归。

Plan-Execute 可以在后续用于：

- 多方案训练计划比较；
- 用户目标不明确时自动拆解；
- 长周期计划重排；
- 多 Agent 协同。

---

## 8. Agent 工具设计

### 8.1 工具列表

| 工具名 | 职责 | 阶段 |
|---|---|---|
| `parse_fit_file` | 解析 FIT 文件，生成活动记录 | Phase 1 |
| `get_activity_metrics` | 获取单次活动核心指标 | Phase 1 |
| `analyze_activity` | 生成结构化活动分析 | Phase 1 |
| `detect_intervals` | 自动识别训练间歇 | Phase 2 |
| `get_athlete_profile` | 获取用户骑行档案 | Phase 2 |
| `update_athlete_profile` | 更新用户骑行档案 | Phase 2 |
| `get_recent_training_status` | 获取近期训练状态 | Phase 2 |
| `generate_training_plan` | 生成训练计划草案 | Phase 3 |
| `validate_training_plan` | 校验训练计划 | Phase 3 |
| `revise_training_plan` | 根据反馈修订训练计划 | Phase 3 |
| `record_subjective_feedback` | 记录主观疲劳、睡眠、酸痛等反馈 | Phase 2 |

MVP Runner 只注册 Phase 1 工具。后续阶段的工具可以先保留在设计文档中，但实现时必须通过显式配置或版本开关注册，避免模型在第一版误调用未完成能力。

所有工具调用都继承当前请求的认证上下文。Tool 参数中不得出现 `user_id`；`file_id`、`activity_id`、`plan_id` 必须在领域服务层校验属于当前用户。

### 8.1.1 Tool 错误契约

所有 Tool 必须返回统一错误结构，Agent 只能基于该结构做降级和用户提示：

```json
{
  "error": {
    "code": "FIT_PARSE_TIMEOUT",
    "message": "failed to parse FIT file within timeout",
    "user_message": "文件解析超时，请稍后重试或上传较小的 FIT 文件。",
    "retriable": true,
    "severity": "warning"
  }
}
```

约束：

- `code` 使用稳定枚举，供 Agent、API 和测试断言；
- `message` 面向服务端排障，不能包含敏感数据；
- `user_message` 面向用户，可直接展示或由 LLM 改写；
- `retriable` 决定 CLI / Web 是否可以自动重试；
- `severity` 至少包含 `info`、`warning`、`error`、`critical`。

---

### 8.2 `parse_fit_file`

#### 输入

```json
{
  "file_id": "file_123"
}
```

#### 输出

```json
{
  "activity_id": "act_123",
  "parsed": true,
  "sport": "cycling",
  "start_time": "2026-06-09T07:30:00+08:00",
  "data_quality": {
    "has_power": true,
    "has_heart_rate": true,
    "has_cadence": true,
    "has_gps": true,
    "missing_streams": [],
    "quality_score": 0.96
  }
}
```

---

### 8.3 `get_activity_metrics`

#### 输入

```json
{
  "activity_id": "act_123"
}
```

#### 输出

```json
{
  "activity_id": "act_123",
  "summary": {
    "duration_sec": 7230,
    "moving_time_sec": 7020,
    "distance_m": 68200,
    "elevation_gain_m": 530,
    "avg_speed_kph": 34.9,
    "max_speed_kph": 61.4,
    "avg_power_w": 186,
    "max_power_w": 812,
    "normalized_power_w": 214,
    "avg_hr_bpm": 148,
    "max_hr_bpm": 181,
    "avg_cadence_rpm": 86
  },
  "zone_distribution": {
    "power": {
      "z1_sec": 1800,
      "z2_sec": 2700,
      "z3_sec": 1200,
      "z4_sec": 900,
      "z5_sec": 420,
      "z6_sec": 0,
      "z7_sec": 0
    },
    "heart_rate": {
      "z1_sec": 1200,
      "z2_sec": 2600,
      "z3_sec": 1800,
      "z4_sec": 1100,
      "z5_sec": 320
    }
  },
  "data_quality": {
    "has_power": true,
    "has_heart_rate": true,
    "has_cadence": true,
    "has_gps": true,
    "quality_score": 0.96
  }
}
```

---

### 8.4 `get_recent_training_status`

#### 输入

```json
{
  "range_weeks": 6
}
```

#### 输出

```json
{
  "range_weeks": 6,
  "weekly_summary": [
    {
      "week": "2026-W19",
      "rides": 4,
      "duration_min": 430,
      "distance_km": 185,
      "training_load": 420,
      "high_intensity_minutes": 38
    }
  ],
  "status": {
    "acute_load": 510,
    "chronic_load": 430,
    "freshness": -80,
    "ramp_rate": 0.18,
    "consistency_score": 0.74,
    "fatigue_risk": "moderate"
  },
  "interpretation_flags": [
    "recent_load_increasing",
    "high_intensity_within_limit",
    "recovery_week_not_found_in_last_4_weeks"
  ]
}
```

---

### 8.5 `generate_training_plan`

#### 输入

```json
{
  "goal": {
    "type": "ftp",
    "target": "increase_ftp",
    "weeks": 8
  },
  "constraints": {
    "hours_per_week": 7,
    "training_days": ["tue", "thu", "sat", "sun"],
    "long_ride_day": "sat",
    "indoor_trainer_available": true
  }
}
```

#### 输出

```json
{
  "plan_id": "plan_123",
  "status": "draft",
  "goal": {
    "type": "ftp",
    "weeks": 8
  },
  "weeks": [
    {
      "week_index": 1,
      "focus": "baseline_and_aerobic_foundation",
      "target_duration_min": 390,
      "workouts": [
        {
          "day": "tue",
          "type": "sweet_spot",
          "duration_min": 75,
          "description": "3x10min @ 88-92% FTP, 5min recovery",
          "intensity": "moderate"
        }
      ]
    }
  ]
}
```

---

### 8.6 `validate_training_plan`

#### 输入

```json
{
  "plan_id": "plan_123"
}
```

#### 输出

```json
{
  "plan_id": "plan_123",
  "valid": false,
  "risk_level": "moderate",
  "violations": [
    {
      "code": "CONSECUTIVE_HARD_DAYS",
      "message": "Week 3 has threshold and VO2max sessions on consecutive days."
    }
  ],
  "recommendations": [
    {
      "action": "move_workout",
      "from": "week_3_wednesday",
      "to": "week_3_thursday"
    }
  ]
}
```

---

## 9. Agent Prompt 约束

### 9.1 System Prompt 原则

Agent 的系统提示词必须包含以下约束：

```text
你是一个骑行训练分析 Agent。

你必须基于工具返回的结构化数据进行分析。
你不能凭空生成运动指标、训练负荷、FTP、心率区间或恢复状态。
如果数据缺失，必须明确说明缺失项和分析置信度。
训练建议必须考虑用户当前状态、目标、可训练时间、历史训练负荷和安全边界。
你不能提供医学诊断。
如果用户报告胸痛、晕厥、异常心率、持续疲劳或伤病，应建议停止高强度训练并寻求专业帮助。
生成训练计划后，必须调用 validate_training_plan 工具。
只有校验通过的训练计划才能作为最终计划展示。
如果校验未通过，必须根据 validator 结果修订计划。
```

---

### 9.2 输出风格

输出应包含：

1. 结论；
2. 数据依据；
3. 关键风险；
4. 下一步建议；
5. 假设条件；
6. 数据缺失说明。

示例结构：

```markdown
## 结论

## 数据依据

## 本次骑行分析

## 训练状态判断

## 风险与限制

## 下一步建议
```

---

## 10. 领域模型设计

### 10.1 User

```go
type User struct {
    ID        string
    Email     string
    CreatedAt time.Time
    UpdatedAt time.Time
}
```

---

### 10.2 AthleteProfile

```go
type AthleteProfile struct {
    ID        string
    UserID    string

    BirthDate *time.Time
    WeightKg  float64
    HeightCm  *float64

    RidingYears int
    Level       AthleteLevel

    FTPWatts       *int
    FTPTestDate    *time.Time
    MaxHeartRate   *int
    ThresholdHR    *int
    RestingHR      *int

    DaysPerWeek    int
    HoursPerWeek   float64
    LongRideDay    string
    PreferredDays  []string

    IndoorTrainerAvailable bool

    InjuryNotes    *string
    Constraints    []string

    CreatedAt time.Time
    UpdatedAt time.Time
}
```

年龄不作为长期持久化字段，运行时由 `birth_date` 按请求时间计算。这样可以避免用户档案长期保存后年龄变旧，并让最大心率、训练分层等依赖年龄的推导逻辑保持一致。

---

### 10.3 Activity

```go
type Activity struct {
    ID        string
    UserID    string
    FileID    string

    Sport     string
    Source    string

    StartTime time.Time
    EndTime   time.Time

    DurationSec    int
    MovingTimeSec  int
    DistanceM      float64
    ElevationGainM float64

    CreatedAt time.Time
    UpdatedAt time.Time
}
```

---

### 10.4 ActivityStream

```go
type ActivityStreamPoint struct {
    ActivityID string
    Timestamp  time.Time

    PowerW      *int
    HeartRate   *int
    CadenceRPM  *int
    SpeedMPS    *float64
    AltitudeM   *float64
    Latitude    *float64
    Longitude   *float64
    Temperature *float64
}
```

---

### 10.5 ActivityMetrics

```go
type ActivityMetrics struct {
    ActivityID string
    MetricsVersion string

    AvgPowerW        *float64
    MaxPowerW        *int
    NormalizedPowerW *float64

    AvgHeartRateBPM *float64
    MaxHeartRateBPM *int

    AvgCadenceRPM *float64

    AvgSpeedKPH *float64
    MaxSpeedKPH *float64

    TrainingLoad *float64
    Intensity    *float64

    PowerZoneDistribution map[string]int
    HRZoneDistribution    map[string]int

    DataQuality DataQuality
}
```

---

### 10.6 DataQuality

```go
type DataQuality struct {
    HasPower     bool
    HasHeartRate bool
    HasCadence   bool
    HasGPS       bool
    HasAltitude  bool

    MissingStreams []string

    GPSQuality       string
    PowerDataQuality string
    HeartRateQuality string

    QualityScore    float64
    ConfidenceLevel string
    Notes           []string
}
```

`DataQuality` 是工具输出、`ActivityMetrics` 和数据库 `data_quality` JSONB 的统一契约，不允许每个工具自由拼 JSON 字段。

---

### 10.7 TrainingPlan

```go
type TrainingPlan struct {
    ID      string
    UserID  string

    GoalType string
    Weeks    int
    Status   PlanStatus

    StartDate time.Time
    EndDate   time.Time

    WeeklyPlans []TrainingWeek

    ValidationResult *PlanValidationResult

    CreatedAt time.Time
    UpdatedAt time.Time
}
```

---

### 10.8 TrainingWeek

```go
type TrainingWeek struct {
    WeekIndex         int
    Focus             string
    TargetDurationMin int
    TargetLoad        *float64
    Workouts          []Workout
}
```

---

### 10.9 Workout

```go
type Workout struct {
    ID          string
    Day         string
    Type        string
    DurationMin int
    Intensity   string

    WarmupMin   int
    MainSet     []WorkoutBlock
    CooldownMin int

    Notes       string
    Fallback    string
}
```

---

### 10.10 WorkoutBlock

```go
type WorkoutBlock struct {
    Repeat      int
    Work        string
    Recovery    string
    TargetZone  string
    TargetPower string
    TargetHR    string
    RPE         string
}
```

---

## 11. 数据存储设计

### 11.1 PostgreSQL 表

#### `users`

```sql
CREATE TABLE users (
    id TEXT PRIMARY KEY,
    email TEXT UNIQUE,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL
);
```

---

#### `athlete_profiles`

```sql
CREATE TABLE athlete_profiles (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL REFERENCES users(id),
    birth_date DATE,
    weight_kg NUMERIC,
    height_cm NUMERIC,
    riding_years INT,
    level TEXT,
    ftp_watts INT,
    ftp_test_date DATE,
    max_heart_rate INT,
    threshold_hr INT,
    resting_hr INT,
    days_per_week INT,
    hours_per_week NUMERIC,
    long_ride_day TEXT,
    preferred_days JSONB,
    indoor_trainer_available BOOLEAN,
    injury_notes TEXT,
    constraints JSONB,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL
);
```

年龄由 `birth_date` 在运行时计算，不在表中保存 `age`，避免档案长期存在后年龄字段过期。

---

#### `activity_files`

```sql
CREATE TABLE activity_files (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL REFERENCES users(id),
    object_key TEXT NOT NULL,
    file_name TEXT NOT NULL,
    file_type TEXT NOT NULL,
    file_size BIGINT NOT NULL,
    checksum TEXT NOT NULL,
    uploaded_at TIMESTAMPTZ NOT NULL
);
```

```sql
CREATE UNIQUE INDEX activity_files_user_checksum_idx
    ON activity_files(user_id, checksum);
```

---

#### `activities`

```sql
CREATE TABLE activities (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL REFERENCES users(id),
    file_id TEXT NOT NULL REFERENCES activity_files(id),
    sport TEXT NOT NULL,
    source TEXT,
    start_time TIMESTAMPTZ,
    end_time TIMESTAMPTZ,
    duration_sec INT,
    moving_time_sec INT,
    distance_m NUMERIC,
    elevation_gain_m NUMERIC,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL
);
```

---

#### `activity_streams`

```sql
CREATE TABLE activity_streams (
    activity_id TEXT NOT NULL REFERENCES activities(id),
    ts TIMESTAMPTZ NOT NULL,
    power_w INT,
    heart_rate_bpm INT,
    cadence_rpm INT,
    speed_mps NUMERIC,
    altitude_m NUMERIC,
    latitude NUMERIC,
    longitude NUMERIC,
    temperature_c NUMERIC,
    PRIMARY KEY (activity_id, ts)
);
```

Phase 1 以普通 PostgreSQL 表支持单活动查询，主查询模式是 `activity_id + ts` 范围扫描，`PRIMARY KEY (activity_id, ts)` 足够支撑 MVP。Phase 2 如果接入多活动窗口分析、跨用户趋势或大批量回放，再评估按时间分区或 TimescaleDB hypertable；届时需要保持与当前 `(activity_id, ts)` 访问模式兼容。

---

#### `activity_metrics`

```sql
CREATE TABLE activity_metrics (
    activity_id TEXT PRIMARY KEY REFERENCES activities(id),
    metrics_version TEXT NOT NULL,
    avg_power_w NUMERIC,
    max_power_w INT,
    normalized_power_w NUMERIC,
    avg_hr_bpm NUMERIC,
    max_hr_bpm INT,
    avg_cadence_rpm NUMERIC,
    avg_speed_kph NUMERIC,
    max_speed_kph NUMERIC,
    training_load NUMERIC,
    intensity NUMERIC,
    power_zone_distribution JSONB,
    hr_zone_distribution JSONB,
    data_quality JSONB,
    calculated_at TIMESTAMPTZ NOT NULL
);
```

---

#### `training_plans`

```sql
CREATE TABLE training_plans (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL REFERENCES users(id),
    goal_type TEXT NOT NULL,
    weeks INT NOT NULL,
    status TEXT NOT NULL,
    start_date DATE,
    end_date DATE,
    plan_json JSONB NOT NULL,
    validation_result JSONB,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL
);
```

---

#### `agent_runs`

```sql
CREATE TABLE agent_runs (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL REFERENCES users(id),
    sanitized_input TEXT NOT NULL,
    sanitized_output TEXT,
    status TEXT NOT NULL,
    model_provider TEXT,
    model_name TEXT,
    token_usage JSONB,
    started_at TIMESTAMPTZ NOT NULL,
    finished_at TIMESTAMPTZ
);
```

---

#### `agent_tool_calls`

```sql
CREATE TABLE agent_tool_calls (
    id TEXT PRIMARY KEY,
    run_id TEXT NOT NULL REFERENCES agent_runs(id),
    tool_name TEXT NOT NULL,
    sanitized_input_json JSONB,
    sanitized_output_json JSONB,
    status TEXT NOT NULL,
    error_message TEXT,
    started_at TIMESTAMPTZ NOT NULL,
    finished_at TIMESTAMPTZ
);
```

---

## 12. 后端代码结构

建议目录结构：

```text
cmd/
  cycling-agent-api/
    main.go
  cycling-agent-cli/
    main.go

internal/
  app/
    api/
      router.go
      handlers/
      middleware/
    cli/
    config/

  agent/
    eino/
      builder.go
      runner.go
      prompts.go
      middleware.go
      callbacks.go
    tools/
      activity_tools.go
      training_tools.go
      profile_tools.go
      plan_tools.go
    model/
      factory.go
      openai.go
      deepseek.go

  domain/
    activity/
      entity.go
      repository.go
      service.go
    athlete/
      profile.go
      repository.go
      service.go
    metrics/
      power.go
      heartrate.go
      cadence.go
      speed.go
      zones.go
      load.go
      intervals.go
    training/
      plan.go
      planner.go
      validator.go
      templates.go
      adjustment.go

  ingestion/
    fit/
      parser.go
      normalizer.go
      validator.go

  storage/
    postgres/
      db.go
      activity_repository.go
      profile_repository.go
      plan_repository.go
    objectstore/
      client.go

  observability/
    logging.go
    tracing.go
    metrics.go

  safety/
    policy.go
    validator.go

pkg/
  api/
    client.go
  types/
```

---

## 13. LLM Provider 抽象

### 13.1 接口设计

```go
type LLMProvider interface {
    Name() string
    NewChatModel(ctx context.Context, cfg LLMConfig) (ChatModel, error)
    SupportsToolCalling() bool
    SupportsStreaming() bool
    SupportsStructuredOutput() bool
}
```

---

### 13.2 配置示例

```yaml
llm:
  default_provider: openai

  providers:
    openai:
      enabled: true
      model: ${OPENAI_MODEL}
      api_key_env: OPENAI_API_KEY
      base_url: https://api.openai.com/v1
      timeout_sec: 60
      supports:
        tool_calling: true
        streaming: true
        structured_output: true

    deepseek:
      enabled: true
      model: deepseek-chat
      api_key_env: DEEPSEEK_API_KEY
      base_url: https://api.deepseek.com
      timeout_sec: 60
      supports:
        tool_calling: true
        streaming: true
        structured_output: partial
```

---

### 13.3 Provider 策略

优先级建议：

```text
默认模型:
  由部署配置指定，必须先通过工具调用、JSON 输出和安全 gate 兼容性测试

成本敏感 / 中文解释:
  DeepSeek

复杂推理 / 训练计划比较:
  根据实际压测结果选择 OpenAI 或 DeepSeek Reasoner 类模型

工具调用强依赖场景:
  优先使用兼容性测试中工具调用稳定性更高的模型
```

DeepSeek 与 OpenAI 在工具调用、JSON 输出、流式响应、reasoning content 等细节上可能存在差异，因此需要为每个 Provider 建立兼容性测试集。

不要在设计文档中把具体模型名固化为长期默认值。模型选择属于部署配置，应以兼容性测试、成本、延迟和工具调用稳定性为准。

---

## 14. Eino 初始化示意

> 下面是结构示意，不作为最终可编译代码。
> Eino ADK 的具体字段名、middleware / callback 接入点以当前依赖版本为准；实现时需要用最小 PoC 编译验证，而不是照抄本文示意结构。

```go
func NewCyclingAgentRunner(
    ctx context.Context,
    cfg Config,
    deps Dependencies,
) (*adk.Runner, error) {
    chatModel, err := NewChatModel(ctx, cfg.LLM)
    if err != nil {
        return nil, err
    }

    // MVP only registers Phase 1 tools. Later phase tools must be enabled
    // explicitly after their domain services, safety gates, and validators exist.
    tools := []tool.BaseTool{
        NewParseFITFileTool(deps.ActivityService),
        NewGetActivityMetricsTool(deps.MetricsService),
        NewAnalyzeActivityTool(deps.AnalysisService),
    }

    agent, err := adk.NewChatModelAgent(ctx, &adk.ChatModelAgentConfig{
        Name:        "cycling_coach_agent",
        Description: "Analyze cycling activities and provide training guidance.",
        Instruction: CyclingCoachSystemPrompt,
        Model:       chatModel,
        ToolsConfig: adk.ToolsConfig{
            ToolsNodeConfig: compose.ToolsNodeConfig{
                Tools: tools,
            },
        },
        MaxIterations: 8,
        Handlers: []adk.ChatModelAgentMiddleware{
            NewAuditMiddleware(deps.AuditLogger),
            NewSafetyMiddleware(),
            NewToolPermissionMiddleware(),
        },
    })
    if err != nil {
        return nil, err
    }

    runner := adk.NewRunner(ctx, adk.RunnerConfig{
        Agent: agent,
    })

    return runner, nil
}
```

---

## 15. API 设计

### 15.0 通用 API 约束

所有 API 默认要求认证。后端从 session、token 或 CLI credential 中解析当前用户，并把用户身份写入请求上下文；请求体和 query string 中的 `user_id` 只能作为调试字段出现在受控内部环境，不能作为生产授权依据。

资源访问规则：

- 上传文件时，`file_id` 绑定当前用户；
- 解析文件、读取活动指标、读取训练状态和管理训练计划时，服务端必须校验资源归属；
- CLI 与 Web 使用同一套 API，但 CLI 不获得额外越权能力；
- Agent API 只接收用户意图和上下文资源 ID，不接收用户身份。

MVP 只暴露 15.1 到 15.4 中与单次 FIT 活动分析相关的接口。15.5 到 15.7 属于后续阶段接口设计，不能在 Phase 1 产品面开放。

运行保护：

- 每个用户限制并发 Agent run 数量；
- 上传、解析和 Agent query 都需要 per-user rate limit；
- LLM 调用设置 token 预算、超时和最大工具调用轮次；
- 超出预算或限流时返回统一错误契约，不进入模型重试循环。

---

### 15.1 上传 FIT 文件

```http
POST /api/files/fit
Content-Type: multipart/form-data
Authorization: Bearer <token>
```

#### 响应

```json
{
  "file_id": "file_123",
  "status": "uploaded"
}
```

上传安全约束：

- 限制文件大小，Phase 1 默认只接受单个 FIT 文件；
- 校验 MIME、扩展名和 FIT magic/header，不信任客户端声明；
- 计算 checksum，用于重复上传检测和排障；
- 解析在受控超时内执行，并使用 panic recovery 防止恶意或损坏 FIT 文件打垮进程；
- 对象存储路径不返回给客户端。

幂等策略：

- 同一用户上传相同 checksum 的文件时，默认复用已有 `activity_file`，避免重复保存原始文件；
- 是否复用已有 `activity` 由解析状态决定：已成功解析则返回既有 `activity_id`，解析失败或算法版本变更时允许重新解析；
- 不同用户上传相同 checksum 时不能共享权限边界，只能共享底层对象存储去重能力。

---

### 15.2 解析 FIT 文件

```http
POST /api/activities/parse
Content-Type: application/json
Authorization: Bearer <token>
```

#### 请求

```json
{
  "file_id": "file_123"
}
```

#### 响应

```json
{
  "activity_id": "act_123",
  "status": "parsed"
}
```

---

### 15.3 获取活动指标

```http
GET /api/activities/{activity_id}/metrics
Authorization: Bearer <token>
```

#### 响应

```json
{
  "activity_id": "act_123",
  "summary": {},
  "zone_distribution": {},
  "data_quality": {}
}
```

---

### 15.4 Agent 问答

```http
POST /api/agent/query
Content-Type: application/json
Authorization: Bearer <token>
```

#### 请求

```json
{
  "message": "分析这次骑行的强度分布，并给出下次训练建议",
  "context": {
    "activity_id": "act_123"
  },
  "stream": true
}
```

#### 响应

非流式：

```json
{
  "run_id": "run_123",
  "answer": "..."
}
```

流式：

```text
text/event-stream
```

---

### 15.5 获取近期训练状态

```http
GET /api/training/status?range_weeks=6
Authorization: Bearer <token>
```

---

### 15.6 生成训练计划

```http
POST /api/training/plans
Content-Type: application/json
Authorization: Bearer <token>
```

#### 请求

```json
{
  "goal": {
    "type": "ftp",
    "weeks": 8
  },
  "constraints": {
    "hours_per_week": 7,
    "training_days": ["tue", "thu", "sat", "sun"],
    "long_ride_day": "sat"
  }
}
```

#### 响应

训练计划生成接口必须在服务端完成规则校验后再返回。未通过校验的计划只能以 `draft` 或 `revision_required` 状态返回，前端不能展示为最终计划。

```json
{
  "plan_id": "plan_123",
  "status": "validated",
  "validation_result": {
    "valid": true,
    "risk_level": "low",
    "violations": []
  }
}
```

---

### 15.7 校验训练计划

```http
POST /api/training/plans/{plan_id}/validate
Authorization: Bearer <token>
```

该接口主要用于后台重校验、调试或计划调整后复核。产品展示侧不得绕过 `POST /api/training/plans` 的生成-校验闭环，直接展示未经校验的计划草案。

---

## 16. 训练指标设计

### 16.0 指标契约原则

所有数值指标必须有版本化计算契约。每个指标在实现前都要明确：

- 输入数据源：FIT 字段、归一化后的 stream 字段或用户档案字段；
- 采样规则：是否按时间加权、是否只统计 moving samples、是否过滤异常值；
- 缺失处理：数据覆盖率不足时返回 `null`，并在 `data_quality` 中说明原因；
- 单位和舍入：API 输出统一单位，浮点数只在输出层舍入，内部计算保留原始精度；
- 算法版本：写入 `metrics_version`，用于后续算法升级和历史结果复算；
- golden dataset：每个算法版本必须绑定固定 FIT 样本和 expected JSON。

Phase 1 只要求支持单次活动分析所需指标，长期负荷、疲劳趋势、间歇识别等指标推迟到 Phase 2。

`training_load` 在本方案中是产品自有的中性训练负荷指标，不声明等同任何商业平台术语。当前公式借鉴常见训练负荷形态：当用户以 `intensity = 1.0` 持续骑行 1 小时时，负荷为 100。产品文案应称为“训练负荷”或“load”，不要称为 TSS。

`intensity` 统一表示 `normalized_power_like / ftp_watts`。文档和代码中不再另设 `intensity_factor_like` 名称，避免同一概念两个名字。

Phase 1 指标契约：

| 指标 | 输入 | 确定性规则 | 缺失/降级 |
|---|---|---|---|
| `duration_sec` | FIT activity/session 时间 | `end_time - start_time`，优先使用 FIT session 时间 | 无 session 时间则解析失败 |
| `moving_time_sec` | FIT timer/moving 字段、速度流 | 优先使用 FIT moving/timer 信息；否则统计 `speed_mps > 0.5` 的采样区间 | 无速度且无 timer 时返回 `null` |
| `distance_m` | FIT distance、GPS | 优先使用 FIT 累计距离；无距离字段时用 GPS 点计算并过滤异常跳点 | GPS 覆盖不足返回 `null` |
| `elevation_gain_m` | altitude stream | 对海拔流做固定窗口平滑后累加正向爬升，窗口和最小爬升阈值写入算法版本 | 无 altitude 返回 `null` |
| `avg_power_w` | power stream | 对有效 moving samples 做时间加权平均，过滤 `< 0` 或异常高值 | power 覆盖率不足返回 `null` |
| `max_power_w` | power stream | 有效样本最大值，输出 whole-watt `INT` | power 缺失返回 `null` |
| `normalized_power_like` | power stream | 先按秒级时间轴归一化 power stream，再用 30 秒 trailing rolling average；对 rolling average 做四次方均值后开四次方；coasting 的 `0W` 样本计入，暂停或无效缺失样本不补值 | power 覆盖率不足返回 `null` |
| `intensity` | `normalized_power_like`、FTP | `normalized_power_like / ftp_watts` | FTP 缺失返回 `null` |
| `training_load` | moving time、intensity | `moving_time_hours * intensity^2 * 100`，属于本产品中性训练负荷指标 | FTP 或 power 缺失返回 `null` |
| `power_zone_distribution` | power stream、FTP zones | 按 FTP 区间统计每个采样区间秒数 | FTP 缺失返回空分布并降置信度 |
| `hr_zone_distribution` | heart rate stream、HR zones | 按心率区间统计每个采样区间秒数 | HR 区间缺失返回空分布并降置信度 |

---

### 16.1 单次活动基础指标

```text
duration
moving_time
distance
elevation_gain
avg_speed
max_speed
avg_power
max_power
avg_heart_rate
max_heart_rate
avg_cadence
calories_estimate
```

---

### 16.2 单次活动训练指标

```text
normalized_power_like
intensity
training_load
power_zone_distribution
hr_zone_distribution
aerobic_decoupling
coasting_ratio
surge_count
climbing_power
```

说明：

第一阶段可以使用中性命名，例如：

```text
training_load
intensity
fitness_load
fatigue_load
freshness
```

不要在产品层过早绑定商业平台术语。

---

### 16.3 长期状态指标

```text
weekly_volume
weekly_load
acute_load
chronic_load
freshness
ramp_rate
monotony
strain
consistency_score
fatigue_risk
```

---

### 16.4 数据质量指标

数据质量输出必须遵循 `DataQuality` 结构体定义，数据库以 JSONB 保存同一结构。下面示例只展示序列化后的 JSON 形态。

```json
{
  "has_power": true,
  "has_heart_rate": true,
  "has_cadence": true,
  "has_gps": true,
  "has_altitude": true,
  "missing_streams": [],
  "gps_quality": "good",
  "power_data_quality": "good",
  "heart_rate_quality": "normal",
  "quality_score": 0.96,
  "confidence_level": "high"
}
```

---

## 17. 训练计划设计

### 17.1 计划生成分层

训练计划按四层生成：

```text
周期目标
  -> 周目标
    -> 单次训练
      -> 训练块
```

---

### 17.2 周期目标示例

8 周 FTP 提升计划：

```text
Week 1: 建立基线，低强度有氧 + 轻 Sweet Spot
Week 2: 增加总量，加入阈值刺激
Week 3: 训练负荷上升，加入 VO2max
Week 4: 恢复周，降低总量
Week 5: Build，提升专项强度
Week 6: 高质量间歇周
Week 7: 巩固与测试前准备
Week 8: 减量 + FTP 测试
```

---

### 17.3 单次训练示例

```json
{
  "type": "vo2max_intervals",
  "duration_min": 75,
  "warmup_min": 15,
  "main_set": [
    {
      "repeat": 5,
      "work": "4min @ 110-120% FTP",
      "recovery": "4min easy",
      "target_zone": "Z5",
      "rpe": "8-9"
    }
  ],
  "cooldown_min": 10,
  "fallback": "如果疲劳明显或心率异常偏高，改为 Z2 45min",
  "notes": "重点是保持每组输出稳定，不要第一组冲太高。"
}
```

---

### 17.4 计划校验规则

```text
Rule 1: weekly_duration <= user.available_hours
Rule 2: hard_days_per_week <= max_hard_days
Rule 3: no_consecutive_hard_days
Rule 4: recovery_week_every_3_to_4_weeks
Rule 5: weekly_load_ramp_rate <= threshold
Rule 6: long_ride_growth_rate <= threshold
Rule 7: beginner_plan_intensity_limit
Rule 8: injury_or_fatigue_requires_downgrade
Rule 9: taper_before_target_event
Rule 10: plan_must_have_fallback_workouts
```

---

### 17.5 计划生成与校验闭环

训练计划不能只依赖 Prompt 约束，必须由服务端强制执行以下流程：

```text
读取认证上下文
  -> 读取用户档案、近期训练状态和约束
  -> 生成计划草案
  -> 执行安全 gate
  -> 执行规则校验
  -> 如未通过，按 validator 建议修订，最多重试 N 次
  -> 仍未通过时降级为保守建议或拒绝生成计划
  -> 只有 validated 状态可展示为最终计划
```

状态定义：

```text
draft:
  已生成但尚未通过 validator，不允许作为最终计划展示

revision_required:
  validator 发现可修订问题，允许自动修订或请求用户补充信息

validated:
  已通过规则校验和安全 gate，可展示为最终计划

rejected:
  风险过高、数据不足或约束冲突，不能生成训练计划
```

规则引擎负责返回机器可读的 violation code、risk level 和 suggested action。LLM 可以解释原因，但不能覆盖 validator 的结论。

---

## 18. 安全策略

### 18.1 明确边界

Agent 不提供医学诊断，不替代医生或教练。

以下情况应触发安全提示：

- 胸痛；
- 晕厥；
- 呼吸异常；
- 异常心率；
- 长期疲劳；
- 伤病；
- 感染或发烧后恢复；
- 运动中明显不适。

---

### 18.2 安全降级

当用户状态异常时，计划应自动降级：

```text
VO2max / Threshold
  -> Sweet Spot
  -> Z2 Endurance
  -> Recovery Ride
  -> Rest
```

---

### 18.3 风险级别

```text
low:
  可正常训练

moderate:
  建议降低强度，观察恢复

high:
  不建议高强度训练

critical:
  建议停止训练并寻求专业帮助
```

---

### 18.4 安全 Gate

安全策略必须作为确定性 gate 接入 Agent 前后，而不是只写在系统提示词中。

#### 输入前 Gate

在调用 LLM 前，后端先检查用户输入、主观反馈和结构化数据：

- 命中胸痛、晕厥、异常心率、明显伤病、发烧后恢复等红旗信号时，直接进入 `high` 或 `critical` 风险分支；
- `critical` 分支不调用训练计划生成工具，只返回固定安全提示；
- `high` 分支禁止 VO2max、Threshold、比赛模拟等高强度计划；
- 数据质量低或关键档案缺失时，限制输出为低风险建议和补充信息请求。

#### 输出后 Gate

LLM 输出返回用户前必须检查：

- 是否包含未经工具返回的数值；
- 是否把 `draft` 计划描述为最终计划；
- 是否给出医学诊断、用药建议或忽略红旗症状；
- 是否违反 validator 的 risk level 和 violation 结论。

命中后应重写为安全模板或返回错误，不应把原始模型输出透传给用户。

---

## 19. 可观测性设计

### 19.1 Agent Run 日志

每次 Agent 执行记录：

```text
run_id
user_id
sanitized_input
sanitized_output
model_provider
model_name
tool_calls
token_usage
latency
status
error
```

---

### 19.2 Tool Call 日志

每次工具调用记录：

```text
tool_name
sanitized_input_json
sanitized_output_json
latency
status
error
```

---

### 19.3 指标监控

```text
agent_request_count
agent_error_count
agent_latency
llm_latency
tool_latency
fit_parse_error_count
plan_validation_fail_count
token_usage
provider_error_rate
```

---

### 19.4 Trace

建议接入 OpenTelemetry：

```text
HTTP Request
  -> Agent Run
    -> LLM Call
    -> Tool Call
      -> Domain Service
        -> DB Query
```

---

### 19.5 日志脱敏与留存

默认只记录排障所需的最小信息：

- `activity_id`、`plan_id`、`run_id` 可以记录；
- FIT 原始文件、完整 stream、GPS 点序列、健康描述、伤病备注不写入普通日志；
- Tool 输入输出超过大小阈值时只记录摘要、字段名、数据质量和 hash；
- PII、token、对象存储路径和外部 provider request body 必须脱敏；
- 日志留存周期应短于业务数据留存周期，并支持按用户删除或匿名化。

---

## 20. 测试策略

### 20.1 单元测试

覆盖：

- FIT parser；
- 指标计算；
- 区间分布；
- 训练负荷；
- 计划校验；
- 工具参数校验；
- Tool 错误契约；
- 上传文件校验和幂等处理；
- API 鉴权、资源归属校验和限流预算。

---

### 20.2 黄金样本测试

准备一批固定 `.fit` 文件作为 golden dataset。

每个文件对应：

```text
expected_duration
expected_distance
expected_avg_power
expected_avg_hr
expected_elevation_gain
expected_zone_distribution
expected_data_quality
expected_metrics_version
expected_training_load
```

要求同一个 FIT 文件多次计算结果一致。

每个 golden case 必须声明：

- 传感器覆盖情况，例如有无 power、HR、GPS、altitude；
- 期望触发的数据质量标记；
- 算法版本；
- checksum 和重复上传期望行为；
- 允许误差范围，避免因为浮点输出格式导致误报。

---

### 20.3 Agent 测试

测试 Agent 是否：

- 正确选择工具；
- 不编造数值；
- 工具失败时能降级；
- 能识别数据缺失；
- 生成计划后调用 validator；
- validator 失败后能修订计划；
- 不把未校验 `draft` 计划描述为最终计划；
- 不在回答中使用工具结果之外的数值；
- 命中安全 gate 时不调用高强度训练计划工具。
- Tool 失败时按统一错误契约输出降级结果；
- 超出 token 预算、超时或限流时不会进入无限重试。

---

### 20.4 Provider 兼容性测试

OpenAI 和 DeepSeek 都需要覆盖：

```text
single_tool_call
multi_tool_call
streaming_response
invalid_tool_arguments
long_context
json_output
plan_generation
tool_failure_recovery
safety_gate_response
tool_result_numeric_grounding
```

---

## 21. 部署设计

### 21.1 服务组成

```text
cycling-agent-api
postgres
object-storage
redis optional
worker optional
```

---

### 21.2 本地开发

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - DEEPSEEK_API_KEY=${DEEPSEEK_API_KEY}

  postgres:
    image: postgres:16
    ports:
      - "5432:5432"

  minio:
    image: minio/minio
    ports:
      - "9000:9000"
```

---

### 21.3 后台任务

FIT 解析和指标计算可以异步化：

```text
Upload FIT
  -> 保存原始文件
  -> 创建 parse job
  -> worker 解析
  -> 写入 activity / streams / metrics
  -> 通知前端
```

第一版也可以同步解析，但需要限制文件大小和超时时间。

---

## 22. MVP 里程碑

### Phase 0：Eino 技术验证

目标：确认 Eino + OpenAI + DeepSeek + Tool Calling 跑通。

交付：

- Eino ChatModelAgent 初始化；
- OpenAI ChatModel 接入；
- DeepSeek ChatModel 接入；
- Mock Tool；
- CLI 问答；
- 简单 HTTP API；
- 可选 SSE 流式输出。

验收：

```text
用户问：“分析我最近一次骑行”
Agent 能调用 mock tool
返回基于 mock 数据的回答
```

---

### Phase 1：FIT 单次分析 MVP

目标：上传 FIT 后生成可信单次活动分析。

交付：

- FIT 上传；
- FIT parser；
- activity 入库；
- activity_stream 入库；
- activity_metrics 计算；
- `get_activity_metrics` tool；
- `analyze_activity` tool；
- CLI analyze；
- Web 基础页面。

验收：

```text
同一个 FIT 文件多次计算结果一致。
LLM 输出中的数值全部来自工具结果。
输出包含数据质量、本次表现、强度分布、问题和下次建议。
```

---

### Phase 2：个人状态分析

目标：让 Agent 能回答“我最近状态怎么样”。

交付：

- AthleteProfile；
- FTP / HR zone 管理；
- 最近 4 / 6 / 12 周训练负荷；
- 疲劳趋势；
- `get_recent_training_status` tool；
- 主观反馈输入。

验收：

```text
Agent 能回答：
- 最近训练量是否涨太快；
- 是否需要恢复；
- 哪几次训练质量最高；
- 当前 FTP 是否可能过期；
- 下周训练应保守还是可以加量。
```

---

### Phase 3：X 周训练计划

目标：生成可执行、可校验、可调整的训练计划。

交付：

- TrainingPlan schema；
- TrainingWeek schema；
- Workout schema；
- `generate_training_plan` tool；
- `validate_training_plan` tool；
- `revise_training_plan` tool；
- 训练计划日历视图；
- 用户反馈后调整计划。

验收：

```text
计划满足：
- 明确周期目标；
- 明确每周目标；
- 明确每次训练内容；
- 不超过用户可训练时间；
- 强度分布合理；
- 有恢复周；
- 有安全降级方案；
- Validator 通过后才能展示最终计划。
```

---

## 23. 主要风险与应对

| 风险 | 影响 | 应对 |
|---|---|---|
| LLM 编造数值 | 建议不可信 | 所有数值来自 Tool，Prompt 明确禁止编造 |
| FIT 数据质量差 | 指标偏差 | 输出 data_quality 和 confidence |
| DeepSeek / OpenAI 工具调用差异 | Agent 不稳定 | Provider 兼容性测试 |
| 训练计划过激 | 用户受伤风险 | Validator + safety policy |
| Agent 调用链不可观测 | 难排障 | Agent run + tool call 日志 |
| 业务逻辑被 Agent 框架污染 | 后续难维护 | Tool 薄封装，Domain Service 独立 |
| 时序数据量增长 | 查询变慢 | 分区表 / TimescaleDB 可选 |
| 用户档案缺失 | 建议泛化 | 明确假设条件，必要时请求补充信息 |
| 模型输出格式不稳定 | 前端难消费 | JSON Schema + validator |
| 客户端伪造 `user_id` 或访问他人资源 | 隐私数据泄漏 | 用户身份只来自认证上下文，所有资源查询做 owner scope 校验 |
| Agent / Tool 日志记录敏感数据 | GPS、健康和训练数据泄漏 | 日志脱敏、摘要化、限留存，禁止记录完整轨迹和原始 FIT |
| 指标算法口径不明确 | 结果不可复现，golden case 无法稳定 | 每个指标维护版本化计算契约和 golden dataset |
| 未校验训练计划被展示 | 用户执行高风险计划 | 服务端强制生成-校验闭环，只有 `validated` 状态可作为最终计划 |
| FIT 文件恶意或损坏 | 解析超时、panic 或资源耗尽 | 文件大小限制、magic/header 校验、解析超时和 panic recovery |
| 重复上传处理不一致 | 重复活动、用户体验混乱、golden case 不稳定 | checksum 幂等策略，区分同用户复用和跨用户权限隔离 |
| Tool 错误语义不统一 | Agent 无法可靠降级，用户提示不一致 | 统一 Tool 错误契约，包含 code、user_message、retriable 和 severity |
| 并发和 token 成本失控 | 成本膨胀、服务不可用 | per-user 限流、并发 Agent run 上限、LLM token 预算和超时 |
| 具体模型被写死 | 模型退役或能力变化导致实现失效 | 模型名由部署配置指定，并以 provider 兼容性测试为准 |

---

## 24. 关键技术决策

### 24.1 使用 Eino 作为 Agent runtime

原因：

- Go 原生；
- 适合后端服务化；
- 支持 ChatModel、Tool、Workflow、Graph、Callback 等 Agent 应用核心能力；
- 便于和现有 Go 业务代码集成。

---

### 24.2 业务计算不放进 LLM

原因：

- 可测试；
- 可复现；
- 可审计；
- 避免幻觉；
- 方便后续优化指标算法。

---

### 24.3 训练计划采用混合生成

```text
LLM:
  生成训练计划草案和解释

规则引擎:
  校验计划合理性和安全性

Domain Service:
  管理用户状态、训练负荷和计划实体
```

---

### 24.4 Web / CLI 共用 API

原因：

- 避免重复逻辑；
- 保持行为一致；
- 方便测试；
- 后续移动端也可复用。

---

## 25. 最小可落地版本建议

最小版本不应一开始做完整训练平台，而应先做：

```text
1. Eino Agent 跑通
2. OpenAI / DeepSeek Provider 跑通
3. FIT 上传和解析跑通
4. 单次活动指标计算跑通
5. Agent 调用 get_activity_metrics
6. 生成可信活动分析
7. CLI analyze 可用
8. Web 页面可上传和查看分析
```

第一版核心验收标准：

```text
上传一个 FIT 文件后，系统能稳定输出：
- 基础数据；
- 功率/心率/踏频摘要；
- 强度分布；
- 数据质量；
- 本次骑行结论；
- 下次训练建议。

并且：
- 数值可复现；
- LLM 不编造指标；
- 工具调用可追踪；
- 错误可定位。
```

---

## 26. 一句话总结

本方案的核心是：

> **用 CloudWeGo Eino 构建 Go 后端 Agent runtime，用确定性领域服务完成 FIT 解析和训练指标计算，用 LLM 负责意图理解、工具编排和解释表达，用规则引擎校验训练计划的可执行性与安全性。**
