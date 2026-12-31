# CampBook 任务 B 成果：图 2 类图与类属性/职责说明

> 撰写：B 成员 ｜ 日期：2026-12-30 ｜ 对应作业任务 2、计划书 v1.1 §4.2/§6.2 图 2、报告第 8 章
> 来源版本：`CampBook_1230_C_v2.mdj`（C 的整合工程，含图 1/12/13）
> 输出版本：`共享目录/01_模型/交接版本/CampBook_1230_B_v2.mdj`（v2 = v1 的视图布局重排版，模型元素完全一致）
> 图件源码（**非提交物**）：`共享目录/03_图件/_源码备份-非提交物/图02_系统类图.puml`
> 布局预览：`共享目录/03_图件/图02_系统类图_布局预览.png`（仅用于核对，不作为提交图件）
> 口径依据：A 的 20 条正常事件流 + E1~E5 扩展流、C 的架构设计与需求追踪矩阵、R-01~R-09。

---

## 一、今日（12/30）交付清单

| 交付物 | 路径 | 说明 |
|---|---|---|
| 图 2 类图工程（交接版本） | `共享目录/01_模型/交接版本/CampBook_1230_B_v2.mdj` | 在 `02_Analysis` 包中新增 22 个类、4 条泛化、19 条关联、3 条依赖，以及 `图 2 系统类图`（50 个视图）；v2 只重排视图布局 |
| 类图 PlantUML 源码（**非提交物**） | `共享目录/03_图件/_源码备份-非提交物/图02_系统类图.puml` | 与 `.mdj` 完全一致，便于渲染核对；需 Java+PlantUML 才能查看，**不属作业认可的模型文件类型，不进提交包** |
| 类属性与职责说明 | 本文件 | 可直接作为报告第 8 章「类图 + 每个类的属性和/或职责说明」主体 |

**取锁登记建议**（交 C 填进 `共享目录/README.md` 的交接表）：
`12/30 | B | CampBook_1230_C_v2.mdj | CampBook_1230_B_v2.mdj | 16:00 | 18:00 | 待 C 核验`

**结构自检**：`.mdj` 共 1468 个元素 ID、3635 处 `$ref` 引用，**悬空引用 0**；`02_Analysis` 包 `ownedElements` = 49（22 类 + 4 泛化 + 19 关联 + 3 依赖 + 1 图）。

**v2 布局重排说明**（仅改视图，不改任何模型元素）：类框按 5 组行带布局（列距 340、行距 460），两个外部接口视图移到画布右侧独立空白区；26 条连线全部为**多点正交折线**并统一 `lineStyle=0`（StarUML `EdgeView.LS_RECTILINEAR`，即 `Format | Line Style | Rectilinear`，快捷键 `Ctrl+L`），端点落在类框边缘、垂直段走列间隙、水平段走行间隙，**程序化校验穿过无关类框的采样点 0、非水平/垂直线段 0**；关系名与多重度标签的 `distance`/`edgePosition` 错开。接口视图补 `UMLNameCompartmentView` 与标签子视图（`«interface»` + 接口名），避免 StarUML 只显示空框。注意 `lineStyle=3` 是 `LS_CURVE`（曲线），会把折点插值成弧线导致连线乱穿，切勿使用。报告插图仍以 `图02_系统类图.png` 为准。

**v5 图 2 最终布局（2026-12-31 语义网格重排，交付前请勿再做自动布局）**：`CampBook_1231_B_v5.mdj` 的 `图 2 系统类图` 按 UML 规范布局要求重排——**6 个语义组 = 6 列**（前 5 列对应下文 5 组，第 6 列放 2 个复用接口），组内类纵向堆叠，因此 4 条泛化是父类在上、子类在下的竖直线（隔行时用列间隙绕行），跨组关联以水平走廊为主；24 个类/接口框对齐全局 (列, 行) 网格（列距 480、行距 420、框宽 210，列间隙 270、行间隙 139），框稀疏均匀、同类聚拢；26 条连线全部为多点正交折线并统一 `lineStyle=0`，**每条边分配全局唯一的水平走廊槽位与独立的竖直通道槽位**，水平段只走行间隙、竖直段只走列间隙，程序化校验**框重叠 0、穿框线段 0、悬空引用 0**；关系名去掉 `+` 前缀并压到 4 字以内的短标签，定位在连线中间走廊段中点，多重度标签定位在首段/末段距端点约 20px 处紧贴两端矩形，并按文本实际宽度重设 `width`，校验**标签压框 0、标签互压 0**；无 hidden 辅助线、无 note、无冗余关系。**类框内属性省略 `: Type` 后缀**（121 个 `UMLAttribute.type` 置空以配合视图显示），文字最长 19 字符，完整类型仍可从 `CampBook_1230_B_v2.mdj` 核对；关系端点多重度、聚合/组合/依赖/泛化的语义未改。**注意：`Format | Layout | Auto` 会重排全部坐标并把 `lineStyle` 改回曲线、令标签漂移，交付前不要执行**；如仅需统一线型，只做 `Ctrl+A` → `Ctrl+L`（Rectilinear）→ `Ctrl+S`。报告插图仍以 `图02_系统类图.png` 为准。

