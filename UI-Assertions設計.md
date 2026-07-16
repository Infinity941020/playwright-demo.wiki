# UI Assertions設計
[[UI Test Specifications]]

---

## ■ 概要

本ページでは、本プロジェクトにおけるUI Assertionsレイヤーの設計方針について定義します。
UI Assertionsは、UIテストにおける検証責務を集約するための専用レイヤーです。
本プロジェクトでは、業務操作をFlow Layerへ集約し、UI状態の検証をUI Assertionsへ集約することで、責務分離と保守性向上を実現しています。

---

## ■ 目的

* UI検証責務の集約
* Spec層の可読性向上
* Flow層との責務分離
* 検証処理の再利用化
* UI変更影響の局所化

---

## ■ 役割

UI Assertionsは以下の責務を持ちます。

* 画面表示状態の検証
* 画面遷移結果の検証
* エラーメッセージの検証
* カート状態の検証
* Checkout結果の検証
* ログイン状態の検証

---

## ■ レイヤー構成

本プロジェクトでは以下の責務分離を採用しています。

* Spec層：業務シナリオ管理
* UI Assertions層：検証管理
* Flow層：業務操作管理
* Page Object層：UI操作管理

```mermaid
flowchart LR
Spec["Spec"]
Assert["UI Assertions"]
Flow["Flow"]
Page["Page Object"]
UI["Browser / UI"]
Spec --> Assert
Spec --> Flow
Flow --> Page
Page --> UI
Assert --> UI
```

---

## ■ UI Assertions一覧

現在のプロジェクトでは以下のUI Assertionsを実装しています。

* loginAssertions.ts：ログイン成功・失敗時の画面表示、エラーメッセージ表示を検証
* logoutAssertions.ts：ログアウト後のログイン画面遷移を検証
* cartAssertions.ts：商品追加・削除後のカート内容表示を検証
* cartBadgeAssertions.ts：カートバッジの件数・表示/非表示を検証
* checkoutAssertions.ts：Checkout各ステップの画面遷移・完了表示を検証

---

## ■ Spec層との関係

Spec層はUI状態を直接検証しません。
UI検証はすべてUI Assertionsを経由して実行します。
これにより、Spec層は業務シナリオの記述に専念できます。

```ts
await loginFlow.login(
  user.username,
  user.password
);
await verifyLoginSuccess(
  page
);
```

---

## ■ Flow層との関係

Flow層は業務操作のみを担当します。
UI AssertionsはFlowが実行した結果を検証します。
そのため、

* Flow＝操作
* Assertions＝検証

という責務分離を維持しています。

---

## ■ 導入効果

UI Assertions導入により以下を実現しています。

* 重複検証コード削減
* テストケースの簡潔化
* UI変更時の修正範囲限定
* 検証ロジックの再利用化
* テスト保守性向上

---

## ■ 設計ルール

本プロジェクトでは以下をルールとしています。

* Specに直接expectを書き込まない
* UI検証はUI Assertionsへ集約する
* Flowは検証責務を持たない
* Page Objectは検証責務を持たない
* UI Assertionsは業務観点で検証を提供する

---

## ■関連ページ

* [[UI Test Specifications]]
* [[Flow Layer設計]]
* [[Page Object設計]]
* [[テストアーキテクチャ（Flow / Page Object / Fixture）]]
* [[テスト設計方針（詳細設計）]]

---

## ■ 補足

UI AssertionsはUIテスト専用の検証レイヤーです。
APIテストについては別途 [[API Assertions設計]] を利用し、UIテストとAPIテストの検証責務を明確に分離しています。