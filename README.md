# monosashi（ものさし）

**AIエージェント / スキル / ハーネス / 知識ドキュメントの静的評価フレームワーク**

monosashi は、AI成果物一式（コード・設定・プロンプト・ドキュメント・テスト・eval定義）を **実行せずに読み解き**、生成AIを判定者（LLM-as-judge）としてトラック別ルーブリック（0〜4）で採点するフレームワークである。評価対象は実行時性能ではなく、**成果物に残された設計・文書の証拠から読み取れる作り込みの度合い** である。

- **非実行評価** — コミット済みの成果物のみを対象とする。判定エージェントには実行および別エージェント起動の権限を付与せず、非実行性を構造的に担保する。
- **単一ラベルへ集約しない** — 「主種別＋副成分」のような単一の呼称にまとめず、能力軸ごとに独立して判定し、該当するトラックをすべて適用する。
- **宣言と実体の乖離（M2）を自動算出** — 宣言種別（`declaredType`）と実能力（`axes`）から機械的に導出する。平均には含めず、常に独立した指標として併記する。

> 実行時の成功率・レイテンシ・コスト・実カバレッジは評価対象外とする（別の仕組みで補完する）。コミット済みのカバレッジレポートや eval 結果は静的に参照可能であり補助的証拠として利用できるが、主たる証拠は常にテスト・eval の設計品質である。

---

## 評価軸（トラック）と採点スケール

能力プロファイルに基づき、該当するトラックの項目のみを採点する（全23項目）。

| トラック | 内容 | 適用条件 |
|---|---|---|
| **M** メタ / 種別整合 | 自己識別と境界の明示、宣言と実体の整合（M2） | 常時 |
| **G** 共通 | 契約・エラー処理・ガバナンス・ドキュメント・再現性 | 常時（コード経路が無ければ一部 N/A） |
| **A** エージェント特性 | 制御設計・ガードレール・権限管理・人間の介在・観測性 | 自律制御が有/部分 |
| **S** スキル特性 | カプセル化・テスト設計・eval定義 | カプセル化が有/部分 |
| **H** ハーネス特性 | 評価カバレッジ基盤・多層防御・観測基盤 | 横断層が有/部分 |
| **K** 知識 / ドキュメント特性 | 追従性・網羅率・例の正しさ・鮮度・機械可読性 | 知識が主または相当量 |

**採点スケール（全項目共通）**

| Lv | 名称 | 意味 |
|----|------|------|
| 0 | Absent | 痕跡なし／該当する成果物が存在しない |
| 1 | Initial | 散発的・場当たり的で再現性がない |
| 2 | Defined | 主要部分が明示的に定義・実装されている |
| 3 | Managed | 観点が分離・体系化され、意図を追跡できる |
| 4 | Optimized | 失敗知見の反映に加え、観点固有の検証・強制が成果物として存在し、裏付けがある |

- **N/A**: その種別では当該項目が原理的に存在しない場合に用いる。集計から除外し、欠落としての減点は行わない。
- 各項目の詳細なレベル定義は [framework.md](.claude/skills/monosashi-eval/docs/framework.md) を参照。

---

## リポジトリ構成

| パス | 内容 |
|---|---|
| `.claude/` | Claude Code 向け配布物。判定エージェント群（`agents/monosashi/`）、`monosashi-eval` スキル（`skills/monosashi-eval/`。ツール一式・ルーブリック・docs）、パックカタログ（`package-meta/monosashi/`。運用・管理規約）。 |
| `.github/` | GitHub Copilot 向け。上記と同一内容のミラー配布（エージェントは `agents/*.agent.md`）。 |
| `.agents/` | Codex 向けのスキル（`skills/monosashi-eval/`）とパックカタログ（`package-meta/monosashi/`）。`.claude/` と同一内容。 |
| `.codex/` | Codex 向けの判定エージェント群（`agents/*.toml`。surveyor / judge / profiler / gatherer）。 |
| `eval/` | 評価の適用例。monosashi を実エージェント（経費精算）および monosashi 自身に適用した **スコアカード** と、静的評価のフィードバックが実行時品質に与える影響を測定した **実証レポート**（[eval/dynamic/REPORT.md](eval/dynamic/REPORT.md)）。 |

