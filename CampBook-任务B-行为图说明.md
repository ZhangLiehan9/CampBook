# CampBook 任务 B 成果：图 6~11 行为图（时序图 3 张 + 状态图 3 张）

> 撰写：B 成员 ｜ 日期：2026-12-31（12/30 晚提前产出）｜ 对应作业任务 3、4，计划书 v1.1 §4.2、§6.4
> 依据：A《正常事件流》（UC-07/11/12）、A《扩展流 E1~E5》、C《正常事件流》与《需求追踪矩阵》《规则印证表》、B 底稿第四/五部分、R-01~R-09
> 图件形式：① **StarUML 工程** `共享目录/01_模型/交接版本/CampBook_1231_B_v5.mdj` 的 `03_Behavior` 包内已建 3 张 `UMLSequenceDiagram` + 3 张 `UMLStatechartDiagram`（正式模型文件）；② `共享目录/03_图件/图NN_*.png`（**提交物**：插入 Word/PDF 报告，且 PNG 属作业认可的"浏览器能查看的文件"）；③ 对应 `.puml` 源码已移入 `共享目录/03_图件/_源码备份-非提交物/`，仅供复现核对，**不进提交包**。
> 口径：状态命名按 B 底稿 §1.5 统一为 `待审核 → 待买方发货 → 待卖方发货 → 已完成`；`Timer` 为系统内部对象，不画为 Actor

**图中生命线简称对照**（v5 为保持画布清晰使用短名，正式术语以本表与类图为准）：

| 图上简称 | 对应模型元素 | 说明 |
|---|---|---|
| 买方 / 卖方 | `StudentUser`（角色） | 同一用户类在不同场景扮演买方/卖方，非独立 Actor |
| 发布控制器 / 交易控制器 | 控制类（边界对象） | 时序图中的交互入口 |
| 支付系统 | `CampusPaymentService`（外部接口） | 04_Architecture 中已定义，未重复建模 |
| 通知 | `Notification` | 消息通知对象 |
| 押金/信用 | `DepositRecord` / `CreditRecord` | 图 8 中合并为一条生命线以降密度 |
| Timer | `Timer`（系统内部对象） | **不是 Actor**；E4 自动结束由系统定时器触发 |
| 审核结果 / E1~E5 / UC-19 片段名 | 组合片段框左上标签 | 具体守卫条件与规则编号见本文第三、四部分

---

## 一、交付清单

| 图号 | 图名 | 类型 | 对应作业要求 | 核心覆盖 |
|---|---|---|---|---|
| 图 6 | 时序图-发布二手书 | 时序图 | 任务 3（3 核心用例时序图） | UC-07 正常流、`<<include>>` UC-20 审核、R-06 押金、退回附原因 |
| 图 7 | 时序图-购书交易 | 时序图 | 同上 | UC-11 正常流、E1 取消、E2 超时违约、UC-18 支付、UC-19 互评 |
| 图 8 | 时序图-以书换书交易 | 时序图 | 同上（**全作业重点**） | UC-12 步骤 1~12、E3 恢复请求、E4 自动结束、E5 退书 |
| 图 9 | 状态图-BookListing | 状态图 | 任务 4（3 核心类完整生命期） | 待审核/在售/退回待修改/已下架 |
| 图 10 | 状态图-PurchaseOrder | 状态图 | 同上 | 待付款…已完成 + 已取消/违约关闭 |
| 图 11 | 状态图-ExchangeOrder | 状态图 | 同上（**全作业重点**） | 4 个正常态 + 审核取消/自动结束/违约关闭 3 个异常终态 |

**编号说明**：时序图使用 `autonumber` 生成消息序号；图 8 消息文本中的 `［步骤 N］` 是 A《正常事件流》UC-12 的规约步骤号，两者用途不同，用于与规约交叉核对。

---

## 二、三张时序图的消息序列与片段对照

### 2.1 图 6 UC-07 发布二手书

生命线：学生用户（卖方）、发布控制器、BookListing、DepositRecord、管理员、CampusPaymentService `<<external system>>`、Notification。

| 片段 | 消息序列 | 依据 |
|---|---|---|
| 主流程 | 填写书籍信息 → 查询押金状态 → `createListing()` 状态=待审核 → 提交审核 | UC-07 步骤 1~4 |
| `alt` 押金未缴纳 / 已缴纳 | 未缴则提示先缴押金（UC-04）→ 经 CampusPaymentService 缴纳 → 生成押金流水 | R-06 |
| `alt` 审核通过 / 不通过 | 通过：`audit(pass)` → 在售 → notify；不通过：`setRejectReason(原因)` → 退回待修改 → notify | UC-20、需求 2 |
| `opt` 重新提交 | 修改后重新提交 → 待审核 | UC-07 |

