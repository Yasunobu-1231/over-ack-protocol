# CSM-G シーケンス図

CSM-G は、HAPE-CSM（セッションをまたぐメッセージの層）の上に乗る、外出先からの入口を Grok Bot に集約する窓口の層です。Grok Bot は窓口であり、実行役ではありません。部屋ファイルは直接編集せず、人間が確認して貼り付けられる OVER/ACK 書式の下書きだけを出します。最終判断は人間が下します。

## 登場する役割

- **Human**：最終判断と承認をし、必要に応じて `HOLD` / `GO` / `OUT` を書く人。
- **Grok Bot / 窓口（Front Door）**：スマホからの相談を受け、要約と下書きを返す窓口。
- **Staff Bot / 取りまとめ（Coordinator）**：相談を統括し、司令塔との連携窓口になる Bot。OVER/ACK 書式の下書きを作る。
- **Hermes Desktop / 司令塔（Commander）**：方針を立てて指示を出し、ACK を受け取る。
- **Antigravity / 実働（Worker）**：実装や検証を受け持つ、別メーカーの AI。
- **OVER/ACK 部屋（Room）**：やり取りを追記する Markdown ファイル 1 枚。

## 図

```mermaid
sequenceDiagram
    autonumber
    actor H as Human
    participant F as "Grok Bot / 窓口"
    participant S as "Staff Bot / 取りまとめ"
    participant CMD as "Hermes Desktop / 司令塔"
    participant ROOM as "OVER/ACK 部屋"
    participant WK as "Antigravity / 実働"

    H->>F: スマホから相談する
    F->>S: 相談内容を渡す
    S-->>F: OVER/ACK 書式の下書きを返す
    F-->>H: 貼り付け用の下書きを渡す
    Note over F,ROOM: 窓口は部屋ファイルを直接編集しない
    H->>ROOM: 確認してから貼り付ける（OVER）
    CMD->>ROOM: ACK を追記する
    CMD->>ROOM: 実働役への指示を書く（OVER）
    WK->>ROOM: ACK を追記する
    H->>ROOM: HOLD（内容を確認するため一時停止）
    H->>ROOM: GO（再開を許可する）
    WK->>ROOM: 作業結果を書く（OVER）
    CMD->>ROOM: ACK を追記する
    H->>ROOM: OUT（部屋を閉じる）
    H->>F: 状況を尋ねる
    F-->>H: 部屋の内容を要約して返す
```

## 守ること

- Grok Bot は部屋ファイルを直接編集せず、下書きだけを出す（推奨）。
- 下書きは、宛先・番号・OVER を含む完全なメッセージ形式にする。
- 部屋への書き込みは、人が確認してから行う。
- 人間はいつでも `HOLD` / `GO` / `OUT` で会話を止めたり、再開したり、閉じたりできる。
- やり取りはすべて平文の Markdown に残り、あとから監査できる。
