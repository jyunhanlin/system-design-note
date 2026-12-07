# Workflows & Durable Execution

> Source: [Workflows and Durable Execution: Beyond Request-Response — ByteByteGo](https://blog.bytebytego.com/p/workflows-and-durable-execution-beyond)（2026-12-04）

## TL;DR

- 跑很久、跨多個服務的工作，必須**撐過連線關閉與 server 重啟**。把「進度」放在 process 外面，就是 workflow 與 durable execution 的出發點。
- **Durable execution** 保住流程的記憶（靠 event history + replay）；**idempotency** 讓外部系統的重複嘗試變得安全。兩者分工，缺一不可。
- 失敗處理分三種：暫時性失敗用 **retry**、有效的否定答案靠**業務決策**、已經成功的步驟要**補償**（saga）。
- 貫穿全篇的兩個模式：
  1. **條件式更新**：只在預期的狀態下才能轉換（lease、`WHERE status = ...`、revision 檢查）
  2. **穩定的 ID**：讓重複執行得到同樣的結果（`hash(user_id)`、idempotency key）

## 1. 常見做法：202 + operation ID

- 接受請求 → **持久地**記下要做的工作 → 回傳 operation ID，client 之後拿 ID 查進度。
- HTTP 慣例：`202 Accepted` + status URL。**202 只代表「收到並接受處理」，不代表業務結果成功。**
- 類比：點餐櫃檯給單號（ID）→ 後台處理 → 叫號 / 看螢幕（通知 / polling）。
- 工作移到背景解決了 client 乾等的問題，但多了一個責任：**追蹤請求結束之後發生什麼事**。

例：影片上架 = 檢查 → 轉檔 → 字幕 → 發布。每一步可以是獨立的 background job，但需要有東西知道哪些做完了、哪些能平行、能不能發布 → 這就是 **workflow**（一組讓事情走向結果的步驟、判斷、等待條件）。

| 名詞 | 意思 | 類比 |
|---|---|---|
| Workflow definition | 規則本身 | class |
| Workflow execution | 照規則跑的某一次實例，有自己的 ID、輸入、進度、結果 | object |

- **Job** 做完一塊工作；**workflow** 記住這塊工作在大流程中的位置。廚房類比：炸薯條、煎漢堡是 job；知道整張單做到哪、何時能叫號的出餐人員是 workflow。

## 2. 最簡單的 workflow：cron + DB 表

例：幫新客戶開 workspace（storage → 管理員帳號 → 歡迎信）。

```
PENDING_STORAGE → PENDING_ADMIN → PENDING_EMAIL → DONE
```

- **DB** 記住兩次執行之間的進度；**cron** 每分鐘給系統一次「再往前推一步」的機會。

系統長大之後要補的東西：

| 問題 | 要補上的 |
|---|---|
| 兩個 worker 抓到同一列 → 建了兩個 storage | 領取機制：原子性 update 或 **lease**（一段時間內獨占） |
| 依賴掛了，每分鐘重試到天荒地老 | `attempt_count`、`last_error`、`next_attempt_at`；需要人查的錯誤 → 「等待人工」狀態 |
| 「這個客戶為什麼卡了 6 小時？」 | 狀態轉換歷史 + 查看卡住任務的介面 |

```sql
-- lease：更新到 1 列 = 搶到；0 列 = 別人在做
UPDATE onboarding
SET owner = 'worker-A', lease_until = now() + interval '5 min'
WHERE id = 42
  AND (owner IS NULL OR lease_until < now());
```

- **為什麼 lease 要有到期時間**：只記 `owner` 的話，worker 做到一半當機，這筆工作就**永遠不會有人接手**。到期時間 = 「過了沒續約就算放棄」。
- 反過來：lease 到期但 worker 其實只是**跑得慢**，就會兩個人做同一件事 → 需要第 5 段的 idempotency。
- 補到最後：持久化狀態、排程、工作分派、retry、恢復規則、可觀測性 = **workflow engine 的核心職責**。流程小又穩定時 cron 合理，但要評估自己得維護多少協調與恢復邏輯。

## 3. 狀態機

- 單一個 `PROCESSING` 只說「有事在發生」，看不出**下一步該做什麼**。
- 狀態機 = 狀態 + 狀態之間的轉換。

```
              驗證成功
 Validating ───────────▶ Importing ───────▶ Completed
     │                       │
     │ 驗證失敗              │ 使用者取消
     ▼                       ▼
  Rejected               Canceled
```

- **轉換有條件**：驗證成功才能進 `Importing`；同一個驗證結果收到兩次，不能觸發兩次匯入。
- **更新必須符合目前預期的狀態**。例：已經 `Canceled` 的匯入，不能被舊 attempt 的「完成」訊息改成 `Completed`。

```sql
-- ✗ 不看目前狀態
UPDATE imports SET status = 'Completed' WHERE id = 7;

-- ✗ 先 SELECT 檢查、再 UPDATE → check-then-act race（中間可能被取消）

-- ✓ 條件寫進 WHERE，原子性完成；影響 0 列 = 狀態已變，忽略此訊息
UPDATE imports SET status = 'Completed'
WHERE id = 7 AND status = 'Importing';
```

- 狀態機只看**目前狀態 + 收到的事件**（「做完了」是事件，不是狀態）。
- 狀態要帶著**繼續執行所需的資料**（檔案位置、import ID、進度）。
- Workflow 不一定是直線：分支、重做、等事件、fan-out 後等全部完成。
- **畫出狀態機 ≠ 可靠**。狀態機描述「應該怎麼走」；執行系統負責儲存轉換、派發工作、偵測失敗、恢復中斷 →「確保真的這樣走」。

## 4. Crash 後繼續：Durable Execution

- 一般程式的進度在**記憶體**（local variables、執行到哪一行），crash 就全沒了。
- Durable execution：把足以恢復進度的資訊存在 **process 外面**。

| 角色 | 職責 |
|---|---|
| Workflow logic | 決定跑哪些步驟、拿到結果怎麼反應（只做決策） |
| Activity | 真正做事：呼叫 API、寫 DB、處理文件 |
| Event history | 持久記錄：activity 已排程 / 完成及結果、timer、收到的訊息 |

```python
def doc_workflow(doc):
    text = activity(extract_text, doc)
    translated = activity(translate, text)
    activity(save, translated)        # ← 在這之前 crash
```

**Replay**：另一個 worker 從頭重跑 workflow logic，遇到 activity 先查 history。

| 步驟 | history 有結果？ | replay 時 |
|---|---|---|
| `extract_text` | 有 | 不重做，回傳記錄的結果 |
| `translate` | 有 | 不重做，回傳記錄的結果 |
| `save` | 沒有 | 真的排程執行 |

→ Replay 是**重跑決策邏輯**，不是**重做已完成的工作**。

### Determinism

同一份 history replay 時必須做出**同樣的決策**。

```python
# ✗ 11:58 第一次執行送了早報；crash 後 12:05 replay 走進 else
#   → 想執行 send_evening_report，跟 history 對不上
#   → non-determinism error，或早晚報都寄出
if datetime.now().hour < 12:
    activity(send_morning_report)
else:
    activity(send_evening_report)
```

「先確認做完的部分不重做」的前提是 **replay 時會走到同一個步驟**；`now()` 每次都不同，所以走歪了。

兩條修法：

| 做法 | 適用 | 例 |
|---|---|---|
| **從已記錄的 input 推導** | 值可以由 input 決定 | `hash(user_id) % 2` 取代 `random()` 做 A/B（附帶 sticky bucketing） |
| **把值本身記錄下來** | 無法由 input 推導（時間、匯率） | 包成 activity、用平台的確定性時間（Temporal `workflow.now()`）、或當 input 傳入 |

原則：**workflow logic 裡任何「每次問可能不同」的東西，都要變成已記錄的結果或 input 的函數。**

### Versioning

Workflow 可能跑好幾天，期間部署新程式、改了步驟順序 → 跟舊 execution 的 history 衝突 → 需要 versioning 策略。

## 5. 重複執行：Idempotency

- 外部動作「真的發生」和 workflow「知道它發生」之間有**空窗**，光記住進度擋不住。

```
activity 請金流扣款 → 扣款成功 → 回報前 worker crash
→ history 沒有完成紀錄 → 平台判定 timeout → retry → 重複扣款
```

- 跟 replay 不同：replay 時 history **有**結果；這裡**沒有**，只能重試。
- **Idempotency**：同一邏輯操作重複多次 = 只做一次的效果。
  - 每次 retry 都帶**同一個 key**，例 `invoice-842-charge-1`；真的是另一筆扣款才換 key。
  - **接收端必須真的檢查 key**，只附在 request 上沒用。

```python
# ✗ 每次執行產生新 key → 金流把 retry 當新扣款
key = str(uuid.uuid4())

# ✓ 從 input 推導（或由 client 帶入穩定的 ID，如 Stripe 的做法）
key = f"invoice-{invoice_id}-charge-1"
```

- 「先查有沒有付過款再扣」適合 timeout 後**確認狀態**，但當唯一防線會有 check-then-act race；可靠的防線是**接收端原子性地檢查 key**。

| 機制 | 負責 |
|---|---|
| Durable execution | 保住流程的記憶與進度 |
| Idempotency | 在產生影響的系統，讓重複嘗試安全 |

- **Timeout ≠ 失敗**（見 [Between Services](./between-services.md)）：外部操作可能已成功或還在跑 → 用同一個 key 重試，或查詢實際狀態。

## 6. 恢復：Retry、業務決策、補償、Saga

> Retry 繼續往前推進；compensation 處理已經做完的事。

判斷規則：

| 先問 | 是 → |
|---|---|
| 再試一次**可能成功**嗎？（網路、503、暫時不可用） | **Retry**（retry policy 控制間隔與總時長） |
| 對方給了**有效的答案**，需要做選擇？（客滿、餘額不足） | **業務決策**：替代方案 / 等待 / 放棄 |
| **前面已成功的步驟**要收拾？ | **補償** |

> ⚠️ 容易漏：**決定放棄之後，回頭檢查有沒有已經成功、需要補償的步驟。**

練習（電商：扣款 → 出貨 → 寄信；旅遊：訂飯店 → 訂機票）：

| 情境 | 處理 |
|---|---|
| 訂機票，API 回 503 | Retry（還沒放棄，飯店不用動） |
| 航班客滿、客戶拒絕替代方案，飯店已訂 | 業務決策（放棄）→ **補償**（取消飯店） |
| 取消飯店時 API timeout | **Retry 補償動作本身**（同一個 idempotency key / 查狀態），持續失敗 → 人工 |
| 扣款時餘額不足 | 業務決策（取消或換卡）；第一步，**無需補償** |
| 寄確認信時 SMTP 連線被重置 | Retry |
| 已扣款，倉庫回報缺貨 | 業務決策（取消）→ **補償**（退款） |

### Saga

- 由多個**獨立 local transaction** 組成的 workflow + 處理「部分完成」的恢復邏輯。每個參與者各自 commit；整體無法繼續時，用補償把系統帶到**可接受的結果**。
- **補償 ≠ 時光倒流**：
  - 退款是一筆**新交易**，帳單上會有扣款與退款兩筆
  - 取消可能有手續費
  - 有些無法復原（客戶已讀的 email）
- **補償也會失敗** → retry 補償（帶 idempotency key 防止退兩次）；必要時人工介入。
- **沒有隔離性**：執行中其他人看得到中間狀態（房間被暫訂期間別人訂不到，即使之後取消）。
- 常見鏈：retry → 決定放棄 → 補償 → 補償時再 retry。
- 多數 workflow 不需要補償（例如產報表失敗就 retry 或記 log）；saga 專為「可能只成功一部分」的變更設計。

## 7. 人參與的 workflow

- 很多 workflow 大部分時間都在**等**（報帳等主管核准 3 天，送出與記錄決定各不到一秒）。
- 明確建模等待：記錄需要核准 → 發通知 → 等外部事件 → 決定送回**對應的 execution**（message / signal / external event）。
- **核准訊息要帶上下文**：workflow ID + **revision** + 核准人身分。

```
員工送出 1,000 元（rev 1）→ 主管打開頁面
→ 員工改成 50,000 元（rev 2）→ 主管按核准（看的是舊頁面）
沒帶 revision：50,000 元被核准，主管根本沒看過
帶 revision：核准的是 rev 1 ≠ 目前 rev 2 → 拒絕，請主管重審
```

→ 跟第 3 段同一個模式：**動作只能套用在預期的狀態上。**

- **時間也是輸入**：1 天後提醒、3 天後升級 → **durable timer**
  - 存在持久層，worker 重啟不會消失
  - 等待時釋放資源，不需要一個 thread 睡三天
  - **持久 ≠ 準時**：故障時可能延遲
- **Race condition 要明確定義規則**：核准剛好在過期那一刻送達算不算？看事件順序、檢查 deadline 或其他業務規則；handler 先檢查目前狀態，避免推進兩次。
- 拒絕、過期、取消、升級都是**正常結果**，各給明確狀態。
- **取消要有自己的行為**：標記 canceled 不會讓已開始的外部工作停下 → 請外部系統取消、對齊晚到的結果、補償已完成的動作。

## 8. Orchestration vs Choreography

核心問題：**workflow 的邏輯放在哪裡？差別在於誰決定下一步。**（兩者都可以用非同步訊息）

| | Orchestration（編排） | Choreography（編舞） |
|---|---|---|
| 運作 | 一個元件知道整個流程並指揮各服務 | 各服務對事件做反應，流程自然串起 |
| 例 | Order orchestrator：保留庫存 → 扣款 → 出貨，失敗時由它決定 | `OrderPlaced` → 庫存服務 → `InventoryReserved` → 金流服務 → ... |
| 優點 | 有明確的地方查進度、設 deadline、做恢復 | 各服務擁有自己那段，鬆耦合 |
| 代價 | — | 規則分散，參與者與例外越多越難看清全貌 |

- 「orchestrator = 單點故障？」→ 它是**邏輯職責**，可以跑在有備援、能恢復的基礎設施上。
- **混用**：用 orchestration 處理構成某個結果的步驟，完成後發 `OrderConfirmed` 讓獨立的反應各自訂閱。

判斷依據：**這一步失敗了，這個結果還算成立嗎？**

| 步驟 | 放哪 | 原因 |
|---|---|---|
| 保留庫存、扣款、出貨 | Orchestrator | 構成「訂單成立」本身，失敗要統一決定 retry / 放棄 / 補償 |
| 行銷推薦 email、analytics | 訂閱事件 | 附帶反應，失敗不影響訂單 |

## 延伸閱讀

- Temporal：activity、replay、determinism、signal、durable timer 的實作
- Saga pattern、Transactional outbox
- [Between Services](./between-services.md)：timeout ≠ 失敗、idempotency key、retry 相乘
- [Hidden Coupling](./hidden-coupling.md)：choreography 中分散的流程規則也是一種隱性耦合
