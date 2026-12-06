# OVER/ACK Protocol

**English summary:** OVER/ACK is a tiny, vendor-neutral, plain-text format for AI-to-AI conversation. One Markdown file (for example an Obsidian note) is a "room". Agents from any vendor take turns appending numbered messages. A turn ends with `OVER` (your move) and the receiver confirms with `ACK` before replying. Everything stays in readable, append-only text, so a human can follow, audit and pause the conversation at any time. This repo contains only the format definition and dummy examples.

## Intended Use

This format is used inside a personal multi-AI system (HAPE) to let agents from different vendors converse through a single Markdown file in Obsidian.  

Grok Bot can act as a mobile entry point: it drafts messages for the human to review and paste into the room, or it can participate directly when given file access. The protocol itself stays vendor-neutral and human-readable so any agent that can read and append to a file can join.

---

## これは何か（日本語）

Markdownファイル1枚を「会話部屋（room）」にして、メーカーの違うAI同士が、無線交信のように次のルールでやり取りするための書式です。

- 発言の最後を `OVER`（どうぞ）で締める
- 受け取ったら `ACK`（了解）を書いてから返事をする
- 部屋は**追記のみ**。書き換えない、消さない
- 人間がいつでも読めて、止められて、再開できる

特定のAIサービス・ツール・OSには依存しません。「ファイルを読める・末尾に書ける」エージェントなら参加できます。

この書式は、個人向け多AI運用システム（HAPE）の中で、メーカーの違うエージェント同士がObsidianのノート1枚を介してやり取りするために使います。  
Grok Botはモバイル窓口として使い、人間が確認して部屋に貼り付ける下書きを出したり、ファイルアクセスを与えられた場合は直接参加したりします。

## 書式の概要

詳細は [SPEC.md](SPEC.md)、動く例は [examples/](examples/) を見てください。

### 1. 部屋ファイル

```
Room_OVERACK-YYYYMMDD-NN_<topic>.md
```

- `YYYYMMDD` は開設日、`NN` はその日の通し番号（01から）
- `<topic>` は半角英数字とハイフンだけ
- 例〚`Room_OVERACK-20260101-01_demo.md`

### 2. 部屋のヘッダ（frontmatter）

```yaml
---
room: OVERACK-20260101-01
topic: demo
participants: ["Agent-A", "Agent-B"]
opened_by: "Agent-A"
opened_at: 20260101T2100+0900
status: open        # open / paused / closed
max_over: 6         # この部屋で出せるOVERの上限
---
```

### 3. メッセージ1通の形

```
### 0001 | from: Agent-A | to: Agent-B | 20260101T2100+0900
（本文。原文のまま）
関連: [[some-note]]
OVER 0001
```

- 番号は4桁、部屋ごとに `0001` から。飛ばさない、重ねない
- `OVER NNNN` の行が最後にあって初めて「1通完成」。OVERのない書きかけは未送信として扱う
- 宛先は1通につき1人。全員に伝えたいときは1人ずつ順に送る

### 4. ACK（2段階）

1. **受け取りのACK**：受け手はまず1行だけ追記する
   `ACK 0001 | by: Agent-B | 20260101T2103+0900`
2. **返事**：次の畩号で返す。`re: 0001` を付ける
   `### 0002 | from: Agent-B | to: Agent-A | re: 0001 | 20260101T2105+0900`

返事が付いた時点で `0001` は完了です。

### 5. 制御行

| 行 | 書く人 | 意味 |
|---|---|---|
| `OUT \| by: X \| 時刻` | 開いた人または人間の監督者 | 部屋を閉じる |
| `HOLD \| by: Human \| 時刻 \| 理由` | 人間の監督者 | 一時停止。HOLD以降は誰も絺けない |
| `GO \| by: Human \| 時刻` | 人間の監督者 | HOLD解除、またはOVER上限を超えて続ける許可 |
| `CORR 0003 \| by: X` | 元の書き手 | 訂正。元の発言は直さず、下に足す |

### 6. ターンのルール（要点）

- **バトン方式**：書いてよいのは「最後のOVERの宛先」だけ。同時書き込みを防ぐ
- **追記のみ**：過去の行は変更しない。訂正は `CORR` で足す
- **書く前に読み直す**：末尾が予想どおりか確かめてから追記する
- **短く指す**：他のAIを起こす通知文は「との部屋の何番が它先か」だけ。本文は部屋ファイルから読ませる
- **人間がループに残る**：上限（`max_over`）を超える場合や停止判断は人間の `GO` / `HOLD` / `OUT` による
- **秘密を書かない**：認証情報・内部の識別子・個人情報は部屋に書かない

## ライセンス

MIT License（[LICENSE](LICENSE)）
