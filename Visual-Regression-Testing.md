# Visual Regression Testing

## 概要

本プロジェクトでは、PlaywrightのVisual Regression Testing機能を利用し、画面表示の差分検知を実施しています。

Visual Regression Testingは機能テストではなく、UIレイアウトやデザイン変更による意図しない画面崩れを検知することを目的としています。

---

## 目的

以下のような問題を早期検知するために実施します。

* レイアウト崩れ
* CSS変更による表示差異
* コンポーネントの位置ずれ
* 表示項目の欠落
* 意図しないUI変更

業務ロジックや機能動作の検証は既存のUIテストで実施し、Visual Regression Testingでは画面表示のみを検証対象とします。

---

## 対象画面

現在の対象画面は以下の通りです。

* Login
* Inventory
* Cart
* Checkout Step One
* Checkout Step Two
* Checkout Complete

---

## 実行方法

全Visualテストの実行や個別実行が可能です。

---

### Visualテスト実行

Visual Regressionテストは以下のコマンドで実行します。

全体実行・回帰確認の基本コマンドとして使用します。

また、CIと同じ条件で確認したい場合はDocker環境での実行を推奨します。

```bash
npx playwright test tests/visual --update-snapshots
```

---

### 個別テスト実行

特定の画面のみを対象に実行する場合は、ファイル単位で実行します。

これにより差分原因の切り分けが容易になります。

```bash
npx playwright test tests/visual/login-visual.spec.ts
```

---

## Snapshot生成

初回実行時はSnapshotを生成します。

生成されたSnapshotは以降の比較基準として利用されます。

---

## Snapshot更新ルール

UI変更が仕様変更である場合のみSnapshotを更新します。

仕様変更を伴わない差分検知時は、原因調査を優先します。

安易なSnapshot更新は禁止とします。

---

## Visual差分の許容ルール

Visual Regressionでは、環境差による軽微な表示差分を許容します。

特に以下の差分は環境依存として扱い、即NG判定とはしません。

### 許容対象
- フォントレンダリング差（アンチエイリアス差）
- サブピクセル単位の描画差
- OS / Docker / CI間の描画エンジン差
- 文字エッジや軽微な色差

### 判定基準
- レイアウト崩れ・位置ズレ → NG
- 要素欠落・構造変化 → NG
- 文字・アイコンの軽微な見え方差 → 許容

---

### 判定基準

UI差分は以下の基準で判断します。

* レイアウト崩れ・位置ズレ → NG
* 要素欠落・構造変化 → NG
* 文字・アイコンの軽微な見え方差 → 許容

---

## Snapshot更新コマンド

UI変更が仕様変更である場合のみSnapshotを更新します。

Snapshot更新は慎重に行い、意図しないUI変更時の更新は禁止とします。

```bash
npx playwright test tests/visual --update-snapshots
```

---

## 運用方針

Visual Regression TestingはUI回帰検知を目的とします。

* 業務ロジック検証は既存UIテストで実施
* Visualテストでは画面表示のみを検証
* UI変更時は差分確認を実施
* 仕様変更時のみSnapshot更新

UIテストとVisualテストを分離することで、保守性と原因切り分けの容易性を確保しています。

---

## CI / ローカル実行の扱い

Visual Regression TestingはGitHub Actions（Ubuntu環境）を基準としています。

そのため以下の挙動は仕様です：

- CI環境ではすべてのVisualテストが正として扱われる
- ローカル環境ではフォント・レンダリング差異により差分が発生する場合がある
- ローカルの差分は参考情報であり、最終判定には使用しない

Visual Regressionの正否判定は必ずCI結果を基準とします。

---

## CIとローカルの関係

Visual Regression TestingはCI（GitHub Actions / Ubuntu環境）を正とし、ローカル環境は補助的な検証環境として扱います。

そのため、実行環境によって差分が発生する場合がありますが、これは仕様として許容されます。

CIを最終的な判定基準とし、ローカル環境の結果は参考情報として扱います。

## CIとローカルの関係（図）

Visual Regression Testingにおける実行環境と判定基準の関係を示します。

```mermaid
flowchart TD

    A[GitHub Actions<br/>Ubuntu / CI] --> B[Playwright Tests]

    A -->|正式な基準環境| A1[Snapshot基準]
    A -->|最終判定| A2[CI結果]

    B --> C[Docker / Linux環境]
    B --> D[Local / Windows環境]

    C --> E[軽微な描画差]
    D --> E[軽微な描画差]

    E --> F[Visual Diff発生]

    F --> G[CI基準で判定]
```