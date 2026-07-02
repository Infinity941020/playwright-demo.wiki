# Flow Layer設計

## ■概要

本ページでは、本プロジェクトで採用しているFlow Layerの役割と構成について説明します。

Flow Layerは、Spec層とPage Object層の中間に位置し、複数のUI操作を業務フローとしてまとめる責務を担います。

---

## ■役割

Flow Layerは以下の責務を持ちます。

- 業務フロー単位の操作を提供
- 複数のPage Objectを組み合わせた処理の実装
- Spec層への業務操作インターフェースの提供

---

## ■構成

本プロジェクトでは以下のFlowを実装しています。

- LoginFlow
- CartFlow
- CheckoutFlow
- LogoutFlow

```mermaid
flowchart TD

Spec["Spec層"]
Flow["Flow Layer"]
Page["Page Object"]

Spec --> Flow --> Page
```

---

## ■各Flowの責務

### LoginFlow

- ログインページ表示
- ユーザー入力
- ログイン実行

### CartFlow

- 商品追加
- 商品削除
- カート画面遷移
- カート状態変更

### CheckoutFlow

- Checkout開始
- 購入者情報入力
- 購入確認
- 購入完了
- 入力エラー制御
- キャンセル遷移

### LogoutFlow

- メニュー操作
- ログアウト実行
- セッション終了

---

## ■実装例

Flow Layerでは、複数のPage Object操作をまとめて1つの業務操作として提供します。

```ts
import { LoginPage } from '../pages/LoginPage';

export class LogoutFlow {

  constructor(
    private loginPage: LoginPage
  ) {}

  async logout() {

    await this.loginPage.openMenu();
    await this.loginPage.clickLogout();
  }
}
```

---

## ■設計上のポイント

- Spec層はFlow Layerのみを利用する
- Flow LayerはPage Objectを組み合わせて業務フローを構成する
- UI操作はPage Objectへ委譲し、自身ではDOM操作を持たない

```mermaid
flowchart LR

Scenario["Spec層"]
Flow["Flow Layer"]
Page["Page Object"]

Scenario --> Flow --> Page
```

---

## ■関連ページ

- [[テストアーキテクチャ（Flow / Page Object / Fixture）]]
- [[Page Object設計]]
- [[テスト設計方針（詳細設計）]]

---

## ■まとめ

Flow Layerは、Spec層とPage Object層をつなぐ業務フロー層です。

UI操作を直接記述するのではなく、業務単位の操作としてまとめることで、Spec層はシナリオの記述に集中できる構成としています。