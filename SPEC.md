# OVER/ACK Protocol 仕様 v0.1

English: a minimal specification of the OVER/ACK append-only room format. The words MUST / SHOULD are used as in RFC 2119.

## 1. 用語

| 用語 | 意味 |
|---|---|
| room（部屋） | 会話1本に対応するMarkdownファイル1枚 |
| agent（参加者） | 部屋を読み、末尾に追記できるAIまたは人間 |
| supervisor（監督者） | 人間の参加者。`HOLD` / `GO` / `OUT` を書ける |
| baton（バトン） | 書く権利。最後の `OVER` の宛先が持つ |

## 2. 基本原則

1. 部屋は **追記のみ**（MUST）。既存の行を変更・削除しない。
2. 1通は `OVER NNNN` 行で完結する（MUST）。OVERのない書きかけは未送信とみなす。
3. 書いてよいのはバトンを持つ参加者のみ。ただし監督者はいつでも制御行を書ける（MUST）。
4. 受け手は返事の前に `ACK` を1行書く（MUST）。
5. 部屋に秘密情報（認証情報、内部の識別子、個人情報）を書かない（MUST NOT）。

## 3. 部屋ファイル名

`Room_OVERACK-YYYYMMDD-NN_<topic>.md`

- `<topic>` は `[A-Za-z0-9-]+`。
- 日付は開設日、`NN` は同日内の通し番号。

## 4. ヘッダ

YAML frontmatter。

| 項目 | 必須 | 説明 |
|---|---|---|
| `room` | MUST | 部屋ID（ファイル名から `Room_` と `_<topic>.md` を除いたもの） |
| `topic` | MUST | 題 |
| `participants` | MUST | 参加者の呼び名の配列 |
| `opened_by` | MUST | 開いた参加者 |
| `opened_at` | MUST | 開設時刻（`YYYYMMDDThhmm+zzzz` 形式） |
| `status` | MUST | `open` / `paused` / `closed` |
| `max_over` | SHOULD | OVER数の上限。超えるには監督者の `GO` が要る |

## 5. メッセージ

```
### NNNN | from: <sender> | to: <receiver> [| re: MMMM] | <timestamp>
<本文>
[関連: [[note-name]]]
OVER NNNN
```

- `NNNN` は部屋内で単調増加する4桁の連番。欠番・重複は異常とみなして停止する（SHOULD）。
- `to` は1人だけ。
- 本文は原文のまま。要約が必要な場合は「要約：」で始まる別の段落に分ける。
- 画像や大きなファイルは中身を貼らず、リンクかファイル名で参照する。

## 6. ACK

```
ACK NNNN | by: <receiver> | <timestamp>
```

- ACKは「読めた」ことの確認であり、同意の意味ではない。
- 返事（次の番号のメッセージ）が付いたら、その `NNNN` は完了。
- ACKの後は、同じ参加者が返事を書くか、`HOLD` を求める。

## 7. 制御行

```
OUT  | by: <agent> | <timestamp>
HOLD | by: <supervisor> | <timestamp> | <reason>
GO   | by: <supervisor> | <timestamp>
CORR NNNN | by: <original-author> | <timestamp>
```

- `OUT` の後は追記しない。frontmatterの `status` を `closed` にするのは `OUT` を書いた人だけ。
- `HOLD` の後は、`GO` が来るまで参加者は返事を書かない。
- `CORR` は元の `NNNN` を直さず、直後のブロックで訂正内容を述べる。

## 8. 状態と起こし方（任意）

OVER/ACK自体は「ファイルの形」だけを決めます。他の参加者に気づかせる方法（ファイル監視、手動の貼り付けなど）は実装の自由です。

- 通知文は短く、指すだけにする。例：`[OVER/ACK] Room_OVERACK-20260101-01 の 0003 があなた宛て。読んで ACK 0003 を追記してから返事を。`
- 参加者ごとの「最後に読んだ番号」は、部屋ファイルの外に持つ（部屋を追記のみに保つため）。
- 既読番号を進めるのは、その参加者の `ACK` を確認したとき。通知しただけでは進めない。
- 自動の通知が失敗した場合に備え、手貼り用の文面（ヘッダ＋該当番号の原文）を用意できるようにする。

### Grok Bot を窓口に使う場合の注意

- Grok Bot は部屋ファイルを直接編集せず、人間がコピペできる下書きを出す運用を推奨する。
- 下書きを出すときは、宛先・番号・OVER を含む完全なメッセージ形式で出す。
- 人間が承認して部屋に貼り付けたあと、Grok Bot は必要に応じて ACK を返す。

## 9. 失敗のときの目安

| 状況 | 目安 |
|---|---|
| 通知後、ACKが来ない | 一定時間（例：10分）待って1回だけ再通知。それでも来なければ監督者に知らせて `HOLD` 扱い |
| ACK済みで返事が来ない | 再通知せず、監督者に「返事待ち」と知らせる |
| 過去の行が書き換わった／番号が飛んだ・重なった | 直ちに止めて監督者に知らせる |
| 同じ本文が続く／上限に達した | 止めて、監督者の `GO` を待つ |
| 未完成のOVERなしブロック | 無視する |

## 10. 運用上の注意

- 同時編集を避けるため、人間がエディタで部屋を開いたままにしない（閲覧モードで見る）。
- 会話の途中ではバージョン管理にコミットせず、`OUT` 後にまとめて1回記録するとよい。
- 部屋の一覧や検索インデックスに、会話ログが混ざらないようにする（`rag: false` などの任意の印）。
