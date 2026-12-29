# Agent 4 — BPMN and Diagrams

## Этап 4. Диаграммы процесса и статусов

### Новый процесс заморозки (TO-BE)

```mermaid
flowchart TD
    subgraph CLIENT["Клиент (Mobile App)"]
        C1[Нажатие «Заморозить платёж»]
        C2[Просмотр ошибки]
        C3[Получение Push / СМС об успехе]
    end

    subgraph BACKEND["Бэкенд BNPL"]
        B1[Блокировка договора<br/>защита от Race Condition]
        B2{Idempotency-Key, скоринг C1–C4<br/>и тайминг >= 24ч<br/>Asia/Tashkent пройдены?}
        B3[Расчёт комиссии<br/>MAX 25 000 сум; 3%]
        B4[Запрос на списание комиссии]
        B5{Биллинг успешен?}
        B6[Запуск Rollback<br/>до 3 ретраев возврата]
        B7[Создание инцидента]
        B8[Договор остаётся ACTIVE]
    end

    subgraph GATEWAY["Платёжный шлюз (Uzcard/Humo)"]
        G1{Статус списания}
        G2[CHARGED]
        G3[INSUFFICIENT_FUNDS]
        G4[Возврат комиссии]
        G5[REFUNDED]
        G6[REFUND_FAILED]
    end

    subgraph BILLING["Биллинг и Уведомления"]
        L1[Каскадный сдвиг графика на +7 дней]
        L2{Сдвиг выполнен?}
        L3[Смена статуса на FROZEN<br/>отключение пеней]
        L4[Отправка Push и СМС]
    end

    C1 --> B1
    B1 --> B2
    B2 -->|Нет| C2
    B2 -->|Да| B3
    B3 --> B4
    B4 --> G1
    G1 -->|Да, CHARGED| G2
    G1 -->|Нет, INSUFFICIENT_FUNDS| G3
    G3 --> C2
    G2 --> L1
    L1 --> L2
    L2 -->|Да| L3
    L3 --> L4
    L4 --> C3
    L2 -->|Ошибка / таймаут| B5
    B5 -->|Нет| B6
    B6 --> G4
    G4 -->|Успех| G5
    G4 -->|Ошибка| G6
    G5 --> B8
    G6 --> B7
    B7 --> B8
    B8 --> C2

    style C3 fill:#c8e6c9,stroke:#2e7d32,color:#000
    style L4 fill:#c8e6c9,stroke:#2e7d32,color:#000
    style L3 fill:#c8e6c9,stroke:#2e7d32,color:#000
    style C2 fill:#ffcdd2,stroke:#c62828,color:#000
    style G3 fill:#ffcdd2,stroke:#c62828,color:#000
    style G6 fill:#ffcdd2,stroke:#c62828,color:#000
    style B6 fill:#ffcdd2,stroke:#c62828,color:#000
    style B7 fill:#ffcdd2,stroke:#c62828,color:#000
    style B8 fill:#ffcdd2,stroke:#c62828,color:#000
```

### Как меняется статус договора

```mermaid
stateDiagram-v2
    [*] --> ACTIVE : Договор оформлен, 1-й взнос оплачен
    ACTIVE --> FROZEN : Успешная заморозка (график +7 дней, пени отключены)
    FROZEN --> ACTIVE : Сдвинутый платёж оплачен в срок
    FROZEN --> OVERDUE : Не оплачен в новую дату + 3 ретрая списания
    ACTIVE --> OVERDUE : Плановый платёж не оплачен в срок без заморозки
    OVERDUE --> ACTIVE : Просрочка и пени полностью погашены
    ACTIVE --> CLOSED : Все платежи по графику выплачены
    CLOSED --> [*]
```

### Как системы обмениваются сообщениями

```mermaid
sequenceDiagram
    autonumber
    actor K as Клиент (Mobile App)
    participant B as Бэкенд BNPL
    participant PG as Платёжный шлюз (Uzcard/Humo)
    participant BL as Биллинг
    participant N as Сервис уведомлений

    K->>B: Нажимает «Заморозить»
    activate B
    Note over B: Блокировка записи договора в БД (защита от Race Condition)
    B->>B: Проверка Idempotency-Key
    B->>B: Проверка скоринга C1–C4 и тайминга (>= 24ч, Asia/Tashkent)

    alt Проверка не пройдена
        B-->>K: 422 Unprocessable Entity (текст причины)
    else Проверка пройдена
        B->>B: Расчёт комиссии MAX(25 000; 3%)
        B->>PG: Запрос на списание комиссии
        alt Списание отклонено (например INSUFFICIENT_FUNDS)
            PG-->>B: Отказ
            B-->>K: 502 Bad Gateway (договор остаётся ACTIVE)
        else Комиссия списана (статус CHARGED)
            PG-->>B: CHARGED
            B->>BL: Каскадный сдвиг графика на +7 дней
            alt Биллинг успешен
                BL-->>B: OK
                Note over B: Договор → FROZEN, счётчик заморозок = 1
                B->>N: Отправка Push / СМС
                B-->>K: 200 OK
            else Ошибка или таймаут биллинга
                BL-->>B: Error / Timeout
                Note over B: Rollback: до 3 авторетраев возврата комиссии
                B->>PG: Возврат комиссии (ROLLBACK_PENDING)
                alt Возврат успешен
                    PG-->>B: REFUNDED
                else Возврат не удался
                    PG-->>B: REFUND_FAILED
                    Note over B: Создание инцидента
                end
                Note over B: Договор остаётся ACTIVE
                B-->>K: 500 Internal Error (предложить повторить)
            end
        end
    end
    deactivate B

```
