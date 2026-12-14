# Domain-Driven Design (DDD)

> Source: [Domain-Driven Design (DDD) Demystified — ByteByteGo](https://blog.bytebytego.com/p/domain-driven-design-ddd-demystified-182)（2026-12-11）

## TL;DR

- 系統變爛，多半是**建模問題**，不是工具問題：程式對業務規則的理解錯了、過時了，或規則散落在好幾個地方。換框架或資料庫救不了。
- DDD 不是框架，是一種**建模的紀律**：讓軟體的結構對應業務的結構，並且跟領域專家持續合作。
- 核心概念：**Bounded Context**（語意邊界）、**Ubiquitous Language**（共用語言）、**Aggregate**（一致性邊界）、**Entity / Value Object**、**Domain Event**、**Repository**。
- 只在**有深度、有模糊、常變化**的領域使用；簡單的 CRUD 硬套會過度設計。
- DDD ≠ 微服務。**先 DDD 畫出邊界，再決定要不要拆服務**；起步通常用 modular monolith。

## 1. 建模問題 vs 工具問題

| | 工具問題 | 建模問題 |
|---|---|---|
| 是什麼 | 技術選擇不適合 | 程式對**業務規則**的理解錯了，或規則散落各處 |
| 換框架 / DB 能解決嗎 | 能 | **不能** |
| 例子 | 查詢太慢 → 換 index、換 DB | 「付款後才能出貨」寫在三個 service，各自不一致 |

- 商業邏輯 ≠ 面向使用者（那是 UI）。商業邏輯指**業務本身的規則**，跟用 MySQL 還是 Mongo 無關。

## 2. DDD 追求的三個結果

1. **開發者和領域專家深度對齊**：大家對「什麼叫正確」有共識，而且共識同時出現在對話和程式碼裡。
2. **關注點分離**：業務規則集中在一處，跟 UI、controller、SQL、膠水程式碼分開。
3. **明確的邊界**：不同業務區域的概念不要混成一個巨大模型。

容易混淆的 2 與 3：

| | 問的問題 | 違反的例子 |
|---|---|---|
| 關注點分離 | 一條規則有沒有**集中在一個地方**？ | 「VIP 打九折」在前端、controller、報表 SQL 各寫一次 → 改八五折要改三處，漏一處就不一致 |
| 明確的邊界 | 同一個詞在不同區域是不是**其實不同東西**？ | 業務的「客戶」（簽約者）與行銷的「客戶」（留過 email）共用一個 `Customer` class |

## 3. Bounded Context

一個領域模型**在哪裡適用、在哪裡不適用**的語意邊界。邊界內的名詞、規則保證一致，邊界外不保證。

- 它是**語意邊界**，不是程式模組、repo 或微服務。
- 錯誤假設：一個統一的大模型可以涵蓋整個系統。業務變複雜後，本來就會分裂成多個子領域。

| 名詞 | Context A | Context B |
|---|---|---|
| Invoice | 付款：不可修改，綁著稅務規則 | 客服：可編輯、可取消，用來記錄溝通 |
| Customer | CRM：潛在客戶名單 | 帳務：已簽約的人 |

**反例：用一個共用 class 加旗標**

```ts
class Invoice {
  editable: boolean   // 付款 = false、客服 = true
  // 明年加 taxLocked、後年加 isSupportCopy……
}
```

- 付款團隊為了稅法加規則，客服團隊要跟著理解跟自己無關的邏輯（認知負擔）。
- 改共用 class 可能弄壞另一邊的功能。
- 旗標越長越多 → `if (editable && !taxLocked && ...)`，最後沒人敢動。

**怎麼發現 Bounded Context**

- 團隊邊界：不同團隊負責不同流程或產品
- 定義不一致：同一個詞在不同地方意思不同
- 整合摩擦：串 API 要寫一堆轉換、mapping
- 發佈節奏不同：有些部分改得快、有些改得慢

## 4. Context Map

畫出 context 之間怎麼整合、誰依賴誰、遵守什麼模式。

| 模式 | 意思 | 適用 |
|---|---|---|
| Shared Kernel | 兩個 context **明確約定**共用一小部分模型 | 兩邊密切合作、願意一起維護 |
| Customer / Supplier | 上游提供、下游使用，上游**會配合**下游需求 | 同公司、可以協商的上下游 |
| Anti-Corruption Layer (ACL) | 下游在邊界放一層**翻譯**，防止外部假設汙染自己的模型 | 上游**不受控**：第三方、legacy 系統 |

**例子：串接十幾年的老 ERP**

- ERP 在上游、你在下游，但 ERP 團隊不會為你改任何東西 → 不是正統的 Customer / Supplier。
- 在邊界寫 `ErpCustomerTranslator`，把 `CUST_MSTR.CST_NM_1` 翻成自己乾淨的 `Customer`。
- 怪欄位名稱和怪定義**只出現在這一層**；ERP 哪天換掉，也只改這一層。
- 前端類比：API adapter 把後端 DTO 轉成前端自己的 domain model，元件不直接吃後端的欄位名稱。

相關：[Hidden Coupling § Semantic Coupling](./hidden-coupling.md#2-semantic-coupling)

## 5. Ubiquitous Language

整個團隊（領域專家、開發、測試、分析師）共用一套詞彙：**討論時用的詞 = 程式碼裡的詞**。

- Class = 業務概念：`Booking`、`Invoice`、`Shipment`
- Method = 業務動作：`cancel()`、`reschedule()`、`approve()`
- Event = 已發生的業務事實：`OrderPlaced`、`AccountSuspended`

**例子**：業務規則是「會員連續三個月沒付款就停權」。

```js
// ❌ 魔術數字，只有寫的人懂
if (unpaidMonths >= 3) {
  userRepo.update(u.id, { flag: 3 });
}

// ❌ 有名字了，但用的是技術詞（auth），而且動作放在 Repository 上
if (unpaidMonths >= 3) {
  userRepo.stopAuth();
}

// ✅ 業務的詞（會員、停權），動作在領域物件上
if (member.hasUnpaidMonths(3)) {
  member.suspend();
  memberRepo.save(member);
}
```

- 不只是命名規範，而是跟領域專家**一起釐清概念**：「草稿訂單」和「待處理訂單」差在哪？「預約」什麼時候變成「訂位」？
- 語言漂移（規格寫 client、程式寫 `CustomerDTO`、UI 寫 user）會讓理解出現裂縫，最後沒人敢改。
- 語言要跟著業務演進，不能由上而下定死。

## 6. Aggregate

Bounded Context 裡的**一致性邊界**：一群相關物件，修改時被當成一個整體。

- 只有一個 **root**，**所有修改都必須經過 root**。
- 外部只能用 root 的 **ID** 引用它。
- 用途：保護 **invariant**（任何時候都必須成立的業務規則）、縮小交易範圍、容易推理。

**例子：繞過 root 會打破 invariant**

```js
// ❌ PromotionService 直接改內部
order.lineItems.push(addOnItem);   // lineItems 加總 = 350
                                   // order.total 還是 300，沒人更新

// ✅ 經過 root，規則只有一個入口
class Order {
  addLineItem(item) {
    this.lineItems.push(item);
    this.total = this.lineItems.reduce((sum, i) => sum + i.price, 0);
  }
}
order.addLineItem(addOnItem);
```

**切的大小：依一致性需求，不依關聯**

- 太大的 Aggregate → 鎖競爭、載入 / 儲存慢、不相干的概念被綁在一起。
- 判斷：兩個東西需要在**同一個交易**裡一起更新才能維持業務正確嗎？不需要 → 拆成兩個 Aggregate。

**例子：`Customer` 包含所有歷史訂單（幾千筆）**

| 做法 | 問題 |
|---|---|
| `Customer` 直接包所有 `Order` | 每次載入客戶都拉幾千筆訂單 |
| `Customer` 存 `orderIds[]` | 每下一張單都要改 `Customer` → 同時下單會搶同一把鎖；清單仍無限成長 |
| ✅ `Order` 存 `customerId` | 下單不碰 `Customer`；要查某客戶的訂單就用 `customerId` 查詢 |

原則：

- 設計成能快速載入、快速儲存
- invariant 留在 Aggregate 邊界內
- Aggregate 之間能接受最終一致時，用 Domain Event 溝通

## 7. Entity vs Value Object

| | Entity | Value Object |
|---|---|---|
| 核心 | **身分**：「是哪一個」 | **值**：「是什麼」 |
| 屬性改變 | 還是同一個（換 email 仍是同一個會員） | 不能改，要換一個新的（不可變） |
| 兩個屬性相同的實例 | 不能互換 | 可以互換（兩個 `Money(100, USD)` 等價） |
| 生命週期 | 有（建立 → 更新 → 封存 / 刪除） | 沒有，隨意建立、複製、丟棄 |
| 例子 | Customer、Order、Invoice、Product | Money、Address、DateRange、Email |

**判斷題**

| 東西 | 分類 | 理由 |
|---|---|---|
| 運費（金額 + 幣別） | Value Object | 只看值 |
| 會員 | Entity | 需要跨時間追蹤 |
| 收件地址 | Value Object | 地址一樣就等價 |
| 有唯一序號、只能用一次的優惠券 | **Entity** | 兩張「折 100」的券不能互換：要追蹤**哪一張**被用掉，而且有生命週期（未使用 → 已使用 → 過期）。券上的「折 100 元」本身是 Value Object |

陷阱：

- **過度給 ID**：每個東西都「以防萬一」加 ID
- **共享可變的 Value Object**：同一個可變的 `Address` 傳給多個 Aggregate → 資料錯亂
- **Entity 膨脹**：該拆成 Value Object 的概念全塞進一個 Entity

## 8. Domain Event

記錄一件**已經發生的業務事實**，用**過去式**命名，系統其他部分會在意它。

- 解決的是**協調失敗**：業務狀態變了，其他部分卻不知道（買了但出貨沒更新、升級了但功能沒打開）。
- 解耦：不寫死 A 呼叫 B，而是發出 `OrderPlaced`，帳務、庫存、行銷自己訂閱。
- 擴充功能不必改原本的程式：新手引導後要寄信 → 訂閱 `UserOnboarded` 即可，不動註冊服務。

| 名稱 | 類型 | 說明 |
|---|---|---|
| `CancelOrder` | Command | 祈使句、**可能被拒絕**（已出貨就不能取消） |
| `OrderCancelled` | Domain Event | 過去式、已發生的事實 |
| `CacheInvalidated` | 基礎設施事件 | 業務不在意 |
| `SendWelcomeEmail` | Command | 對應的業務事實是 `UserRegistered` |
| `SubscriptionUpgraded` | Domain Event | 業務層的狀態改變 |

條件：反映業務層變化、過去式、由**領域模型**發出（不是基礎設施或膠水程式碼）、通常來自 Aggregate 的狀態改變。

取捨：

- 分散式系統裡順序和時機不保證
- consumer 出錯不該影響 producer → 需要 retry 等韌性機制
- 事件格式一旦被使用，改結構很危險（schema evolution）

相關：[Workflows & Durable Execution](./workflows-durable-execution.md)（orchestration vs choreography）、[Hidden Coupling](./hidden-coupling.md)（transactional outbox、idempotent consumer）

## 9. Repository

提供**像集合一樣的介面**來取得 Aggregate Root，把載入、儲存、查詢的方式藏起來，讓領域模型不被 ORM、DB 細節汙染。

- **只操作 Aggregate Root**
- **用 Ubiquitous Language** 命名查詢
- **隔絕持久化細節**：領域層不知道背後是 SQL、Mongo 還是 API

**檢查一個介面**

```ts
interface OrderRepository {
  findById(id: OrderId): Order                    // ✅ 拿整個 Aggregate Root
  findLineItemById(id: LineItemId): LineItem      // ❌ LineItem 不是 root，外部拿到就能繞過 Order 改明細
  selectWhere(sql: string): Order[]               // ❌ SQL 漏進領域層
  getMonthlySalesReport(): SalesReport            // ❌ 報表彙總不是 Repository 的工作
  findAwaitingShipment(): Order[]                 // ✅ 業務語言，細節藏在裡面
}
```

一句話：**Repository 只負責「拿一個 Aggregate 給用例操作」**。

它不是：

- 泛用資料存取層（`GenericRepository<T>` 抹掉領域意義、鼓勵 CRUD 思維）
- 基礎設施垃圾場（query builder、快取、retry 全塞進去 → god object）
- Service（不編排用例，只提供 Aggregate）

報表、複雜查詢 → 另外做**查詢端模型**（例如 `SalesReportQuery` 直接用 SQL 彙總）。

## 10. 什麼時候用 DDD

| 訊號 | 意思 | 例子 |
|---|---|---|
| 深度 | 規則層層疊疊，CRUD 表達不出來 | 定價引擎、保單審核、理賠 |
| 模糊 | 不同部門對同一概念定義不同 | 業務和客服的「客戶」、財務和營運的「取消」 |
| 變化 | 規則常改 | 法規、edge case、產品轉向 |

不需要：基本的內容管理介面、單一 CRUD DB 的內部後台、規則很少的資料匯入流程、一次性的自動化工具。這些情況套 DDD，模型只會變重，不會變清楚。

## 11. 常見陷阱

| # | 陷阱 | 症狀 |
|---|---|---|
| 1 | 把 DDD 當架構模式 | 什麼都做成 Aggregate（沒有 invariant）；以為 DDD 規定 Event Sourcing / CQRS |
| 2 | 在簡單領域過度工程 | 整個 codebase 全面套用，而不是只用在複雜的部分 |
| 3 | 誤解 Bounded Context | 當成微服務、模組、部署單位；一導入就拆 repo |
| 4 | 忘了 Ubiquitous Language | 到處是 `Manager`、`Handler`、`DataModel`，業務看不懂 |
| 5 | 忽略領域 | 沒有領域專家參與；規則在 Excel 裡；工程師憑假設建模 |
| 6 | 用事件逃避設計 | 到處亂發事件，沒人知道整體在發生什麼 |
| 7 | 打造「DDD 框架」 | 抽象成通用領域引擎，規則失去稜角 |

快速分辨：

- **名字**取得不對 → 4
- **沒跟業務的人談** → 5
- **把概念當技術切割**（repo、服務、部署單位）→ 3 或 1
- **在簡單的地方硬套** → 2

## 12. DDD vs 微服務

| | DDD | 微服務 |
|---|---|---|
| 提供 | 語意結構：系統的各部分**代表什麼** | 部署獨立性：系統**怎麼運行** |

- 兩者互不相干；混為一談 → 沒有意義的小服務、塞進 REST endpoint 的巨大 Aggregate、還沒定義任何 Bounded Context 就先拆 repo。
- DDD 可以指引服務怎麼切：Bounded Context → 服務邊界；Context Map → 服務之間的整合方式。
- **順序：先 DDD，再微服務**，否則架構會跑在模型前面。

**例子：5 人新創，有會員、訂單、金流三塊**

- 用語和規則不同 → 三個 Bounded Context。
- 但部署成 **modular monolith**：三個模組只透過明確介面溝通，不互相存取內部。
- 5 人維護三個微服務會被部署、監控、跨服務交易的營運成本拖垮。
- 等規模真的需要（例如金流要獨立擴展或通過合規審查），再沿**已經畫好的邊界**拆出去。

## 延伸閱讀

- Eric Evans,《Domain-Driven Design: Tackling Complexity in the Heart of Software》（2003）
- Vaughn Vernon,《Implementing Domain-Driven Design》：Aggregate 設計規則、Context Mapping
- [Hidden Coupling](./hidden-coupling.md)：Semantic coupling、ACL 的成本
- [Workflows & Durable Execution](./workflows-durable-execution.md)：事件驅動的長流程
