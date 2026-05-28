# CI / テスト設計

## ■ 概要

本ページでは、本プロジェクトにおける
E2Eテスト基盤設計・CI設計・テストアーキテクチャを管理します。

本プロジェクトは Playwright + TypeScript を基盤として、
UI / API / MSW / Flow / Fixture を統合した
保守性重視のE2Eテスト構成を採用しています。

---

## ■ テストアーキテクチャ

本プロジェクトは以下の責務分離構成を採用しています。

- Spec層（業務シナリオ）
- Flow層（業務フロー）
- Page Object層（UI操作）
- Fixture層（前処理共通化）
- Helper層（API補助処理）
- Assertion層（検証責務）
- Schema層（レスポンス構造管理）

---

## ■ 各層の責務

### ■ Spec層

業務シナリオを記述します。

- テストケース定義
- 状態変化検証
- 業務観点の確認

Spec層にはUI実装詳細を持たせません。

---

### ■ Flow層

複数画面を跨ぐ業務シナリオを管理します。

例：

- Checkout購入フロー
- Login後遷移
- Cancel遷移

目的：

- シナリオ共通化
- UI依存分離
- テスト可読性向上

---

### ■ Page Object層

UI操作を管理します。

例：

- ボタン操作
- 入力操作
- 画面要素取得

目的：

- UI変更影響局所化
- 再利用性向上

---

### ■ Fixture層

テスト前処理を共通化します。

例：

- ログイン状態共有
- API request/context生成
- storageState再利用

目的：

- 実行速度向上
- 前処理重複排除

---

### ■ Helper層

API実行や補助処理を管理します。

例：

- request生成
- API送信
- データ生成

目的：

- API処理共通化
- テスト簡略化

---

### ■ Assertion層

レスポンス検証を管理します。

例：

- status code検証
- レスポンス構造検証
- error検証

目的：

- expect分離
- 検証責務分離

---

### ■ Schema層

レスポンス構造を管理します。

例：

- 型定義
- バリデーション
- レスポンス整合性維持

---

## ■ UI / API責務分離

本プロジェクトではUIテストとAPIテストを完全分離しています。

### ■ UIテスト

- 画面状態検証
- 状態遷移検証
- ユーザー操作検証

---

### ■ APIテスト

- HTTP契約検証
- status code検証
- レスポンス構造検証

---

## ■ MSW設計

APIテストはMSWによりMock化されています。

### ■ handler構成

handler単位で責務分離しています。

例：

- loginHandlers.ts
- cartHandlers.ts
- checkoutHandlers.ts
- logoutHandlers.ts

---

### ■ server管理

server.tsでhandlerを統合管理しています。

---

### ■ setup制御

msw.setup.tsでlifecycleを制御しています。

---

## ■ CI設計

本プロジェクトでは GitHub Actions によるCI自動実行を構築しています。

---

### ■ CI実行内容

- Playwright Test実行
- 全E2Eテスト自動実行
- APIテスト自動実行
- Pull Request時自動実行

---

### ■ 安定性設計

CIでは安定性向上のため以下を採用しています。

- retry有効化
- trace取得
- worker制御

---

## ■ テスト設計方針

本プロジェクトでは
「操作」ではなく
「状態変化」
を検証対象としています。

例：

- Login成功 → Inventory遷移
- Cart追加 → Badge増加
- Checkout完了 → Complete表示

---

## ■ この設計の目的

本設計は以下を目的としています。

- 保守性向上
- 再利用性向上
- 責務分離
- UI変更耐性向上
- 実務レベル構成再現

---

## ■ 補足

本プロジェクトは SauceDemo を対象として構築されています。

対象サイト：
https://www.saucedemo.com/