# system-design-note

System design 學習筆記：耦合、可靠性、分散式系統與架構邊界。

## Index

- [Hidden Coupling](./hidden-coupling.md)：架構圖看不到的依賴，以及五個檢視面向與六種類型
- [Observability Basics](./observability-basics.md)：logs / metrics / traces 是同一串 event 的三種投影，以及 cardinality、sampling、alerting、dashboards
- [Between Services](./between-services.md)：架構圖箭頭裡的系統，包括 timeout ≠ 失敗、deadline 預算、retry 相乘、connection pool 耗盡、DNS 與連線生命週期
- [Workflows & Durable Execution](./workflows-durable-execution.md)：超越 request-response 的長流程，包括狀態機、replay 與 determinism、idempotency、retry / 補償 / saga、人參與的等待、orchestration vs choreography
- [Domain-Driven Design (DDD)](./domain-driven-design.md)：建模問題 vs 工具問題，包括 Bounded Context 與 Context Map、Ubiquitous Language、Aggregate、Entity / Value Object、Domain Event、Repository、常見陷阱，以及 DDD 與微服務的關係
- [Fanout & Fan-in](./fanout-fanin.md)：工作怎麼分散與匯合，包括 scatter-gather 與 result contract、關卡 vs 備援、tail latency、聚合的分組與去重、backlog 與 hot key、backpressure、分層匯總
