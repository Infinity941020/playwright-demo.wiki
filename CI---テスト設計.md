# CI / テスト設計

## ■ 概要

本ページでは、本プロジェクトにおける
E2Eテスト基盤設計・CI設計・テストアーキテクチャを管理します。

本プロジェクトは Playwright + TypeScript を基盤として、
UI / API / MSW / Flow / Fixture を統合した
保守性重視のE2Eテスト構成を採用しています。

---

## ■ 設計カテゴリ

### ■ UIテスト設計

- [[テスト設計方針（詳細設計）]]
- [[テスト戦略（状態ベース設計）]]
- [[テストケース設計]]

---

### ■ テストアーキテクチャ

- [[テストアーキテクチャ（Flow / Page Object / Fixture）]]
- [[Flow Layer設計]]
- [[Page Object設計]]
- [[Fixture / storageState設計]]
- [[フォルダ構成 / ディレクトリ設計]]

---

### ■ API / Mock設計

- [[API Testing（補助検証レイヤー）]]
- [[MSW（Mock Service Worker）構成設計]]

---

### ■ テスト実装戦略

- [[Data‐driven testing設計]]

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

## ■ CI設計

本プロジェクトでは GitHub Actions によるCI自動実行を構築しています。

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