### 2.2 图 7 UC-11 购书交易

生命线：买方、交易控制器、PurchaseOrder、CampusPaymentService `<<external system>>`、卖方、Shipment、管理员、Timer（系统内部对象）、Notification、Review。

| 片段 | 消息序列 | 依据 |
|---|---|---|
| 主流程 | 下单 `createOrder()` 待付款 → `pay()` → 已付款 → 自动进入待发货 → `createShipment()` → 已发货 → `confirmReceipt()` → 已完成 | UC-11、UC-18；A 锁定两条假设 |
| `opt` **E1 取消** | `cancel()` + 校验状态=待付款 → 通知双方；**无资金变动、不扣押金、不降信用** | R-01 |
| `alt` **E2 超时违约** | Timer 告警（计时起点=付款成功）→ 管理员 `deductDeposit()` 赔买方 + 降卖方信用 → `closeAsBreach()` 违约关闭 → 通知双方 | R-02（**管理员人工**，区别于 E4） |
| `opt` 互评 | 双方 `Review` 评分留言 → 通知 | UC-19 |

### 2.3 图 8 UC-12 以书换书交易（重点）

生命线：买方、ExchangeRequest、ExchangeOrder、卖方、管理员、Shipment、Timer（系统内部对象）、DepositRecord/CreditRecord、Notification、Review。

| 片段 | 消息序列 | 依据 / 规则 |
|---|---|---|
| 步骤 1~5 | `createRequest(想换的书, 愿拿出的书)` → 请求待处理 → notify → 卖方 `acceptRequest()` → 请求已结束生成订单 → `createExchangeOrder()` 待审核 → 提交审核 | UC-12 步骤 1~5、`<<include>>` UC-20 |
| `alt` 审核通过（步骤 6~7） | `audit(pass)` → 状态=待买方发货 → 通知双方 | UC-20 |
| ├ 嵌套 `alt` **E4** | Timer `autoClose()`；`[now − confirmTime > 3 工作日]` → 降买方信用（**不扣押金**）→ 自动结束 → 通知双方 | R-04，**系统自动**，非管理员 Actor |
| └ 嵌套 `else` 买方发货（步骤 8~9） | `createShipment(company, trackingNo)` → 状态=待卖方发货 → 通知卖方 | UC-12 |
| ├ 嵌套 `alt` **E5** | Timer 告警 `[now − buyerShipTime > 5 工作日]` → 管理员 `deductDeposit()` 赔买方 → **`requireReturnBook()` 要求卖方退还已收到的书** → `closeAsBreach()` 违约关闭 → 降卖方信用 → 通知双方 | R-05 |
| └ 嵌套 `else` 卖方发货（步骤 10~12） | `createShipment(...)` → 双方均已发货 → 已完成 → `opt` 互评留言 | UC-12、UC-19 |
| `alt` **E3 审核不通过** | 填写取消理由 → `cancelOrder()` 审核取消 → **`restoreRequest(reason)` 原请求 已结束 → 已恢复（待处理）** → 通知双方；不扣押金、不降信用，查实违规另转 R-08/UC-16 | R-03 |

> 三条规则在图 8 中缺一不可：**恢复请求**、**系统自动结束（不扣押金）**、**要求退还已收到的书**；这正是评审意见指出的「换书交易最能体现设计水平」之处。

---

## 三、三张状态图的迁移表

### 3.1 图 9 BookListing

| 起始态 | 事件 / 守卫 / 动作 | 目标态 | 规则 |
|---|---|---|---|
| 初始 | 卖方提交发布 `createListing()` | 待审核 | UC-07 |
| 待审核 | 审核通过 `audit(pass)` | 在售 | UC-20 |
| 待审核 | 审核不通过 `setRejectReason(原因)` | 退回待修改 | UC-07 |
| 退回待修改 | 修改后重新提交 | 待审核 | UC-07 |
| 在售 | 举报查实 `takeDownListing()` | **◆ 已下架** | R-08 |

### 3.2 图 10 PurchaseOrder

