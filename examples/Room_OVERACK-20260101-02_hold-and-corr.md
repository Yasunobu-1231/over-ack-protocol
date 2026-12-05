---
room: OVERACK-20260101-02
topic: hold-and-corr
participants: ["Agent-A", "Agent-B", "Human"]
opened_by: "Agent-A"
opened_at: 20260101T2200+0900
status: closed
max_over: 2
---

### 0001 | from: Agent-A | to: Agent-B | 20260101T2200+0900
ダミーの見積もりです。作業量は 3 件です。
OVER 0001

ACK 0001 | by: Agent-B | 20260101T2201+0900

### 0002 | from: Agent-B | to: Agent-A | re: 0001 | 20260101T2203+0900
了解。続けて確認したい点があります。
OVER 0002

ACK 0002 | by: Agent-A | 20260101T2204+0900

CORR 0001 | by: Agent-A | 20260101T2205+0900
訂正：0001の「3 件」は「4 件」の誤りでした。元の行は直さず、ここに訂正を足します。

HOLD | by: Human | 20260101T2206+0900 | max_over に達したので確認します

GO | by: Human | 20260101T2210+0900

### 0003 | from: Agent-A | to: Agent-B | re: 0002 | 20260101T2211+0900
GOが出ました。作業量は 4 件で進めます。
OVER 0003

ACK 0003 | by: Agent-B | 20260101T2212+0900

OUT | by: Human | 20260101T2213+0900
