# ■ Architecture Index（統合設計基盤）

本ページは、Playwright E2Eテストプロジェクトにおける設計・構造・実行基盤を統合した参照ハブです。  
UI・API・実行基盤に分散していた設計情報を集約し、全体アーキテクチャの一貫性を担保します。

---

## ■ 1. 設計思想

本プロジェクトにおけるテスト設計の基本方針を定義します。

- [[テスト設計方針（詳細設計）]]
- [[テスト戦略（状態ベース設計）]]
- [[テストケース設計]]

---

## ■ 2. UI構造レイヤー

UIテストにおける画面操作・状態管理・UI検証の構造を定義します。

- [[Flow Layer設計]]
- [[Page Object設計]]
- [[Fixture   storageState設計]]
- [[UI Assertions設計]]

---

## ■ 3. API構造レイヤー

APIテストにおける契約検証・レスポンス検証・構造保証を定義します。

- [[API Assertions設計]]
- [[API Schema設計（Contract   Type   Validation）]]
- [[API Testing（補助検証レイヤー）]]

---

## ■ 4. 実行・基盤レイヤー

テスト実行環境および基盤技術スタックを定義します。

- [[CI設計（GitHub Actions / Playwright運用）]]
- [[MSW（Mock Service Worker）構成設計]]
- [[Visual Regression Testing]]
- [[Utility Layer（共通処理レイヤー）]]
- [[フォルダ構成   ディレクトリ設計]]

---

## ■ 役割

本ページは以下を目的とします。

- テスト設計の単一参照点（Single Source of Truth）
- UI/API/実行基盤の責務分離の維持
- 各レイヤー間の依存関係の明確化
- 保守性・拡張性の担保

---

## ■ 注意事項

- UI/API仕様ページには設計思想を記載しない
- 本ページを設計参照の唯一の基準とする
- 各レイヤーは本ページ経由で理解する

---

→ [[Home]]