**复用 C 的既有接口**：`IdentityAuthService`、`CampusPaymentService` 已在 `04_Architecture` 包中定义，图 2 只画 `UMLInterfaceView` 引用它们并画 `«use»` 依赖，**未重复建模**（符合 `CampBook-任务C-架构设计.md` 末尾要求）。

---

## 二、类总览（22 个类 + 2 个复用接口）

按 5 组排列，与 `CampBook_1230_B_v1.mdj` 图 2 的分区一致；v5 最终版把这 5 组改成 5 个纵向列，另设第 6 列放复用接口。★ 为 3 个核心类（对应状态图 9/10/11）。

| 组 | 类 |
|---|---|
| 0 用户与资金 | User、StudentUser、Admin、DepositRecord、CreditRecord |
| 1 书籍与分类 | BookInfo、**BookListing ★**、Category、BookCategory |
| 2 交易与请求 | Order（抽象）、**PurchaseOrder ★**、ExchangeRequest、**ExchangeOrder ★** |
| 3 交易配套 | Payment、Shipment、Review、Comment、Recommendation |
| 4 治理、通知与系统 | Report、Notification、PenaltyRecord、Timer（系统内部对象，非 Actor） |
| 复用接口 | `<<external system>> IdentityAuthService`、`<<external system>> CampusPaymentService` |

---

## 三、每个类的属性与职责（报告第 8 章主体）

### 3.1 用户与资金
| 类 | 主要属性 | 职责 / 关键操作 | 支撑用例与规则 |
|---|---|---|---|
| User（基类） | userId、studentNo、name、phone、shippingAddress、selfIntro、creditScore、depositBalance、accountStatus（正常/冻结/已注销）、registerDate | 认证登记、资料维护、冻结/注销、押金与信用查询；**`getMaskedProfile()` 返回脱敏信息**（全名/学号/手机号脱敏） | UC-01~06、UC-09；R-06/R-09 |
| StudentUser（继承 User） | — | 作为买方/卖方/提问者/举报者发起业务：`createOrder()`、`createRequest()`、`publishListing()`、`askQuestion()`；无管理权限 | UC-01、04~15、19 |
| Admin（继承 User） | adminLevel | `audit()`、`deductDeposit()`、`refundDeposit()`、`takeDownListing()`、`handleReport()` | UC-06/07/10/11/12/16/20；R-02/03/05/07/08/09 |
| DepositRecord | recordId、userId、amount、type（缴纳/扣除/退还）、reason、relatedOrderId、createTime、balanceAfter | 押金流水与余额；`recordDeposit()`、`recordDeduction()`、`recordRefund()` | UC-04/06；R-06/07/09 |
| CreditRecord | recordId、userId、scoreDelta、reason、relatedOrderId、createTime | 信用值增减记录；`decreaseCredit()` | R-02/04/05/07/08 |

### 3.2 书籍与分类
| 类 | 主要属性 | 职责 / 关键操作 | 支撑用例与规则 |
|---|---|---|---|
| BookInfo | isbn(PK)、title、author、publisher、originalPrice、course | ISBN 级书目元数据，供多条在售条目共享 | UC-07/08 |
| **BookListing ★** | listingId、isbn、sellerId、price、condition、coverImage、recommendContent、holdingDescription、status、publishTime、rejectReason | 发布、提交审核、上下架、脱敏详情；`publish()`、`submitAudit()`、`setRejectReason()`、`takeDown()`、`getMaskedDetail()` | UC-07/08/09/10/20；R-08；状态见 图 9 |
| Category | categoryId、name（教材/考研/考证/比赛/文学/艺术…） | 分类检索；**与 BookListing 多对多** | UC-08 |
| BookCategory | listingId、categoryId | 关联类，承载「一本书可属多个分类」 | UC-07/08 |

