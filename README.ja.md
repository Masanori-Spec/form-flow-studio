# FormFlowStudio 条件フォーム検証

**開発版0.1.0（実ブラウザゲート未完了。正式版ではありません）。** [English](README.md) · [MIT](LICENSE)

架空の業務フォーム設計・QA向け。有限候補・条件表示・必須・非表示保持/消去を定義し、模擬操作、保存版固定、期待ケース、候補版の構造差・有限網羅差・再現証人、非破壊履歴復旧を統合する無料ローカルデスク。実回答、個人情報、実送信、外部サイト、任意JavaScriptなし。

## 起動

[FormFlowStudio-v0.1.0.zip](FormFlowStudio-v0.1.0.zip) を取得して展開し、**展開後のFormFlowStudioフォルダ内**でPython 3.11以上を使い起動。

```sh
python -m formflow.server --db form-flow-studio.sqlite3 --port 8790
```

http://127.0.0.1:8790 を開きます。実行時の外部通信・アカウント・課金は不要。

リポジトリ全体を取得後に照合・展開する場合：

```sh
python verify_bundle.py FormFlowStudio-v0.1.0.zip SHA256SUMS --extract formflow-extracted
cd formflow-extracted/FormFlowStudio
python -m formflow.server --db form-flow-studio.sqlite3 --port 8790
```

新しい展開先を指定。[外部SHA-256](SHA256SUMS)と全member manifest、パスを検証。暗号学的な配布元証明ではありません。

## 合成デモ

基準V1はWRAP非表示時の保持、候補版は消去。NOTEの必須条件とQTY上限も変更。同じ7操作の非表示→再表示を両版で再現すると、V1は値を復元し、候補はWRAPが空欄、NOTEは隠れたまま。保存ケースによる回帰検証と有限単回入力マトリクス405列/差93列で比較。単回網羅では複数回の切替を検証しないため、繰返しの操作は別ケースに保存します。

項目設計、版固定、構造差と観測差の区分、再現証人、保存期待の比較、履歴検証・JSON/CSV・過去revision分岐まで対応。送信候補を表示するだけで実送信なし。

SurveyJS、JSON Forms、Form.ioにも成熟した条件フォーム機能があります。本作は有限条件モデル・版差の再現と独立検証・ローカル復旧に絞り、互換性・独占機能・現場需要を主張しません。

## 検証

28 unittest 合格（実HTTP/SQLite含む）、独立600操作列×2表現/10,798状態frame、独立150版ペア/10,995単回操作列の全比較、coverage/分類数/最短証人まで一致。クラウドに実Chromiumバイナリがなく、実ブラウザ試験は未実施。[CI workflow](.github/workflows/verify.yml)で正確な配布ZIP・改変拒否・抽出後試験・公式Playwright Chromiumを標準Ubuntu無料runnerにて検証予定。正式版にはCI成功が必要です。

日英README、合成JSONバックアップ・設計・テストはZIP内。MIT。汎用基盤はGearTurnaround/QualityTraceDesk/MilestoneReforecast MITから改変。
