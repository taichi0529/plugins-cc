# 個人ワークフロー plugin 化 + PROGRESS.md 運用 — 引き継ぎ資料

作成: 2026-07-13 / 作成元セッション: 非公開リポジトリでの設計議論
想定読者: **別プロジェクトで本設計を実装・テストする Claude Code セッション** (人間 = 太一さん)

---

## 0. この資料の目的と使い方

プロジェクト A / B で運用している「複数 issue 一括 + ループ実行」ワークフローを、
(a) **PROGRESS.md による状態永続化 (hook 強制)** と (b) **汎用 skill 群の plugin 化** の 2 本立てで
リポジトリ非依存の個人 plugin に切り出す。本資料はその**確定済み設計の全量**である。

- 設計判断は §2 に集約済み。**蒸し返さずにそのまま実装する** (変更が必要ならユーザーに確認)。
- 実装順は §10 のテスト計画の Phase 順に従う (フック単体 → skill → 並列 → マルチレビュアー)。
- 元になる skill ファイルは プロジェクト A のリポジトリ内にある (§12)。同一マシンなら**読み取り専用で参照可**。
  A/B リポジトリのファイルは編集しないこと。

---

## 1. 背景と動機

- ユーザーの運用: `/implement-issue N` (内部ループ・自己診断式) と `/run-epic N` (worktree 並列) で
  複数 issue をまとめて処理する。セッションは長時間化し compaction が頻発する。
- 課題 1: compaction / セッション切断をまたぐと「plan との乖離・失敗アプローチ・次の一手」が失われる。
  進捗の事実 (何をコミットしたか) は git / gh から自己診断で復元できるが、**判断の文脈**は復元できない。
- 課題 2: skills を A → B に手作業移植している (docs/hygienist.md が移植指示書)。
  skill のバグ修正のたびに移植メモが増える。plugin 一本化で「修正 1 コミット → 全リポジトリ反映」にしたい。
- 調査結論 (§13 に出典): 「節目で状態をファイルに書き出す」は Anthropic 公式の long-running agents
  ハーネス (claude-progress.txt + セッション終端の commit + progress 更新の義務化) や OpenAI の
  PLANS.md (every stopping point) と同型の確立手法。**最大の失敗モードは staleness** (更新を別チョアに
  すると必ず腐り、エージェントが古いメモを信じる)。対策は「更新をコミット/ターン終端に hook で強制」。

外部から貰った意見 (採用済み・§2 の判断のベース):

> 着手前の plan ファイル (受け入れ条件込み) + issue 完了ごとに PROGRESS.md 追記を Stop hook か
> コミット hook で強制、が最小構成。マージ後の記録は plan と結果の差分が大きかった場合だけで十分。
> 毎回書くと形骸化する。

---

## 2. 確定済み設計判断 (Decision log)

