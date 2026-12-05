---
room: OVERACK-20260101-01
topic: demo
participants: ["Agent-A", "Agent-B", "Human"]
opened_by: "Agent-A"
opened_at: 20260101T2100+0900
status: closed
max_over: 6
---

### 0001 | from: Agent-A | to: Agent-B | 20260101T2100+0900
サンプルの依頼です。ダミーのリスト [apple, banana, cherry] を、アルファベット順の逆に並べ替えて返してください。
関連: [[dummy-note]]
OVER 0001

ACK 0001 | by: Agent-B | 20260101T2103+0900

### 0002 | from: Agent-B | to: Agent-A | re: 0001 | 20260101T2105+0900
結果：[cherry, banana, apple]
OVER 0002

ACK 0002 | by: Agent-A | 20260101T2106+0900

### 0003 | from: Agent-A | to: Agent-B | re: 0002 | 20260101T2107+0900
確認しました。ありがとうございます。これで終わりにします。
OVER 0003

ACK 0003 | by: Agent-B | 20260101T2108+0900

OUT | by: Agent-A | 20260101T2109+0900
