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

* Login（ログイン画面）
* Inventory（商品一覧画面）
* Cart（カート画面）
* Checkout Step One（入力画面）
* Checkout Step Two（確認画面）
* Checkout Complete（完了画面）

購入フローの主要導線（Login〜Checkout完了）を優先的に対象としており、
Logout後のログイン画面は初回Loginと同一画面のため対象外としています。

---

## 実行方法

Visual Regressionテストはローカル環境およびCI環境で実行可能です。

CIと同じ条件で確認したい場合はDocker環境での実行を推奨します。

---

### Visualテスト実行

Visual Regressionテストは以下のコマンドで実行します。

全体回帰確認の基本コマンドとして使用します。

```bash
npx playwright test tests/visual
```

---

### 個別テスト実行

特定の画面のみを対象に実行する場合は、ファイル単位で実行します。

差分原因の切り分けやデバッグ時に利用します。

```bash
npx playwright test tests/visual/login-visual.spec.ts
```

---

### Docker環境での実行（CI再現）

CIと同一環境（Linux / Ubuntu）での再現確認を行う場合はDockerを使用します。

ローカル環境との差分確認やCI再現時に利用します。

```bash
docker run --rm pw-demo npx playwright test tests/visual
```

---

## Snapshot運用

SnapshotはVisual Regression Testingの比較基準として利用されます。

### 初回生成
初回実行時にSnapshotが生成され、以降の基準となります。

---

### 更新ルール
UI変更が仕様変更である場合のみSnapshotを更新します。

仕様変更を伴わない差分検知時は原因調査を優先します。

安易なSnapshot更新は禁止とします。

---

### 更新コマンド
Snapshot更新時は専用コマンドを使用します。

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

## CIとローカルの関係

Visual Regression TestingはCI（GitHub Actions / Ubuntu環境）を正とし、ローカル環境は補助的な検証環境として扱います。

そのため、実行環境によって差分が発生する場合がありますが、これは仕様として許容されます。

CIを最終的な判定基準とし、ローカル環境の結果は参考情報として扱います。

Visual Regression Testingにおける実行環境と判定基準の関係を示すと、以下の通りです。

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