| # | 判断 | 理由 |
|---|---|---|
| D1 | 着手前の plan ファイルは**作らない**。plan と受け入れ条件は GitHub issue 本文が正。複数 issue 一括なら EPIC のチェックボックスが feature list | issue と plan ファイルの二重管理は bit-rot の元 |
| D2 | PROGRESS.md は**リポジトリルート・gitignore** (コミットしない) | PR diff ノイズゼロ・並列 worktree で conflict しない・永続価値のある学びは memory / ADR / issue コメントへ昇格させるので使い捨てでよい |
| D3 | PROGRESS.md は**上書き層 (現在地) + 追記層 (ログ、直近 10 件トリム)** の二層 | 純追記型はコンテキスト圧迫、純上書き型は学びが消える |
| D4 | 更新は**フックで強制** (PostToolUse の commit 検知が主、Stop がバックストップ) | 「更新を別チョアにすると必ず腐る」への構造的対策 |
| D5 | マージ後の記録は**乖離が大きい時だけ**。ADR は実装 PR に同梱が基本。マージ後に気づいた分は memory か issue コメント、ADR 単独 PR は最終手段 | docs-only PR を増やさない (ユーザー明示要望) |
| D6 | plugin に入れるのは**汎用ワークフロー層のみ**: implement-issue / run-epic / create-issue + PROGRESS フック 3 本 | plugin を「モバイル用」でなく「ループ運用そのもの」にし、どのリポジトリでも使えるようにする |
| D7 | **iOS/Android 固有 skill は plugin に入れない** (android-s3-deploy / ios-s3-ota-deploy / deploygate-deploy / eas-production-build は各リポジトリ残留) | ユーザー明示指示 |
| D8 | code-review-project (Gotcha リスト含む) もリポジトリ残留。plugin 版 implement-issue は「リポジトリに project 用 review skill があればそれ、無ければ公式 `/code-review`」のフォールバック式 | Gotcha はリポジトリの実害蓄積そのもの |
| D9 | レビューは**マルチレビュアー対応**: codex / grok が指定されていればそれでもレビューする (§8) | ユーザー明示要望 |
| D10 | フックは**PROGRESS.md がリポジトリルートに存在する時だけ動く** (無ければ即 exit 0)。plugin はグローバル install、有効化は `touch PROGRESS.md` で opt-in | 全リポジトリで無差別発火させない |
| D11 | run-epic の並列 worktree では**子エージェントに PROGRESS.md を触らせない** (gitignored なので worktree に存在しない = D10 により子ではフック不発)。進捗は EPIC issue のチェックボックス + 親セッションの PROGRESS.md に集約 | 単一状態ファイルは並列の merge conflict 温床 |
| D12 | 書いてよいのは **git / issue に無い情報だけ**: plan との乖離・失敗アプローチと理由・ハマりどころ・次の一手。「何を変更したか」は git log にあるので書かない | 重複情報は token の無駄 + staleness 面積の拡大 |
| D13 (v0.5.0) | リポジトリ設定は `.claude/workflow-cc.json`(単一ファイル + `scopes[]` path-scope)のみ。旧 `.claude/workflow.json` は**廃止・読まない**(リネームで移行、検出時は案内)。repo-wide (baseBranch/trustCI) は起動時、scope 依存 (gates/reviewers/dodFiles) は**ゲート実行直前に変更ファイル集合から**二段階解決 | モノレポで app / backend 担当の gates が単一フラットファイルを取り合う衝突の解消。プラグイン名前空間のファイル名で他ツールとの衝突も回避。単一ファイルはディレクトリ分割案より LLM 実行の失敗面が狭い (Codex/Grok 両レビュー一致)。フォールバック分岐を持たないことで解決規則を単純化 (ユーザー判断で切り捨て) |
| D14 (v0.5.0) | run-epic は既定直列のまま、`parallel=N` opt-in で wave 並列。独立判定は**明示宣言のみ** (`depends on:` + `Target scope`、LLM の内容予測は不使用)。依存はコード依存として ready-set 方式 (依存先の merge を待ち、同一実行内で wave 間にコードを流さない)。並列度は個人・マシン都合のため設定ファイルに入れず引数で指定 | 独立 Sub-issue の待ち時間削減。auto-merge しない以上 wave 間で成果は流れないという事実に設計を合わせる (stacked PR は複雑すぎるため不採用)。宣言なし issue は保守的直列で後方互換 |
| D15 (v0.6.0) | run-epic の `model=<名>` 引数で**子エージェントの spawn にだけ**モデルを指定可 (省略時はセッションモデル継承)。値の allowlist は SKILL に持たずパススルー、spawn 拒否時はフォールバックせず停止。設定ファイルには入れない | モデル選択は個人のコスト許容度の問題 (D14 の並列度と同じ理由)。allowlist を持つと harness 側のモデル追加のたびに SKILL 更新が必要になる。無断フォールバックは「指定したモデルで動いた」という前提を裏切るため禁止 |
| D16 (v0.7.0) | implement-issue は**最初の PR 作成前に 1 回** code-simplifier plugin の `/simplify` を実行してから PR を作る (Step 3.5)。simplify 後は解決済みゲートを再実行して pass 必須。PR 作成後の修正ループでは再実行しない。skill が環境に無い / docs-only の場合は skip して最終報告に明記 (fail-open) | レビュー前に機械的な整理を済ませ、レビュー指摘を本質的な問題に集中させる。PR 後に再実行するとレビュー対応 diff が膨らみ採否検証が難しくなる。fail-open は D10 と同じ思想 (環境依存の追加要素で本体のループを止めない) |
| D17 (v0.9.0) | implement-issue は `/simplify` (Step 3.5) の直後・**最初の PR 作成前**に公式 `/security-review` を実行し (Step 3.6)、**HIGH / MEDIUM 未対応 0 件になるまで PR を作らない**。Step 5 の project フォールバックでは `/security-review` を再実行しない (前倒しによる二重実行の廃止)。ただしレビュー対応でセキュリティに敏感な変更を加えた場合は Step 3.6 を再実行。docs-only / skill 不在は skip して最終報告に明記 (fail-open) | 脆弱性・シークレットを **push 前**に検出する (PR 後の指摘は公開済みコードへの後追い)。simplify で整理済みのコードに対して 1 回で済ませ、Step 5 との二重実行コストを削る。fail-open は D10 / D16 と同じ思想 |
| D18 (v0.9.0) | 検証の重複を削減: (1) Step 5 の再レビューは**初回フル・2 回目以降は差分照合モード** — 前ラウンドで指摘を出したレビュアーだけに「前回指摘リスト + 修正 diff (`git diff <前回SHA>...HEAD`)」を渡し、解消判定 + 修正 diff 内の新規問題だけを見させる (修正 diff が前ラウンド diff の 5 割超ならフルに戻す)。(2) run-epic 子の Phase B ゲート最終確認は**最終 pass 時の HEAD SHA と同一かつ working tree clean なら skip** (SHA 一致を合格証拠として報告)。(3) simplify は **diff 合計 20 行未満なら skip**。親の 1b 実 shell 検証は削らない | 修正ラウンドごとの全レビュアー全量再実行が最大のトークン消費源。同一 HEAD への同一ゲート再実行は情報量ゼロ。小 diff への simplify は起動コストが期待効果を上回る。1b は子の虚偽 success (実測) への防御なので聖域 |
| D19 (v0.10.0) | Step 5 の既定レビュアーに **`adversarial` (red-team レビュー)** を追加し既定を `["project", "adversarial"]` に。実装とは独立した `general-purpose` subagent が「この変更は壊れている」前提で具体的な破壊シナリオ (入力・状態 → 期待 vs 実際) を探す。**再現手順か根拠コード行の無い指摘は出させない**。スタイル指摘は禁止 (simplify / project の担当)、セキュリティ脆弱性は Step 3.6 の担当で主目的にしない。confidence 無しのため codex / grok と同じ 1 件ずつトリアージ (採否はシナリオが成立するかコードで確認)。差分照合モード (D18) の対象。外したいリポジトリは `reviewers` の明示指定で opt-out | 同調的な自己レビューは自分の実装を壊しにいかない — 独立コンテキスト + 攻撃姿勢の明示で盲点 (境界値・並行・エラーパス・後方互換) を突く。根拠必須の縛りは speculative 指摘の羅列によるトークン浪費 (D18 の思想) とトリアージ負担の膨張を防ぐ |
| D20 (v0.11.0) | レビュー系実行体 (implement-issue の Step 3.5 `/simplify`・Step 3.6 `/security-review`・Step 5 の project / adversarial) のモデルを `review-model=<名>` 引数で指定可能にし、**既定を `opus`** とする。実装本体 (Step 3) のモデルは変えない。外部レビュアー (codex / grok) は対象外。モデルを渡すために実行体を **Agent 呼び出しに寄せる** (simplify → `code-simplifier:code-simplifier`、security-review / project → `general-purpose` subagent 内で Skill 起動、adversarial → 既に `general-purpose`)。利用不可時の扱いは**明示指定なら停止・既定なら継承へ fail-open** と分ける。設定ファイルには入れない。run-epic は `review-model=` を解釈せず子 prompt へパススルー (`model=` = 子本体、`review-model=` = 子が回すレビュー系) | レビューは見落としの代償が大きく、実装より高いモデルを充てる価値がある一方、実装まで常に高モデルにするのはコストが見合わない — 実装と検証でモデルを分離できるようにする。bundled skill (`/simplify` `/security-review` `/code-review`) は**引数でモデルを取らない**ため、Skill を直接叩く限りモデルは制御できない。subagent 経由なら Agent 呼び出しの `model` パラメタで指定できる (per-invocation override は `model` のみ対応・`effort` は不可) ので、実行体を Agent 側へ寄せた。security-review を subagent に入れる副次効果として「レビューレポートを自分の最終応答にする」実測事故 (Step 5 の警告) が構造的に起きにくくなる。明示値のフォールバック禁止は D15 と同じ (指定したモデルで動いた前提を裏切らない)、既定値の fail-open は D10 / D16 / D17 と同じ (環境依存の追加要素で本体のループを止めない)。設定ファイルに入れないのは D14 / D15 と同じ (コスト許容度は個人の都合でリポジトリの事実ではない) |
| D21 (v0.12.0) | (1) Step 5 の既定レビュアーに **`grok`** を追加し既定を `["project", "adversarial", "grok"]` に。利用不可 (plugin 未インストール / CLI 未認証) は既存の可用性フォールバックで `grok: 利用不可` として続行。opt-out は `review=` 引数か設定ファイルの `reviewers`。(2) **レビュー系実行体は「互いに独立かつ working tree を書き換えないもの同士」を必ず同一メッセージ内の複数 Agent 呼び出し (同期) で並列起動**する、を原則として明文化。対象はフルラウンドに加えて**差分照合ラウンド**と**修正ループ中の Step 3.6 再実行** (そのラウンドのレビュアーと同時起動)。トリアージは全員の結果が揃ってから。Skill 経路に落ちたロールは並列不可なので Agent 経路の一群の後に実行。**Step 3.5 → 3.6 は直列のまま** | (1) project / adversarial は D20 で同じ `<M>` に寄るため、視点は違ってもモデル由来の盲点は共有する。別エンジンを常設して初めて「独立した検証」になる。既定に入れても fail-open なので、grok を持たない環境の挙動は報告が 1 行増えるだけ。(2) レビュアーが 3 体に増えたぶん、直列だと待ち時間がそのまま積み上がる一方、read-only 同士は並列にしても得られる指摘は変わらない。先着の指摘で修正を始めると残りが古い HEAD を読み行番号がずれるので「揃ってからトリアージ」。simplify は tree を書き換える唯一のレビュー系実行体で、並走させると security-review が整理途中のコードを読み、D17 の「整理済みコードに 1 回」も崩れる。background + SendMessage 方式を使わないのは実測済みの不達のため |
| D22 (v0.13.0) | **実装とレビューで effort を分ける**。本 plugin に agent 定義を 2 つ持つ: `agents/implementer.md` (`model: opus` / `effort: medium`) と `agents/reviewer.md` (`model: opus` / `effort: high`)。run-epic の子は `general-purpose` ではなく `workflow-cc:implementer` で spawn し、`model=` の既定を「セッション継承」から **opus / medium** に変える (`model=inherit` で旧挙動 = `general-purpose` でセッションのモデル・effort を継承)。implement-issue のレビュー系実行体 (simplify / security-review / project / adversarial) は `workflow-cc:reviewer` で起動し、既定を **opus / high** にする (`review-model=inherit` は `general-purpose` でセッション継承)。既定値は frontmatter に持たせ、既定経路では Agent 呼び出しに `model` を付けない。明示値は `model` パラメタで上書き (effort は frontmatter 固定のまま)。agent type が解決できない環境は `general-purpose` + `model` で起動し「effort 未適用」と報告する。直接起動の implement-issue の実装はセッション設定のまま (skill から切り替えない)。利用不可時の扱いは D15 / D20 と同じ (明示値は停止・既定は継承へ fail-open) | Agent 呼び出しで per-invocation に上書きできるのは `model` だけで、effort は agent 定義の frontmatter でしか指定できない — effort を制御するには plugin 側に agent 定義を持つしかない。実装は opus medium で十分な品質が出る一方、見落としの代償が大きいレビューには high を充てる。既定値を frontmatter に置くのは、呼び出し側が `model` を付け忘れても既定どおり動くようにするため (Agent の `model` パラメタが無視される不具合報告 anthropics/claude-code#83920 もあり、既定経路をパラメタ依存にしない)。skill frontmatter の `model` / `effort` は runtime に反映されない不具合報告 (#84262) があるため、直接起動の実装モデルを skill で切り替える方式は採らない |
| D23 (v0.14.0) | Step 5 の grok レビュアーに渡す Grok のモデルを `grok-model=<名>` 引数で指定可能にし、**既定を `grok-4.7-build-fast`** とする。依頼文の先頭に `--model <名>` (と `--fresh`) を付けて grok-rescue に渡す。`grok-model=default` で `--model` を付けない (Grok CLI 既定)。`review-model` とは独立。明示値で起動できなければ差し替えず `grok: 利用不可`、既定で起動できなければ CLI 既定で 1 回だけ再依頼。run-epic はパススルー。設定ファイルには入れない | Grok CLI の既定が grok-4.7 に変わってからレビューが 7〜10 分かかるようになり、grok-rescue の Bash 上限 600 秒に迫っていた (超えると結果が返らない)。同じお題の計測 (各 1 回・2 本同時実行) で grok-4.7 high 460s / medium 356s / grok-4.7-build-fast high 301s / medium 138s。指摘は high の 2 本がほぼ同等で、medium は両モデルとも取りこぼしが明確に増えたため、effort は下げずにモデルで速度を取る。`review-model` と兼用しないのは、Claude のモデル名が grok に渡って壊れるため |
| D24 (v0.15.0) | simplify (Step 3.5) の小 diff skip 閾値を **20 行未満 → 50 行未満** に引き上げる (D18 (3) の更新) | D18 の 20 行は実測の裏付けが無かった。実運用で simplify のコストは diff の大小にほぼ依存せず (4 観点の並列レビューを起動するため 1 回 1〜1.5 分・約 6 万トークン)、22 行の diff では 4 行の置き換え 1 件、51 行の diff では 2 件の整理と、小さい diff ほど成果が軽微だった。閾値を高めにして費用対効果を取る |
| D25 (v0.16.0) | grok レビュアーは **LLM の転送役 (`grok-cc:grok-rescue` agent) を通さず、grok-cc の companion の `adversarial-review` サブコマンドを Bash で直接起動**する。場所は `claude plugin list --json` の `grok-cc@*` (有効) の `installPath` から解決。他レビュアーの Agent 呼び出しと同じメッセージ内で `run_in_background: true` で起動し、`--json` の出力 (`verdict` / `summary` / `findings[]`) を `jq` で読む。フルラウンドは `--base <base>` + Issue 本文をフォーカス文、差分照合ラウンドは `--base <前ラウンド HEAD>` + 前回指摘リスト。codex は従来どおり codex-rescue 経由 (エンジン実起動の明示を要求) | 転送役 (Sonnet) を挟むことで実測 3 種の不具合が出た: (1) `--model` を落とす (4 回中 1 回)、(2) Grok を起動せず自分で答える代行、(3) 転送役向けの「外部 CLI を起動せよ」を Grok 自身が読んで CLI を入れ子起動 (余分なセッション 2 つ・20s→91s)。companion 直接なら引数は決定的で、代行も混入も起きない。Bash の同期実行は 600 秒で打ち切られるので background にする (上限が無くなる)。`adversarial-review` は JSON Schema で出力を強制するので結果の読み取りも安定する (実測: grok-4.7-build-fast / high で 245s、parseError なし) |
| D26 (v0.16.1) | 差分照合ラウンドで grok に渡す前回の採用指摘リストは、指摘ごとに **Grok 自身の出力 (`severity` / `title` / `file`:`line_start`-`line_end` / `body` / `recommendation`) を原文のまま**埋め込み、直後に「行った修正」を 1〜2 行で添える。要約・言い換えはしない。セッションの resume はしない | grok は毎ラウンド新規セッションで前回の記憶が無い。要約した指摘文だけでは「なぜ問題だと判断したか」が落ち、修正が指摘の意図に沿うかの判定が甘くなる。resume は履歴の再入力でトークンが増えるうえ、前回の自分の指摘への同調と、修正前のファイル内容の記憶による誤判定を招くため採らない |
| D27 (v0.17.0) | implement-issue のレビュー系 4 ロールのうち **security-review (Step 3.6) と adversarial (Step 5) の既定を fable / effort high** にする。agent 定義 `agents/critical-reviewer.md` (`model: fable` / `effort: high`) を追加し、既定経路ではこの 2 ロールを `workflow-cc:critical-reviewer` (`model` パラメタ無し) で起動する。simplify / project の既定は `workflow-cc:reviewer` (opus / high) のまま。`review-model=<名>` の明示値は従来どおり 4 ロール共通に効き (`workflow-cc:reviewer` + `model`)、`review-model=inherit` も 4 ロール共通。利用不可時は fail-open を 1 段増やす: 既定の fable が拒否されたら同じロールを `workflow-cc:reviewer` (opus / high) で再試行し、それも不可なら継承へ。`critical-reviewer` だけが解決できない環境は `workflow-cc:reviewer` + `model: "fable"`。run-epic はパススルーのまま (未指定時に子へ渡す文字列だけロール別の既定に更新) | 脆弱性の見落としと機能破壊の見落としは、そのまま merge に乗るため代償が特に大きい — この 2 ロールに上位モデルを充てる。整理 (simplify) と規約照合 (project) まで fable にはしない。`model` パラメタで渡さず agent 定義を足すのは D22 と同じ理由 (既定経路をパラメタ依存にしない。Agent の `model` パラメタが無視されると黙って opus で動き、気づけない)。ロール別の引数 (`security-model=` 等) は増やさない — 明示したい場合は `review-model=` で 4 ロールまとめて指定すれば足りる |
| D28 (v0.18.0) | **学びの昇格をワークフローに組み込む**。implement-issue に Step 5.5 (レビュー収束後・完了報告前に 1 回) を足し、PROGRESS.md と試行の経緯から次のセッションでも効く学びだけを振り分ける: 規約・Gotcha → CLAUDE.md (`claude-md-management:revise-claude-md` の承認フロー)、構造上の決定 → ADR、その issue だけの経緯 → issue コメント。直接起動では承認された分を `docs:` コミットで**同じ PR ブランチに同梱**する (docs-only なのでレビューラウンドは再起動せず、ゲートだけ再実行)。run-epic の子は CLAUDE.md / ADR を編集せず戻り値の `learnings` で候補を返し、親が Step 2a で集約して **EPIC ごとに 1 本の docs PR** (`docs/epic-<N>-learnings`・`Refs #<EPIC>`・再実行時は既存 PR に追記) にまとめる。ADR の置き場所は `adrDir` (ルート限定の設定キー) → 既存の `docs/adr` / `docs/decisions` / `doc/adr` / `adr` → 無ければ ADR は作らず issue コメントへ。`claude-md-management:claude-md-improver` はループに入れず、run-epic の最後に 1 回レポートだけ (編集しない。C 以下なら chore issue の起票を提案) | D2 / D5 で「学びは memory / ADR / issue コメントへ昇格させる」「ADR は実装 PR に同梱」と決めていたのに実行する手順が無く、旧版の revise-claude-md 呼び出しは PR 作成後でコミット先が宙に浮いていた (run-epic の「親で集約」も手順が無かった)。子 PR ごとに CLAUDE.md を触ると並列 PR 同士が conflict するため (D11 と同じ理屈) EPIC 単位に寄せ、docs-only PR は EPIC あたり 1 本に限って許容する (ユーザー判断)。improver はリポジトリ全体の監査で Issue スコープを超え、元 skill も承認前の編集を前提にしていないためレポートに留める。ADR ディレクトリを勝手に新設しないのは、ADR を運用していないリポジトリに形式を持ち込まないため |

---

## 3. アーキテクチャ全体像

```
┌─ plugin (汎用エンジン層・全リポジトリ共通) ──────────────┐
│ workflow-cc/                                              │
│ ├── .claude-plugin/plugin.json                            │
│ ├── agents/                                               │
│ │   ├── implementer.md        # run-epic の子 (opus/medium)│
│ │   ├── reviewer.md           # レビュー系 (opus/high)     │
│ │   └── critical-reviewer.md  # 重要ロール (fable/high)    │
│ ├── skills/                                               │
│ │   ├── implement-issue/SKILL.md                          │
│ │   ├── run-epic/SKILL.md                                 │
│ │   └── create-issue/SKILL.md (+ templates/)              │
│ ├── hooks/hooks.json          # PROGRESS フック 3 本      │
│ └── scripts/                  # フック実装スクリプト       │
└───────────────────────────────────────────────────────────┘
┌─ 各リポジトリ (固有データ層) ─────────────────────────────┐
│ ├── PROGRESS.md               # touch で opt-in・gitignore │
│ ├── CLAUDE.md / .claude/rules/                            │
│ ├── .claude/workflow-cc.json  # reviewers 等 (§9・任意)    │
│ ├── .claude/skills/           # deploy 系・review 系は残留 │
│ └── (gotchas / DoD データファイル)                         │
└───────────────────────────────────────────────────────────┘
```

---

## 4. PROGRESS.md 仕様

- 置き場所: リポジトリルート。**必ず .gitignore に追加** (テスト対象プロジェクト側で)。
- テンプレート (フックの SessionStart 注入とトリム処理はこの構造を前提にする):

```markdown
# PROGRESS (machine-local / gitignored)

## 現在地 (毎回上書き)
- 作業中: #<issue> <タイトル> / branch <name> / <状態: 実装中|PR作成済|レビュー対応中|...>
- 未完: #A, #B (EPIC #X のチェックボックス参照)
- 次の一手: <1 行>

## ログ (追記・新しい順・直近 10 件でトリム)
### YYYY-MM-DD #<issue> → <PR/結果>
- plan差分: <plan と実装の乖離。無ければ「なし」>
- 失敗: <試して駄目だったアプローチと理由>
- ハマり: <再発しそうな落とし穴>
```

- 運用ルール:
  1. 「現在地」は**常に上書き**。古い現在地を残さない (staleness の元凶)。
  2. ログは 1 issue = 3〜5 行。**直近 10 件を超えた分はフックのスクリプトが機械的に削除**。
  3. 再利用価値のある学びだけを memory / CLAUDE.md に昇格。PROGRESS.md 自体は使い捨て。

---

## 5. フック 3 本の仕様

> ⚠️ hook の入出力スキーマ (stdin JSON のフィールド、`decision: "block"` / `additionalContext` の
> 正確な形式、plugin の hooks.json での `${CLAUDE_PLUGIN_ROOT}` 変数) は実装時に必ず
> **現行の公式 hooks ドキュメントと plugins ドキュメントで検証**すること
> (https://code.claude.com/docs/en/hooks / https://code.claude.com/docs/en/plugins 系)。
> 以下は設計意図と擬似実装であり、フィールド名は当時の理解に基づく。

**共通ガード (3 本すべての先頭)**: stdin JSON の `cwd` から `git rev-parse --show-toplevel` で
リポジトリルートを解決し、`<root>/PROGRESS.md` が存在しなければ **即 exit 0** (D10 の opt-in)。
git リポジトリでない場合も exit 0。

### フック 1: SessionStart — 現在地の自動注入

- 目的: セッション開始・resume・compaction 後に「現在地」を読んだ状態で初手を打たせる。
- 動作: PROGRESS.md の内容 (大きければ「現在地」セクション + ログ先頭 3 件) を additionalContext
  として stdout / JSON 出力で注入する。
- 出力例 (要スキーマ検証): `{"hookSpecificOutput": {"hookEventName": "SessionStart", "additionalContext": "<PROGRESS.md の内容>"}}`

### フック 2: PostToolUse (matcher: Bash) — コミット検知で更新を強制 (主役)

- 目的: 「issue 完了ごとに更新」を強制する。issue 完了の代理シグナル = `git commit` / `gh pr create`。
- 動作:
  1. stdin JSON の `tool_input.command` に `git commit` または `gh pr create` が含まれるか判定
     (含まれなければ exit 0)。tool_response が失敗 (コミット不成立) なら exit 0。
  2. PROGRESS.md の mtime が直近 (例: 5 分以内) に更新済みなら exit 0 (二重要求防止)。
  3. 未更新なら `{"decision": "block", "reason": "コミットを検知した。PROGRESS.md の『現在地』を上書きし、ログに 3〜5 行 (plan差分/失敗/ハマり) を追記してから続行すること。git に残る情報は書かない"}` を返して Claude に書かせる。
  4. **併せてトリム**: ログの `###` エントリが 10 件を超えていたら古い方から削除して書き戻す
     (この処理はスクリプトが機械的に行う。Claude 任せにしない)。
- 注意: PostToolUse の block はコミットを取り消さない (取り消す必要もない)。あくまで
  「次の行動として更新せよ」というフィードバック強制である。

### フック 3: Stop — バックストップ

- 目的: フック 2 をすり抜けた場合 (commit を伴わない完了、複数コミット後の放置) の保険。
- 動作:
  1. stdin JSON の `stop_hook_active` が true なら **即 exit 0** (無限ループ防止・最重要)。
  2. `git log -1 --format=%ct` (HEAD のコミット時刻) > PROGRESS.md の mtime なら
     `{"decision": "block", "reason": "HEAD が PROGRESS.md より新しい。現在地とログを更新してから終了すること"}`。
  3. それ以外は exit 0。
- 調整前提: このフックが煩い (毎ターン block する) 場合は「HEAD との差が N 分以上の時だけ」等の
  条件緩和をテストで決める (§10 Phase 1 の観察ポイント)。

### hooks.json の配置 (plugin 側)

`hooks/hooks.json` に SessionStart / PostToolUse (matcher: Bash) / Stop の 3 エントリを定義し、
command は `${CLAUDE_PLUGIN_ROOT}/scripts/<name>.sh` (または .py) を指す。

---

## 6. plugin 構造と登録

- plugin 名: `workflow-cc` (plugins-cc マーケットプレイスへの移設時に確定)。
- 構成: §3 の図の通り。`.claude-plugin/plugin.json` に name / description / version。
- 開発中の登録: ローカル path の marketplace 登録 (`/plugin marketplace add <ローカルパス>` 系) を使い、
  再インストールなしで反復できる形にする。正確なコマンドは現行 plugins ドキュメントで確認。
- 既知の罠: plugin 更新でユーザーのローカル修正が巻き戻された前科がある (DeployGate plugin の
  .mcp.json 上書き)。**自作 plugin では「install 後にユーザーが直す」構造を作らない** —
  リポジトリ固有値は必ずリポジトリ側ファイル (§9) から読む。

---

## 7. skills 汎用化仕様

元ファイル: プロジェクト A のリポジトリの `.claude/skills/{implement-issue,run-epic,create-issue}/SKILL.md` (§12)。
**コピーして持ってくるが、以下の改修を必ず行う**:

### 7.1 全 skill 共通 (脱ハードコード)

- repo slug (`<org>/<repo>`) → `gh repo view --json nameWithOwner` か `git remote get-url origin` から導出。
- ベースブランチ (`dev`) → `gh repo view --json defaultBranchRef` を既定とし、`.claude/workflow-cc.json` の
  `baseBranch` があればそちらを優先 (A/B は default が dev でない可能性があるため)。
- ローカルゲート (`npm run type-check` / `npm run lint`) → package.json の scripts から存在するものを
  実行 (`type-check`, `lint`, `test` を探す)。無ければ `.claude/workflow-cc.json` の `gates` 配列。
  どちらも無ければ「ゲート無し」と最終報告に明記して続行。
- 「CI は信頼しない」ポリシー → プロジェクト A 固有の事情なので **workflow-cc.json の `trustCI: false` (既定 true)** に
  設定化。false のときのみ現行の「gh pr checks を見ない」挙動。
- **掃除対象 (プロジェクト A 版からコピーする際に削除する古い記述)**: `patches/` (patch-package) への言及、
  特定 SDK / IDE バージョン不整合の Gotcha、`Co-Authored-By: Claude Opus 4.7` 固定行 (現行モデル名に
  するか設定化)、プロジェクト固有の死にコード Gotcha。これらはリポジトリ側 CLAUDE.md の
  管轄であり plugin に持ち込まない。

### 7.2 implement-issue

- ループアルゴリズム (最大 10 試行・自己診断式・成功条件・戻り値形式) は**現行のまま維持**。
- Step 0 に 1 行追加: 「PROGRESS.md が存在すれば『現在地』を更新してから着手」。
- Step 5 (レビュー) を §8 のマルチレビュアー仕様に差し替え。
- Step 5 の review skill 参照をフォールバック式に (D8): `.claude/skills/` に project 用 review skill
  (命名は `code-review-project` を慣例とする) があればそれ、無ければ公式 `/code-review`。

### 7.3 run-epic

- 子エージェント (worktree) への指示に「PROGRESS.md には触れない」を明記 (D11)。
- 親セッションが Sub-issue 完了ごとに EPIC issue のチェックボックスと自分の PROGRESS.md を更新。

### 7.4 create-issue

- テンプレート骨格 (feature/bug/refactor/chore/epic/task、AC の Given/When/Then、Sub-issues API 手順)
  は汎用なので plugin に同梱。
- **DoD はリポジトリ側データ**: `.claude/workflow-cc.json` の `dodFiles` (パス配列) か、慣例パス
  (`.claude/dod/*.md`) を読む。無ければ DoD セクションを省略して起票。
  プロジェクト A の `dod/mobile.md` 相当はモバイルリポジトリ側にのみ置く。

---

## 8. マルチレビュアー仕様 (implement-issue Step 5 改訂)

### レビュアーの解決 (優先順)

1. 起動引数で明示: `/implement-issue 42 review=codex,grok` (自然言語指定も可: 「codexでもレビューして」)
2. リポジトリ設定: `.claude/workflow-cc.json` の `reviewers` 配列 (例: `["project", "codex"]`)
3. 既定: `["project", "adversarial", "grok"]` (project = review skill、無ければ公式 `/code-review`。adversarial = D19 の red-team。grok = D21 の別エンジン常設)

### 実行

- 指定された全レビュアーを**同一ターンで並列実行** (D21: 差分照合ラウンド・security-review 再実行も並列。全員の結果が揃ってからトリアージ):
  - `project` → `workflow-cc:reviewer` (D22) の中でリポジトリの review skill (フォールバック: 公式 `/code-review`)
  - `codex` → `Agent(subagent_type: "codex:codex-rescue")`
  - `grok` → grok-cc の companion `adversarial-review` を Bash (background) で直接起動 (D25)
  - `adversarial` → `Agent(subagent_type: "workflow-cc:critical-reviewer")` (D27。fable / effort high) の red-team レビュー (D19。独立コンテキスト・
    破壊シナリオ必須・スタイル指摘とセキュリティ主目的は禁止)
- **外部レビュアーには GitHub を参照させない** (実績のある罠: Codex 実行環境から GitHub API に
  接続できず issue 本文を取得できなかった)。prompt に**ローカル repo パス + ブランチ名 +
  ベースブランチ + issue 本文全文を直接埋め込む**。diff はローカル git で取らせる。
- **可用性フォールバック**: 指定された agent type が環境に存在しなければ、停止せず
  「<name> は利用不可、残りで続行」として最終報告に明記。
- **2 回目以降のラウンドは差分照合モード** (D18): 前ラウンドで指摘を出したレビュアーのみ、
  前回指摘リスト + 修正 diff を渡して解消判定させる (全量再実行しない)。

### 採否判定とゲート

- codex / grok の指摘には confidence スコアが無いので、**Claude が 1 件ずつトリアージ**して
  「採用 (must-fix 扱い) / 却下 (理由必須)」に振り分ける。
- 成功条件を拡張: 従来の「project レビューの must-fix (≥80) = 0 かつ security HIGH/MEDIUM = 0」に
  加えて「**外部レビュアー指摘のうち採用した分の未対応 = 0**」。
- 却下した指摘は理由ごと PR コメントと最終報告に残す (人間が後から判定を検証できるように)。
- 最終報告のフォーマット例: `codex: 3件 (採用1・却下2) / grok: 利用不可 / project: must-fix 0・advisory 2`

---

## 9. リポジトリ側契約: `.claude/workflow-cc.json` (すべて任意)

> v0.5.0 (D13) で `.claude/workflow-cc.json` (path-scope 対応) のみとなり、旧 `.claude/workflow.json` は
> **廃止**された (リネームで移行。`scopes` 無しのフラット形式はそのまま有効。検出時は skill が案内を出す)。
> スキーマ・キー許可リスト・prefix マッチ規則・二段階解決は
> **`skills/implement-issue/SKILL.md` の「リポジトリ設定の解決」が正典**。

フラット形式の例 (`scopes` 無し・最小構成):

```json
{
  "baseBranch": "dev",
  "gates": ["npm run type-check", "npm run lint"],
  "trustCI": false,
  "reviewers": ["project", "codex"],
  "dodFiles": [".claude/dod/common.md", ".claude/dod/mobile.md"]
}
```

- ファイルが無い場合はすべて自動導出 + 既定値 (§7.1) で動く。**plugin はこのファイルが無くても壊れない**こと。

---

## 10. テスト計画 (別プロジェクトでの検証手順)

テスト対象プロジェクトの条件: git リポジトリ・GitHub にリモートあり・issue が切れる・
壊れても困らないこと。本番リポジトリ (プロジェクト A / B) では**テストしない**。

### Phase 1: フック単体

1. plugin 雛形 (hooks のみ) を作りローカル marketplace 登録。
2. 対象リポジトリで `touch PROGRESS.md` + .gitignore 追記。
3. 検証項目:
   - [ ] PROGRESS.md が無いリポジトリではフックが何もしない (opt-in)
   - [ ] SessionStart で現在地が注入される (新セッション/resume/compaction 後)
   - [ ] `git commit` 直後に更新要求が来る。更新したら再要求されない (mtime ガード)
   - [ ] Stop バックストップが効く。かつ **stop_hook_active ガードで無限ループしない**
   - [ ] ログ 11 件目でトリムが走る
   - 観察: block の頻度が煩くないか (煩ければ条件緩和して再測)

### Phase 2: implement-issue 単体

1. 汎用化した implement-issue を plugin に追加。
2. 対象リポジトリで小さい issue を 1 本立てて `/implement-issue N` を end-to-end。
3. 検証項目:
   - [ ] repo slug / ベースブランチ / ゲートが自動導出される (workflow-cc.json 無しで動く)
   - [ ] review skill フォールバック (project skill が無い環境で公式 `/code-review` に落ちる)
   - [ ] PROGRESS.md の現在地更新が Step 0 とコミット時に行われる

### Phase 3: run-epic + 並列

1. Sub-issue 2〜3 本の小さな EPIC で `/run-epic N`。
2. 検証項目:
   - [ ] worktree 子が PROGRESS.md に触らない / 子側でフックが発火しない
   - [ ] EPIC チェックボックスと親 PROGRESS.md が Sub-issue 完了ごとに更新される

### Phase 4: マルチレビュアー

1. `review=codex,grok` 指定で Phase 2 相当を再実行。
2. 検証項目:
   - [ ] codex / grok が並列で走り、ローカルコンテキスト直渡しで GitHub 非依存
   - [ ] トリアージ (採用/却下+理由) が PR コメントと最終報告に残る
   - [ ] plugin 未導入環境相当で「利用不可・続行」フォールバックが動く

### Phase 5: wave 並列 + path-scope 設定 (v0.5.0 / D13・D14)

1. Sub-issue 3〜4 本 (うち 2 本は異なる `Target scope`、1 本は `depends on:` 付き) の EPIC で検証。
2. 検証項目:
   - [ ] `parallel` 未指定で直列・トリアージ無し (処理順・停止動作・検証は 0.4.x と同一。ブランチ親割当と検証 NG PR 再分類のみ変更) — 回帰
   - [ ] `parallel=2` + 明示 depends/scope で独立子だけが同一メッセージ並列 spawn される
   - [ ] 宣言なし子は保守的直列 (エラーにならない)
   - [ ] `depends on:` の依存先が未 merge の子は「merge 待ち」で今回未処理になる
   - [ ] 閉路宣言で実行前に停止する
   - [ ] main checkout モード + `parallel=2` は警告して 1 に落ちる
   - [ ] バッチ内 1 子 failure で in-flight は検証・記録され、新バッチが開始されない
   - [ ] 検証 NG のまま停止 → 再実行で該当子が作業リストに戻る (merge 待ち扱いで skip されない)
   - [ ] `workflow-cc.json` あり / 無し (自動導出) の解決が正しい。旧 `workflow.json` のみ存在する場合は**読まれず**、リネーム案内が最終報告に出る
   - [ ] `scopes[]` 内の `baseBranch`/`trustCI` 記載で停止する (キー許可リスト)
   - [ ] prefix 境界: `apps/web` が `apps/web-old` にマッチしない
   - [ ] staged / unstaged / untracked の変更が scope 解決の変更ファイル集合に含まれる

### Phase 6: model= 引数 (v0.6.0 / D15)

1. Phase 5 と同じ小さな EPIC で検証。
2. 検証項目:
   - [ ] `model` 未指定で子の Agent 呼び出しに model パラメタが付与されない (= セッションモデル継承)
   - [ ] `/run-epic <N> model=sonnet` で全子の spawn に model: "sonnet" が渡る (`parallel=2` 併用時も同様)
   - [ ] 環境が受け付けない model 値で spawn 拒否 → フォールバックせず「model=<値> が環境で利用不可」で停止・報告
   - [ ] 最終報告に使用 parallel / model 値が明記される

### Phase 7: review-model= 引数 (v0.11.0 / D20)

1. Phase 2 と同じ小さな issue 1 件で検証。
2. 検証項目:
   - [ ] `review-model` 未指定で simplify / security-review / project / adversarial の各実行体が **opus** で起動される (Agent 呼び出しに `model: "opus"` が付く)
   - [ ] `review-model=sonnet` で上記 4 ロールが sonnet で起動される。実装 (Step 3) のモデルは変わらない
   - [ ] `review-model=inherit` で `model` パラメタが付与されない
   - [ ] codex / grok を指定しても、その 2 つには `model` が渡らない
   - [ ] 明示指定した値で spawn 拒否 → フォールバックせず「review-model=<値> が環境で利用不可」で停止
   - [ ] 既定 (opus) で spawn 拒否 → 停止せずモデル継承で続行し、最終報告に明記される
   - [ ] `code-simplifier:code-simplifier` が無い環境で Skill 経路に落ち、「simplify: model 未適用 (Skill 経路)」が最終報告に出る
   - [ ] `/implement-issue <N> model=sonnet` は `review-model` と読み替えられず停止・案内される
   - [ ] `/run-epic <N> model=sonnet review-model=opus` で、子本体が sonnet・子のレビュー系が opus になる
   - [ ] 最終報告に review-model の解決値と実際の適用状況が出る

### Phase 8: grok 既定化 + レビュー並列化 (v0.12.0 / D21)

1. Phase 2 と同じ小さな issue 1 件で検証。
2. 検証項目:
   - [ ] `review=` 未指定・設定ファイル無しで project / adversarial / grok の 3 体が**同一メッセージ内の Agent 呼び出し**で起動される (1 体ずつ待たない)
   - [ ] grok-cc plugin が無い / Grok CLI 未認証の環境で停止せず、最終報告に `grok: 利用不可` が出る
   - [ ] `review=project,adversarial` で grok が起動されない。`workflow-cc.json` の `reviewers` 指定時も既定の grok は足されない
   - [ ] トリアージが全レビュアーの結果が揃った後に 1 回だけ行われる (先着の指摘で修正を始めない)
   - [ ] 差分照合ラウンドで再実行対象が 2 体以上のとき並列起動される
   - [ ] 修正ループでセキュリティに敏感な変更を入れたとき、security-review の再実行がそのラウンドのレビュアーと同一メッセージで起動される
   - [ ] Step 3.5 → 3.6 は直列のまま (simplify 完了・ゲート再 pass の後に security-review が起動される)
   - [ ] run-epic 経由の子でも上記の並列起動が成立する

### Phase 9: 実装 / レビューの effort 分離 (v0.13.0 / D22)

1. Phase 2 と同じ小さな issue 1 件 + Phase 5 と同じ小さな EPIC で検証。`/reload-plugins` 後に `/agents` で `workflow-cc:implementer` / `workflow-cc:reviewer` が見えることを先に確認する。
2. 検証項目:
   - [ ] `/implement-issue <N>` で simplify / security-review / project / adversarial が `subagent_type: "workflow-cc:reviewer"` かつ `model` パラメタ無しで起動され、opus / effort high で動く (v0.17.0 以降、security-review / adversarial は `workflow-cc:critical-reviewer` = fable / effort high — Phase 13)
   - [ ] `review-model=sonnet` で上記 4 ロールが `workflow-cc:reviewer` + `model: "sonnet"` で起動される (effort は high のまま)
   - [ ] `review-model=inherit` で上記 4 ロールが `general-purpose` + `model` 無しで起動される
   - [ ] subagent 内で `simplify` が解決できない環境で `code-simplifier:code-simplifier` に落ち、「effort high 未適用」が最終報告に出る
   - [ ] `/run-epic <N>` で子が `subagent_type: "workflow-cc:implementer"` かつ `model` パラメタ無しで spawn され、opus / effort medium で動く (`parallel=2` 併用時も同様)
   - [ ] `/run-epic <N> model=sonnet` で子が `workflow-cc:implementer` + `model: "sonnet"` で spawn される
   - [ ] `/run-epic <N> model=inherit` で子が `general-purpose` + `model` 無しで spawn される
   - [ ] 最終報告に実装側・レビュー側それぞれのモデル / effort と、フォールバックの有無が出る

### Phase 10: grok-model= 引数 (v0.14.0 / D23)

1. Phase 2 と同じ小さな issue 1 件で検証。
2. 検証項目:
   - [ ] `grok-model` 未指定で companion に `--model grok-4.7-build-fast` が渡り、`~/.grok/sessions` の該当セッションの `current_model_id` が `grok-4.7-build-fast` になる
   - [ ] `grok-model=grok-4.7` で `--model grok-4.7` が付く。`grok-model=default` で `--model` が付かない
   - [ ] `review-model=sonnet` を指定しても grok のモデルは変わらない (逆も同様)
   - [ ] 存在しないモデルを `grok-model=` で明示すると、差し替えずに `grok: 利用不可` として続行し最終報告に出る
   - [ ] `/run-epic <N> grok-model=grok-4.7` で子の prompt に `grok-model = grok-4.7` が入る

### Phase 11: grok を companion 直接起動に (v0.16.0 / D25)

1. Phase 2 と同じ小さな issue 1 件で検証。
2. 検証項目:
   - [ ] Step 5 で grok が Agent ではなく Bash (`run_in_background: true`) の `grok-companion.mjs adversarial-review --base <base> --model grok-4.7-build-fast --json` として、他レビュアーの Agent 呼び出しと同じメッセージで起動される
   - [ ] `~/.grok/sessions` に増えるセッションが 1 つだけ (入れ子起動なし) で、モデルが指定どおり
   - [ ] 600 秒を超えても結果が回収される (background のため)
   - [ ] grok-cc を無効化した環境で `grok: 利用不可 (grok-cc 未インストール)` として続行する
   - [ ] 差分照合ラウンドで `--base <前ラウンド HEAD>` になる

### Phase 12: 差分照合ラウンドに Grok の元の根拠を埋め込む (v0.16.1 / D26)

1. grok が 1 件以上の採用指摘を出す issue で検証。
2. 検証項目:
   - [ ] 差分照合ラウンドのフォーカス文に、採用指摘ごとの `severity` / `title` / `file`:行 / `body` / `recommendation` が Grok の原文のまま入っている (`~/.grok/sessions` の該当セッションの最初の user メッセージで確認)
   - [ ] 各指摘の直後に「行った修正」が添えられている
   - [ ] 却下した指摘の原文は埋め込まれない

### Phase 13: security-review / adversarial の既定を fable に (v0.17.0 / D27)

1. Phase 2 と同じ小さな issue 1 件で検証。`/reload-plugins` 後に `/agents` で `workflow-cc:critical-reviewer` が見えることを先に確認する。
2. 検証項目:
   - [ ] `/implement-issue <N>` で security-review / adversarial が `subagent_type: "workflow-cc:critical-reviewer"` かつ `model` パラメタ無しで起動され、fable / effort high で動く
   - [ ] 同じ実行で simplify / project は `workflow-cc:reviewer` (opus / effort high) のまま
   - [ ] `review-model=sonnet` で 4 ロールとも `workflow-cc:reviewer` + `model: "sonnet"` で起動される (security-review / adversarial も fable にならない)
   - [ ] `review-model=inherit` で 4 ロールとも `general-purpose` + `model` 無しで起動される
   - [ ] fable が使えない環境で security-review / adversarial が `workflow-cc:reviewer` (opus / high) に落ちて続行し、最終報告に出る
   - [ ] 最終報告にロールごとの適用モデル (opus / fable) が分かれて出る
   - [ ] `/run-epic <N>` (review-model 未指定) の子でも同じロール別の既定が効く


### 全体の受け入れ条件

- compaction を 1 回以上またいだセッションで、再開直後の initial action が PROGRESS.md の
  「次の一手」と整合していること (= 本設計の存在意義の実証)。
- PROGRESS.md が 1 週間相当の運用で肥大化しない (トリムが機能)。

---

## 11. 既知の罠・注意

- **hook スキーマは必ず現行ドキュメントで検証** (§5 冒頭)。フィールド名の思い込み実装をしない。
- Stop hook の無限ループ (`stop_hook_active` ガード必須)。
- PostToolUse の判定は `tool_input.command` の文字列 grep なので、`git commit` を含む
  echo やコメントで誤発火し得る。実害は「余計な更新要求 1 回」なので許容し、複雑化させない。
- 外部レビュアー (codex) は GitHub に届かないことがある → ローカル直渡し (§8)。
- plugin 更新でリポジトリ側のユーザー修正を上書きする構造を作らない (§6)。
- 並列 worktree と単一状態ファイルは相性最悪 → D11 の分離を崩さない。
- 調査で報告された最重要教訓: **staleness**。「現在地の上書き」「hook 強制」「トリム」の
  3 点はどれも staleness 対策であり、実装の都合で外さない。

---

## 12. 参照元ファイル (プロジェクト A のリポジトリ・読み取り専用)

| パス | 用途 |
|---|---|
| `<プロジェクト A のリポジトリ>/.claude/skills/implement-issue/SKILL.md` | ループアルゴリズムの原本 (§7.1 の掃除対象を除去して汎用化) |
| `<プロジェクト A のリポジトリ>/.claude/skills/run-epic/SKILL.md` | EPIC 分解・worktree 並列の原本 |
| `<プロジェクト A のリポジトリ>/.claude/skills/create-issue/SKILL.md` (+ `templates/`, `dod/`) | 起票フローの原本。dod/ はリポジトリ側データ化 |
| `<プロジェクト A のリポジトリ>/.claude/skills/code-review-project/SKILL.md` | plugin には入れない。フォールバック仕様 (D8) の参照用 |
| `<プロジェクト A のリポジトリ>/docs/hygienist.md` | 「機械実行可能な引き継ぎ資料」の先行例 (書式の参考) |

---

## 13. 調査ソース (設計根拠)

- Anthropic — Effective harnesses for long-running agents (claude-progress.txt / セッション終端の commit+progress 義務化): https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- Anthropic — Effective context engineering for AI agents (structured note-taking / NOTES.md): https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Claude Code docs — best practices / memory / hooks / plugins: https://code.claude.com/docs/en/
- OpenAI Cookbook — PLANS.md (every stopping point / ExecPlan だけから再開可能に): https://developers.openai.com/cookbook/articles/codex_exec_plans
- Ralph Wiggum loop (Geoff Huntley、@fix_plan.md をコミット直前に更新): https://ghuntley.com/ralph/
- beads (Steve Yegge、「Markdown プランは write-only メモリで即 bit-rot」批判): https://github.com/steveyegge/beads
- Cline Memory Bank (activeContext.md の staleness 実害報告): https://docs.cline.bot/best-practices/memory-bank
- Harper Reed — todo.md 運用: https://harper.blog/2025/02/16/my-llm-codegen-workflow-atm/
- ushironoko — HANDOVER.md + SessionStart hook (肥大化の自己申告あり): https://zenn.dev/ushironoko/articles/6b905435f3afe8
- Peter Steinberger — 反対派 (「状態は git と会話で持つ」): https://steipete.me/posts/just-talk-to-it