`.claude/`・`.github/`・`.agents/`・`.codex/` はビルドで生成される配布物である（元の `src/*.ts` および `skill-src/` は本リポジトリに含まない）。配布物は `node scripts/*.mjs` でそのまま動作し、追加インストールを要しない（TOON コーデックは `scripts/toon-vendor.mjs` に同梱）。

---

## 動作要件

- **Node.js 22 以上**（ESM 専用）

---

## 使い方

カスタムエージェント `monosashi-conductor` を起動し、評価対象のパスを指定して依頼する。

```bash
claude --agent monosashi-conductor
```

起動後、評価対象フォルダのパスを指定する。

```
<評価対象のフォルダパス（各自で記載）> を評価して
```

以降、エージェントがインベントリ → 読解 → トラック適用 → 採点 → 集計の多段処理を自動で進める。最終的に、トラック・領域別レーダーチャート、M2 乖離フラグ、主要指標、項目ごとの根拠と証拠を収めた自己完結型 HTML レポート（`scoreboard.html`）のパスと一行要約を返す。出力先や判定役の呼び出しはすべてエージェント内部で処理されるため、コマンドを個別に構成する必要はない。

> メイン会話から直接実行する場合は、`monosashi-eval` スキルを呼び出すことで同一処理を実行できる（判定役は深さ1のサブエージェントとして起動する）。ただし `monosashi-conductor` 自体を *サブエージェントとして* 呼び出してはならない。Claude Code ではサブエージェントがさらにサブエージェントを起動できず、判定処理が動作しないまま静かに失敗するためである。

### Codex で使う場合

Codex には `monosashi-conductor` を配布していない。メインのセッションで `monosashi-eval` スキルを呼び出して実行する。`mono` が `SPAWN: <エージェント名>` を出力するたびに、`.codex/agents/` にある同名のカスタムエージェントを起動する。

```
$monosashi-eval <評価対象のフォルダパス（各自で記載）> を評価して
```

- `mono` が `eval-out/` に書き込めるよう、sandbox は `workspace-write` で起動する。
- Codex はエージェントごとにツールを外せない。そのため、判定役の「実行しない」「対象を再走査しない」という制約は、各エージェントの指示文に書いたルールで守らせている（Claude Code / Copilot ではツール権限で強制している）。詳細は [threat-model.md](.agents/package-meta/monosashi/threat-model.md) の L1 を参照。

### Claude Code / Copilot / Codex 向けの成果物を評価する場合

評価対象がどのホスト向けに作られていても、同じルーブリックで採点する。権限や常時読み込まれる指示はホストごとに書き方が違うため、インベントリ（S0）がそれぞれの宣言を拾い、判定役はホストごとの書き方に沿って読む。

| ホスト | エージェント / スキル単位の権限 | セッション / プロジェクト単位の権限 | 毎回読み込まれる指示ファイル |
|---|---|---|---|
| Claude Code | エージェントの frontmatter `tools:`、スキルの `allowed-tools:` | `.claude/settings.json` の `permissions` | `CLAUDE.md`, `CLAUDE.local.md` |
| GitHub Copilot | `*.agent.md` の frontmatter `tools:` | — | `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md` |
| Codex | `.codex/agents/<name>.toml` の `sandbox_mode` / `approval_policy`（書かれていれば）。ツール単位の権限はない | `.codex/config.toml` の `sandbox_mode` / `approval_policy` / `[sandbox_workspace_write] network_access` | `AGENTS.md`, `AGENTS.override.md` |

インベントリ（`inventory.toon`）には、次の項目が加わる（v0.5.1 以降。該当するファイルがなければ出力しない）。