### 3.3 交易与请求
| 类 | 主要属性 | 职责 / 关键操作 | 支撑用例与规则 |
|---|---|---|---|
| Order（抽象父类） | orderId、createTime、status、buyerId、sellerId、closeReason | 统一生命周期管理；`checkTimeout()`、`closeOrder()` | UC-11/12 |
| **PurchaseOrder ★** | paidTime、shipDeadline、cancelReason、paymentId | `createOrder()`、`cancel()`、`pay()`、`createShipment()`、`confirmReceipt()`、`closeAsBreach()` | UC-11/18；R-01/R-02；状态见 图 10 |
| ExchangeRequest | requestId、wantListingId、offerListingId、buyerId、sellerId、status（待处理/已结束生成订单/**已恢复**）、createTime | `createRequest()`、`acceptRequest()`、**`restoreRequest(reason)`** | UC-12；R-03 |
| **ExchangeOrder ★** | requestId、buyerShipDeadline、sellerShipDeadline、cancelReason、returnRequired | `createExchangeOrder()`、`audit()`、`createShipment()`、`autoClose()`、**`requireReturnBook()`**、`closeAsBreach()` | UC-12/20；R-03/04/05；状态见 图 11 |

### 3.4 交易配套
| 类 | 主要属性 | 职责 / 关键操作 | 支撑用例与规则 |
|---|---|---|---|
| Payment | paymentId、orderId、amount、payTime、payChannel、status | `pay()`、`confirmPaid()`；驱动订单进入「已付款/待发货」（A 已锁定：付款成功自动进入待发货） | UC-18；R-06 |
| Shipment | shipmentId、orderId、**company、trackingNo**、shipTime、shipperRole（买方/卖方） | 登记快递公司与单号；购书 1 条、换书 2 条 | UC-11/12；R-02/04/05 |
| Review | reviewId、orderId、reviewerId、revieweeId、rating、comment、createTime | 交易完成后双方互评留言 | UC-19 |
| Comment | commentId、listingId、askerId、content、sellerReply、replyTime | `ask()`、`reply()`，形成留言记录 | UC-13/14 |
| Recommendation | recId、fromSellerId、toUserId、listingId、createTime | `recommend()`、`checkCommented()` 校验「已留言」前置 | UC-14 |

### 3.5 治理、通知与系统内部
| 类 | 主要属性 | 职责 / 关键操作 | 支撑用例与规则 |
|---|---|---|---|
| Report | reportId、targetType（书籍/留言用户）、targetId、reason、reporterId、status、handleResult、handlerId、handleTime | 登记举报与处理结果 | UC-15/16；R-08 |
| Notification | notificationId、userId、eventType、content、sendTime、readStatus | `notify()`：下订单/支付/发货/评价/审核结果/举报处理后推送 | UC-17；全部规则通知条款 |
| PenaltyRecord | penaltyId、userId、orderId、type、reason、createTime | 记录扣押金、降信用、要求退书等处罚 | R-02/05/07/08 |
| Timer（系统内部对象） | checkTime、ruleId | `checkTimeout()`、`triggerAutoClose()`（E4）、`notifyAdmin()`（E2/E5）；**不画成 Actor** | E2/E4/E5；R-02/04/05 |

### 3.6 两个复用接口（来自 04_Architecture）
| 接口 | 职责 | 支撑用例 |
|---|---|---|
| `<<external system>> IdentityAuthService` | `verifyIdentity(studentNo, name)`，校园身份认证接口 | UC-01/02 |
| `<<external system>> CampusPaymentService` | `pay()`、`deductDeposit()`、`refundDeposit()`，校园支付接口 | UC-04/06/11/18；R-06/07/09 |

---

## 四、类之间的关系与多重度（图 2 必画）

### 4.1 泛化（4 条）
| 父类 | 子类 |
|---|---|
| User | StudentUser、Admin |
| Order（抽象） | PurchaseOrder、ExchangeOrder |

### 4.2 关联（19 条）
| 端 1 | 多重度 | 端 2 | 多重度 | 关系名 / 说明 |
|---|---|---|---|---|
| User | 1 | BookListing | 0..\* | 发布（卖方） |
| BookInfo | 1 | BookListing | 0..\* | 共享书目 |
| BookListing | 0..\* | Category | 0..\* | **属于（多对多，需求 2 明确）** |
| BookListing | 1 | BookCategory | 0..\* | 关联明细 |
| Category | 1 | BookCategory | 0..\* | 关联明细 |
| ExchangeRequest | 1 | ExchangeOrder | 0..1 | 生成；取消后恢复请求（R-03） |
| User | 1 | Order | 0..\* | 作为买方 |
| User | 1 | Order | 0..\* | 作为卖方 |
| PurchaseOrder | 1 | Shipment | 1 | 购书发货一次 |
| ExchangeOrder | 1 | Shipment | 2 | 买卖双方各发货一次 |
| Order | 1 | Review | 0..2 | 完成后互评 |
| Order | 1 | Payment | 0..1 | 购书支付 |
| BookListing | 1 | Comment | 0..\* | 留言提问与回复 |
| BookListing | 1 | Report | 0..\* | 违规书籍举报 |
| User | 1 | DepositRecord | 0..\* | 押金流水 |
| User | 1 | CreditRecord | 0..\* | 信用流水 |
| User | 1 | Notification | 0..\* | 接收通知 |
| User | 1 | Recommendation | 0..\* | 接收推荐 |
| Order | 1 | PenaltyRecord | 0..\* | 违约与违规处罚 |

### 4.3 依赖（3 条，虚线 `«use»`）
| 调用方 | 目标接口 | 说明 |
|---|---|---|
| User | IdentityAuthService | 经校园认证接口核验身份 |
| Payment | CampusPaymentService | 购书/押金支付 |
| DepositRecord | CampusPaymentService | 扣押金与退押金 |

---

## 五、与 C 的两张核对表对齐

- **需求追踪矩阵**「关键类（图 2）」列中的 `User、Admin、DepositRecord、Payment、BookListing、Category、PurchaseOrder、Shipment、Review、ExchangeRequest、ExchangeOrder、Comment、Report、PenaltyRecord、Notification` **全部在本类图中**，另补充了 StudentUser、CreditRecord、BookInfo、BookCategory、Order、Recommendation、Timer 以支撑全部 20 个用例与 E1~E5。
- **规则印证表**中需要在图 2 有落点的规则，已对应到：`deductDeposit()`/`requireReturnBook()`/`restoreRequest()`/`autoClose()`（R-02/03/04/05/07）、`getMaskedProfile()`（隐私脱敏）、`company/trackingNo`（发货凭证）、`Timer`（E4 系统自动）、两个外部接口（认证与支付）。

---

## 六、进度与下一步（一天一天来）

**12/30 已完成**：图 2 类图（22 类 + 4 泛化 + 19 关联 + 3 依赖 + 2 复用接口）、类属性与职责说明、PlantUML 源码、结构自检，以及视图布局重排版 `CampBook_1230_B_v2.mdj`。
**12/31 待办（排班 B 16–18 时，图 6–11）**：
1. 图 8 时序图（UC-12）+ 图 11 状态图（ExchangeOrder）——最优先，按 A 的 UC-12 正常流 12 步与 E3/E4/E5 逐条画；
2. 图 7 时序图（UC-11）+ 图 10 状态图（PurchaseOrder）；
3. 图 6 时序图（UC-07）+ 图 9 状态图（BookListing）；
4. 六张图统一从主干导出 `图NN_图名.png` 交 C，并回填需求追踪矩阵与规则印证表的「核对记录」。
**1/1 联调**：按 v1.1 §6.4「一条规则、五处印证」核对 R-01~R-09；**1/2** 报告第 8~9 章复核与冷打开验证；**1/3** 提交。

> 待全组确认项：换书订单状态命名（A 规约「买方已发货（待买方发货）」与 v1.1 词表语义相反，建议统一为 `待审核 → 待买方发货 → 待卖方发货 → 已完成`）；押金金额、扣除比例、信用初值与扣分梯度写入报告第 2 章。
