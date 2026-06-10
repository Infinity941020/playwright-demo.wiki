# Visual Regression Testing

## 目的

Visual Regression Testing は
画面表示の崩れや意図しないUI変更を検知するために実施する。

機能検証ではなく、
画面表示の差分検知を目的とする。

---

## 対象画面

- Login
- Inventory
- Cart
- Checkout Step One
- Checkout Step Two
- Checkout Complete

---

## 実行方法


全Visualテスト実行

```text
npx playwright test tests/visual
```

個別実行

```text
npx playwright test tests/visual/login-visual.spec.ts
```

---

## Snapshot更新ルール

UI変更が仕様変更である場合のみ
Snapshotを更新する。

```text
npx playwright test tests/visual --update-snapshots
```

仕様変更を伴わない差分検知時は
原因調査を優先する。

---

## 運用方針

VisualテストはUI回帰検知を目的とする。

業務ロジック検証は既存UIテストで実施する。

Visualテストでは画面表示のみを検証対象とする。