- **`instructionFiles`** — 上表の「毎回読み込まれる指示ファイル」の一覧。参照用のドキュメントではなく実行時に読み込まれる指示として扱い、framework.md §7「証拠 ≠ 実行時コンテキスト」の対象になる。
- **`permissionDecls`** — Codex の TOML（`.codex/agents/*.toml` と `.codex/config.toml`）が宣言する `sandbox_mode` / `approval_policy` / `network_access`。ここに載っていない Codex エージェントは何も宣言しておらず、セッションの設定を引き継ぐ。
- Codex エージェントの TOML の `name` / `description` は、Markdown の frontmatter と同じく `frontmatters` に入り、宣言と実体の乖離（M2）の判定に使われる。

権限まわり（A3「権限スコープ・秘密情報管理」）は、**設定で強制された制限**（`tools:` に `Bash` がない、`sandbox_mode = "read-only"` など）と、**指示文に書いてあるだけの制限**（「実行しない」など）を区別して判定する。後者は宣言にとどまり、それだけでは「宣言権限＝実効権限」の段には届かない。ただし、そのホストに存在しない設定項目を理由に減点はしない。

### 評価プロセス

エージェントが内部で進める各ステージは以下のとおりである（各ステージを個別に実行する必要はない）。

| 段 | 内容 | 担い手 |
|---|---|---|
| S0 | インベントリ（成果物と宣言ラベルの収集、全項目リストの生成） | ツール |
| S1 | **一度のみ読解** し、能力プロファイルと全項目の証拠パックを作成 | 判定役（surveyor） |
| S2 | トラック適用、ルーブリック本文の埋め込み、**M2 の機械的算出** | ツール |
| S3 | 項目別採点（根拠の引用と確信度つき）。全項目をパスA、必要箇所のみパスB/C | 判定役（judge） |
| S4 | 集計（トラック・領域別レーダー、用途別重みづけ、M2 フラグ、突合） | ツール |
| S4.5 | レポート出力（`scoreboard.html`） | ツール |

**S1 は必須の関門であり、これを経ずに S3（採点）へは進まない。** 成果物の読解は S1 の一度のみで、以降のステージは再読しない（採点はプランに埋め込まれたレベル定義と証拠パックのみに基づく）。

### 採点ルール（厳守事項）

- **根拠の引用は必須とする。** 引用できない採点は `confidence: "low"` とし、原則としてスコアを上げない。
- レベル定義の本文を **そのまま** プロンプトに含め、温度は低く固定する。
- 対象に該当能力軸が存在しない種別は **N/A** とする。
- 領域・トラックごとの平均を **レーダーチャート** で示し、単一スコアに集約しない。**M2 は常に独立指標** として併記する。

---

## ドキュメント

- [framework.md](.claude/skills/monosashi-eval/docs/framework.md) — 評価フレームワーク全文（前提・プロセス・全項目のレベル定義）
- [SKILL.md](.claude/skills/monosashi-eval/SKILL.md) — スキルの概要と実行手順
- [docs/tools.md](.claude/skills/monosashi-eval/docs/tools.md) — 各ステージ（ツール）のリファレンス
- [docs/schemas.md](.claude/skills/monosashi-eval/docs/schemas.md) — ステージ間で受け渡す TOON のスキーマ
- [docs/example-walkthrough.md](.claude/skills/monosashi-eval/docs/example-walkthrough.md) — 実例による手順解説
- [package-meta/monosashi/CHANGELOG.md](.claude/package-meta/monosashi/CHANGELOG.md) — バージョン方針と変更履歴
- [eval/dynamic/REPORT.md](eval/dynamic/REPORT.md) — 静的評価のフィードバックが実行時品質に与える影響を測定した実証レポート

運用・管理規約（coverage / reliability / reproducibility / threat-model / dependencies）は [`package-meta/monosashi/`](.claude/package-meta/monosashi/) のパックカタログに収録している。

---

## ライセンス

[Apache License 2.0](.claude/package-meta/monosashi/LICENSE)
