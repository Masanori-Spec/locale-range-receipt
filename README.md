# LocaleRangeReceipt｜言語タグ選択の変更前点検票

[配布ZIPをダウンロード](./LocaleRangeReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


多言語の説明書、画面、資料などを Java の言語タグで選択する工程向け。旧版で選ばれた配布物が、新版のタグ有効/無効や検索方法の変更だけで別の配布物に切り替わることがあります。言語タグの大文字小文字だけが違う場合も、実際に返る綴りや配布物IDが変わり得ます。

このツールは、利用者が明示した有限要求について **旧版を維持したい要求の結果（ID、タグの正確な綴り、順序、成功/拒否）を復元し、それ以外の要求には新版の結果を維持**するための最小編集を、許可済みの候補セルだけから探索します。実際の Java Locale.lookupTag / Locale.filterTags を呼びます。翻訳文の生成や言語の意味の推測を行うものではありません。

## すぐ試す

Python 3.10+ 標準ライブラリと、java コマンドで利用できる JDK 21（ソースファイル実行対応）が必要です。検証済みは CPython 3.12.16 / 3.13.5 と OpenJDK 21.0.13.1。追加パッケージ、アカウント、通信、有料サービス不要。ZIP 展開後のフォルダーで、まだ存在しない出力名を使います。

    python locale_range_receipt.py audit examples/02-negative-auto-trigger/old.tsv examples/02-negative-auto-trigger/candidate.tsv examples/02-negative-auto-trigger/cases.json examples/02-negative-auto-trigger/controls.json my-receipt.json

    python locale_range_receipt.py apply examples/02-negative-auto-trigger/old.tsv examples/02-negative-auto-trigger/candidate.tsv examples/02-negative-auto-trigger/cases.json examples/02-negative-auto-trigger/controls.json my-receipt.json my-repaired.tsv

    python locale_range_receipt.py consume my-repaired.tsv examples/02-negative-auto-trigger/cases.json my-native.json

    python locale_range_receipt.py undo my-repaired.tsv my-receipt.json my-restored.tsv

例の旧版では de-DE の資料だけが対象です。候補版では AUTOSELECT モードが、重み0の fr-* を含んだ優先リストでも拡張フィルタに切り替わり、de-Latn-DE も対象になることがあります。対象要求を戻しつつ、別の検索要求を保持する1編集を確認できます。

他の例：
- 01: de-AT の lookup が de に切り詰められる。無効な de を1セルで有効化。
- 07: 同じ変更は別の一覧要求を変えるので HOLD。対象だけを見た判断を拒みます。
- 08: タグ有効化とフィルタモード変更の2編集が必要。
- 09: DE-de と de-DE の表記上の一致でも、実際の選択先・綴りを区別。
- 10: 1編集で成立する解が2通り。決定規則と最小解数を明示。
- 12: 最小1編集だが予算0なので HOLD。
- 23: MAP で重み0の *-CH が * に広がり、一覧全体が消え得る。
- 26: 許可済み10セル全部が必要なため、1024状態を検査。

## 入力

UTF-8 TSV。空行・# から始まる注釈可。行の並び順がカタログの順序。タグIDとタグの完全な綴りはそれぞれ一意（大文字小文字のみ違う綴りは別行可）。on は候補集合へ参加、off は非参加。安定IDは旧版・新版で同じ資料を意味するように利用者が割り当てます。

    # 各列は TAB 区切り
    tag	a	de-DE	on
    tag	b	de-Latn-DE	on
    tag	c	de	off
    route	list	auto
    route	pick	lookup

各 route は検索方法を指定します。lookup は単一選択、他は一覧です。auto、extended、map、ignore、reject は Java Locale.FilteringMode の対応するモード。旧・新版で route ID と lookup/一覧の種類は一致させます。タグ行は追加・削除・順変更済みでも構いません（このツール自身は追加・削除・並替えません）。

cases.json:

    [
      {"id":"r1","route":"list","ranges":[["de-DE",1000],["fr-*",0]],"restore":true},
      {"id":"r2","route":"pick","ranges":[["de-AT",1000],["en",500]],"restore":false}
    ]

ranges は優先順、重みの整数千分率（1000=1、0=除外）、重みの降順。同重みでは記載順。言語タグ文字列に対して Locale.LanguageRange コンストラクタを使用し、LanguageRange.parse の IANA 同義語の自動展開は行いません。実 HTTP ヘッダーの処理ではありません。restore=true の行は旧出力が目標、false は新版出力が目標。少なくとも1行は true。

controls.json:

    {
      "max_edits": 1,
      "edits": [
        {"kind":"route","id":"list","to":"ignore"},
        {"kind":"tag","id":"c","to":"on"}
      ]
    }

候補ファイルの既存セルへの、利用者が許可した1種類の変更先のみ。kind=tag は on/off、kind=route は一覧モード間の変更。lookup と一覧の相互変換は禁止。言語タグの変更や自動同義語追加は行いません。全許可セルの部分集合を探索し、成立する編集数が最少のものを選択。同数では候補TSVで先に現れるセルの索引列の辞書順。予算超過・成立不能は HOLD。全状態数、最小編集数（不成立時 null）、最小解数、対象復元を満たすが保護に違反した状態数を記録します。

## レシートと挙動

- 各要求の old / candidate / wanted / result。matches は ordered list の {id,tag}。lookup の該当なしは空リスト。filter の正当な空結果も空リストですが kind で区別。REJECT モードによる例外は rejected（一般の空結果とは違う）。旧版が rejected なら、明示された復元要求ではその状態も目標になります。品質合格の宣言ではありません。
- Java は一覧の基本/拡張照合、マッピング、無視、拒否などで結果が変わります。重み0の範囲もフィルタモード切替の原因となり、一覧の除外と lookup の除外では処理が異なります。lookup は優先範囲を短縮し、ワイルドカードや1文字拡張子を扱います。大文字小文字を区別せず照合する一方、返る綴りや順番を保つケースがあるため、結果の集合だけを比較しません。実装依存の末尾ワイルドカードなどは検証JDKの観測値です。
- audit は JSON レシートのみ作成（READY=0、HOLD=3）。apply は4入力から同じJDKで全計画を再計算し、レシートのバイト一致を要求。成功時だけ新TSVを独占作成。変更対象行の最終セルだけを編集、注釈・非編集セル・LF/CRLF混在・終端改行有無を保持。undo は出力SHA-256・元候補エスクロー・変更セル検証・再パッチ一致を要求し、新ファイルへ候補の元バイト列を復元。consume は独立して現プロファイルと要求の実JDK結果を出力。既存出力は上書きしません。不正/対象外/JDK/I/O/整合性エラー=2。
- 最大32タグ、16 route、24要求、各12範囲、8サブタグ、10編集、1024状態、入力各128,000 B、ネイティブ一意照会26,000件/入力24 MB、Javaタイムアウト180秒。ASCIIタグ・範囲の限定字句形状を検証し、IANA登録や完全なBCP47構文、拡張子の意味は検証しません（合成の境界例も許す）。Java固定ソースのみ実行し、入力はデータとして渡します。

Java API の使用法に限定。実際のアプリの言語選択、HTTPコンテントネゴシエーション、ICU/ブラウザ、ResourceBundle/gettext、翻訳品質、言語の正しさ、出力配布物の実コンテンツは保証しません。範囲外の要求、別JDKの実装差、任意タグ改名、優先リスト編集、カタログの並替え、意味的同値は探索対象外です。個人情報・実ユーザーの選好・本番設定・秘密を含まない合成/非機密データでご利用ください。レシートには元TSVと要求が含まれ、署名や改竄防止の証明書ではありません。途中の書込失敗や停止をまたぐトランザクションは保証しません。

## 検証

196契約、672要求、3678状態、20,301状態×要求、16,196の実JDK一意照会と別の14,400照会の密な境界組合せで独立オラクルに一致。122 READY/74 HOLD、269保護違反状態、22非ゼロ編集復元、230保護要求、4件の小文字化したタグ列が同じなのに結果が異なる事例。2種類のPythonで同一結果。実CLI合成例34、23 READY/11 HOLD、91回の実JDK consume、191要求を照合し23件の完全復元。詳細は METHODS.md と verification/*.json。実利用者需要と別JDK・Windows/macOSは未検証。

MIT License。英語版 README.en.md。
