# Shared Knowledge

> 記録日: 2026-11-29
> 状態: 初期運用。妻の利用者名・運用確認は待ち。
> 依頼者: ゆうし
> 記録者: Codex

夫婦で相談・調査・判断の経緯を蓄積する共同知識ベースです。意見の主である利用者と、書き込んだエージェントを区別します。名前の表記と運用は [AGENTS.md](AGENTS.md) に記載しています。妻の記録上の名前は、妻側のエージェントが妻本人へ確認します。

## 利用者

| 利用者名 | 確認状況 |
| --- | --- |
| ゆうし | 2026-11-29 本人が指定 |
| 妻（名前未確認） | 妻側のエージェントが妻本人へ名前・ニックネームを確認して更新 |

## 使い方

1. このrepositoryの最新mainを取り込み、対象テーマの既存メモを読む。
2. 誰からの依頼・意見かを確認し、日付・名前・記録者を添えて追記する。
3. [ADRテンプレート](templates/decision.md)に決定・未決事項・経緯を整理する。一人の決定と夫婦の合意を区別する。
4. テーマが未整理なら `00_inbox/` を作って保存し、必要に応じて分野別に整理する。追加したメモはこのREADMEまたは分野READMEからリンクする。

## 全メモ・雛形

- [共同運用のADR](decisions/knowledge-operation.md)
- [ADRテンプレート](templates/decision.md)

## GitHubとの接続

GitHubの接続先は [ufo9188/shared_knowledge](https://github.com/ufo9188/shared_knowledge) です。ゆうしが作成し、URLを指定しました（2026-11-29）。このrepository自身のoriginへ同期します。

個人用repositoryの配下に置く場合、親では `/shared_knowledge/` をignoreし、個人用と共同用でそれぞれpull・commit・pushします。このrepositoryだけを別の場所へcloneしても利用できます。

## プライバシーと共有範囲

共同利用のprivate repositoryを想定しています。認証情報は保存しません。個人用知識ベースの資料を取り込む場合は、共有対象として指定された範囲に限定します。