| 起始态 | 事件 / 守卫 / 动作 | 目标态 | 规则 |
|---|---|---|---|
| 初始 | 下单 `createOrder()` | 待付款 | UC-11 |
| 待付款 | `pay()` 支付成功 | 已付款 | UC-18 |
| 待付款 | 买家主动 `cancel()` | **◆ 已取消** | E1 / R-01 |
| 已付款 | 付款成功自动进入（无需卖家确认接单） | 待发货 | A 规约 |
| 待发货 | `createShipment(company, trackingNo)` | 已发货 | UC-11 |
| 已发货 | 买家 `confirmReceipt()` | **◆ 已完成** | A 规约 |
| 已付款 / 待发货 | `[now − paidTime 超过 3 工作日且未发货]` / 管理员 `deductDeposit()` 赔买方 + 降卖方信用 + `notify()` | **◆ 违约关闭** | E2 / R-02 |

### 3.3 图 11 ExchangeOrder（重点）

| 起始态 | 事件 / 守卫 / 动作 | 目标态 | 规则 |
|---|---|---|---|
| 初始 | 卖方接受请求 `createExchangeOrder()` | 待审核 | UC-12 |
| 待审核 | 管理员审核通过、确认订单 | 待买方发货 | UC-20 |
| 待审核 | 审核不通过 / `cancelOrder()` + **`restoreRequest(reason)`** + `notify()` | **◆ 审核取消** | E3 / R-03 |
| 待买方发货 | 买方发货 `createShipment()` | 待卖方发货 | UC-12 |
| 待买方发货 | `[now − confirmTime 超过 3 工作日且买方未发货]` / **系统 Timer 自动** `autoClose()` + 降买方信用（**不扣押金**）+ `notify()` | **◆ 自动结束** | E4 / R-04 |
| 待卖方发货 | 卖方发货 `createShipment()` | **◆ 已完成** | UC-12 |
| 待卖方发货 | `[now − buyerShipTime 超过 5 工作日且卖方未发货]` / `deductDeposit()` + **`requireReturnBook()` 要求退还已收到的书** + 结束订单 + 降卖方信用 + `notify()` | **◆ 违约关闭** | E5 / R-05 |
| 已完成 | `opt` 互评留言（以 note 标注） | 已完成 | UC-19 |

> 补充：`ExchangeRequest` 虽非核心类，其「待处理 → 已结束生成订单 → 已恢复」迁移已在图 8 的 `restoreRequest(reason)` 消息与 E3 注释中体现，保证 R-03 不悬空。

---

## 四、「一条规则、五处印证」自查（R-01~R-05）

| 规则 | A 扩展流 | 用例图 | 活动图（C，图 3/4/5） | 时序图 | 状态图 | 类图操作 |
|---|---|---|---|---|---|---|
| R-01 取消不扣押金 | E1 | `<<extend>>` E1 | 图 4 | 图 7 `opt` | 图 10 已取消 | `cancel()` |
| R-02 购书 3 日超时（管理员） | E2 | `<<extend>>` E2 | 图 4 | 图 7 `alt` | 图 10 违约关闭 | `deductDeposit()`、`closeAsBreach()` |
| R-03 审核取消恢复请求 | E3 | `<<extend>>` E3 | 图 5 | 图 8 `alt` | 图 11 审核取消 | `restoreRequest()` |
| R-04 买方 3 日系统自动结束 | E4 | `<<extend>>` E4 | 图 5 | 图 8 嵌套 `alt` + Timer | 图 11 自动结束 | `autoClose()` |
| R-05 卖方 5 日违约含退书 | E5 | `<<extend>>` E5 | 图 5 | 图 8 嵌套 `alt` | 图 11 违约关闭 | `requireReturnBook()`、`deductDeposit()` |

**待联调项**（1/1 三人共同核对）：C 的活动图图 3/4/5 是否覆盖了上述 5 条规则的分支；A 的 UC-12 规约措辞「买方已发货（待买方发货）」是否按 §1.5 统一为「待买方发货」。

---

## 五、与主干工程的关系及后续

- 这 6 张图以 **PlantUML 源码 + PNG** 交付，属作业允许的「浏览器可查看文件」范畴；报告插图直接用 PNG。
- C 的 `CampBook_1230_C_v2.mdj` 主干中 `03_Behavior` 包目前为空，若需 StarUML 原生时序/状态视图，由 C 在合并阶段按图件内容补建，或保留本组图件并列提交。
- 报告第 9 章可直接采用本文件第二、三部分作为图件文字说明；第四部分供 1/1 一致性联调打勾。
- 后续：1/1 联调 → 1/2 报告第 8~9 章复核与定稿 → 1/3 提交。
