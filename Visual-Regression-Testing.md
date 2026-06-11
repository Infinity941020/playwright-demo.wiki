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

### 全Visualテスト実行

```bash
npx playwright test tests/visual
```

### 個別実行

```bash
npx playwright test tests/visual/login-visual.spec.ts
```

---

## Snapshot生成

初回実行時はSnapshotを生成します。

```bash
npx playwright test tests/visual --update-snapshots
```

生成されたSnapshotは以降の比較基準として利用されます。

---

## Snapshot更新ルール

UI変更が仕様変更である場合のみSnapshotを更新します。

```bash
npx playwright test tests/visual --update-snapshots
```

仕様変更を伴わない差分検知時は、原因調査を優先します。

安易なSnapshot更新は禁止とします。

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

- CI（Ubuntu）ではすべてのVisualテストが正として扱われる
- ローカル（Windows）ではフォント・レンダリング差異により差分が発生する場合がある
- ローカルの差分は参考情報であり、最終判定には使用しない

Visual Regressionの正否判定は必ずCI結果（GitHub Actions）を基準とします。
