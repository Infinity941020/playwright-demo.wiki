# Page Object設計

## ■概要

本ページでは、本プロジェクトで採用しているPage Object Model（POM）の役割と構成について説明します。

Page Objectは、画面ごとのUI操作およびセレクタ管理を担当し、DOM操作を集約するレイヤーです。

```mermaid
flowchart TD

Spec["Spec層"]
Flow["Flow Layer"]
Page["Page Object"]
DOM["DOM / UI"]

Spec --> Flow --> Page --> DOM
```

---

## ■役割

Page Objectは以下の責務を持ちます。

- UI操作の実装
- セレクタ管理
- DOM操作の集約
- 画面単位の操作提供

---

## ■構成

本プロジェクトでは以下のPage Objectおよび共通Componentを実装しています。

- LoginPage
- InventoryPage
- CartPage
- CheckoutPage
- HeaderComponent
- MenuPage

---

## ■各Page Objectの責務

### LoginPage

- ユーザー名入力
- パスワード入力
- ログイン実行
- エラー表示取得

### InventoryPage

- 商品追加
- 商品選択
- 商品一覧取得

### CartPage

- カート内容確認
- 商品削除
- Checkout開始

### CheckoutPage

- 購入者情報入力
- 購入確認
- 完了画面操作

### HeaderComponent

- カートバッジ取得
- メニュー表示
- 共通ナビゲーション操作

### MenuPage

- ログアウト操作
- メニュー制御

---

## ■実装例

Page Objectでは、画面単位のUI操作をメソッドとして提供します。

```ts
export class LoginPage {

  async enterUsername(
    username: string
  ) {

    await this.usernameInput.fill(
      username
    );
  }

  async enterPassword(
    password: string
  ) {

    await this.passwordInput.fill(
      password
    );
  }

  async clickLogin() {

    await this.loginButton.click();
  }
}
```

---

## ■設計上のポイント

- Flow Layerからのみ利用する
- 業務ロジックは持たない
- DOM操作とセレクタ管理に責務を限定する

```mermaid
flowchart LR

Flow["Flow Layer"]
Page["Page Object"]
Selector["Selector / DOM"]

Flow --> Page --> Selector
```

---

## ■関連ページ

- [[テストアーキテクチャ（Flow / Page Object / Fixture）]]
- [[Flow Layer設計]]
- [[テスト設計方針（詳細設計）]]

---

## ■まとめ

Page Objectは、画面単位のUI操作とセレクタ管理を担うレイヤーです。

DOM操作をPage Objectへ集約することで、Flow Layerは業務フローの実装に集中し、責務を明確に分離しています。