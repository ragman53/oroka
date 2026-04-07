# Oroka - 実装タスク一覧

> **プロジェクト**: Oroka - 統合読書サポートアプリ  
> **最終更新**: 2026-04-06  
> **期間**: 7日間 (MVP)  
> **関連**: [SPEC.md](./SPEC.md), [PLAN.md](./PLAN.md)

---

## 📋 タスク管理ルール

- **Status**: ⬜ (未着手) → 🔄 (進行中) → ✅ (完了) → ❌ (ブロック)
- **Priority**: P0 (MVP必須) / P1 (重要) / P2 ( желательно)
- **担当**: 誰が主に作業するか (今は未定 `TBD`)

---

## 🎯 Day 1: 基盤・環境・権限

| ID | Task | Priority | Status | Notes |
|----|------|----------|--------|-------|
| D1-T1 | Tauri 2 + Svelte + Android SDK 環境構築 | P0 | ⬜ | |
| D1-T2 | プロジェクト構造作成 (SPEC.md準拠) | P0 | ⬜ | src/, src-tauri/ 等 |
| D1-T3 | Tauri コマンド雛形作成 | P0 | ⬜ | `#[tauri::command]` 定義 |
| D1-T4 | カメラ権限の実機検証 | P0 | ⬜ | tauri-plugin-camera |
| D1-T5 | ストレージ権限の実機検証 | P0 | ⬜ | |
| D1-T6 | Hello World APKビルド・インストール確認 | P0 | ⬜ | 空でもOK |

---

## 🔑 Day 2: BYOK・APIクライアント・キャッシュ

| ID | Task | Priority | Status | Notes |
|----|------|----------|--------|-------|
| D2-T1 | APIキー入力画面実装 | P0 | ⬜ | SettingsPage.svelte |
| D2-T2 | APIキー localStorage/Keychain保存 | P0 | ⬜ | |
| D2-T3 | Mistral APIクライアント実装 | P0 | ⬜ | Rust: reqwest |
| D2-T4 | SHA-256ハッシュ計算サービス | P0 | ⬜ | Rust: sha2 crate |
| D2-T5 | キャッシュ管理ロジック | P0 | ⬜ | cache_paper.json |
| D2-T6 | エラー型定義 (OcrError enum) | P0 | ⬜ | Network/ApiKey/FileSize/Parse/RateLimit |
| D2-T7 | 手動テスト: API呼び出し成功確認 | P0 | ⬜ | |

---

## 📷 Day 3: 撮影・ファイル選択・バリデーション

| ID | Task | Priority | Status | Notes |
|----|------|----------|--------|-------|
| D3-T1 | カメラ撮影画面 + プレビュー | P0 | ⬜ | CameraPage.svelte |
| D3-T2 | 画像リサイズ (幅2000px, JPEG 85%) | P0 | ⬜ | Rust: image crate |
| D3-T3 | PDF選択ダイアログ | P0 | ⬜ | tauri-plugin-dialog |
| D3-T4 | ファイルサイズチェック (50MB) | P0 | ⬜ | |
| D3-T5 | Base64エンコード処理 | P0 | ⬜ | Rust: base64 crate |
| D3-T6 | リサイズ後OCR処理テスト | P0 | ⬜ | |

---

## 💾 Day 4: OCR処理・保存・表示

| ID | Task | Priority | Status | Notes |
|----|------|----------|--------|-------|
| D4-T1 | Base64 → Mistral API → 応答解析 | P0 | ⬜ | |
| D4-T2 | paper_books.json 保存ロジック | P0 | ⬜ | |
| D4-T3 | pdf_docs.json 保存ロジック | P0 | ⬜ | |
| D4-T4 | svelte-markdown による表示 | P0 | ⬜ | |
| D4-T5 | ホーム画面: Paper/PDFモード切替 | P0 | ⬜ | |
| D4-T6 | カード一覧表示 (Paper/PDF) | P0 | ⬜ | |
| D4-T7 | OCR結果→Markdown保存→表示 統合テスト | P0 | ⬜ | |

---

## 📝 Day 5: メモ機能・UX改善

| ID | Task | Priority | Status | Notes |
|----|------|----------|--------|-------|
| D5-T1 | メモ入力コンポーネント | P1 | ⬜ | NoteSticky.svelte |
| D5-T2 | タグ付け機能 (最大5タグ) | P1 | ⬜ | |
| D5-T3 | メモ保存・編集・削除 | P1 | ⬜ | |
| D5-T4 | PDFリフロービューア | P1 | ⬜ | |
| D5-T5 | ページジャンプ機能 | P1 | ⬜ | <!-- page: N --> 正規表現 |
| D5-T6 | last_read_page 保存・復元 | P1 | ⬜ | debounce 2秒 |

---

## ⚠️ Day 6: エラー処理・QA・実機テスト

| ID | Task | Priority | Status | Notes |
|----|------|----------|--------|-------|
| D6-T1 | エラーオーバーレイコンポーネント | P0 | ⬜ | ErrorOverlay.svelte |
| D6-T2 | 再試行ロジック (最大3回) | P0 | ⬜ | |
| D6-T3 | ネットワークエラー処理 | P0 | ⬜ | |
| D6-T4 | Android実機 全フロー検証 | P0 | ⬜ | テストチェックリスト実行 |
| D6-T5 | 大ファイル・低速通信テスト | P1 | ⬜ | |
| D6-T6 | エラーメッセージ最終調整 | P1 | ⬜ | |

---

## 🚀 Day 7: リリース準備

| ID | Task | Priority | Status | Notes |
|----|------|----------|--------|-------|
| D7-T1 | APKビルド・署名設定 | P0 | ⬜ | release build |
| D7-T2 | バージョン管理 | P0 | ⬜ | app version |
| D7-T3 | 初回起動フロー (APIキー未設定誘導) | P0 | ⬜ | |
| D7-T4 | プライバシーポリシー | P1 | ⬜ | |
| D7-T5 | 利用規約 | P1 | ⬜ | |
| D7-T6 | テスト配布準備 (APKエクスポート) | P0 | ⬜ | |

---

## 🔲 未分類タスク (バックログ)

| ID | Task | Priority | Status | Notes |
|----|------|----------|--------|-------|
| B-T1 | プロジェクトアイコン設定 | P2 | ⬜ | |
| B-T2 | スプラッシュスクリーン | P2 | ⬜ | |
| B-T3 | アプリ内ヘルプ/チュートリアル | P2 | ⬜ | |
| B-T4 | テーマ対応 (ライト/ダーク) | P2 | ⬜ | MVPはライトのみ |
| B-T5 | カバー画像自動生成 | P2 | ⬜ | 最初のページ画像から |

---

## ✅ 完了タスク

| ID | Task | Completed | Notes |
|----|------|-----------|-------|
| - | SPEC.md作成 | 2026-04-06 | 詳細仕様書の完成 |
| - | PLAN.md改善 | 2026-04-06 | 7日間スケジュールの詳細化 |
| - | TODO.md作成 | 2026-04-06 | タスク一覧の整備 |

---

## 📊 進捗サマリー

| フェーズ | 総タスク数 | 完了 | 進行中 | 未着手 |
|---------|-----------|------|--------|--------|
| Day 1 | 6 | 0 | 0 | 6 |
| Day 2 | 7 | 0 | 0 | 7 |
| Day 3 | 6 | 0 | 0 | 6 |
| Day 4 | 7 | 0 | 0 | 7 |
| Day 5 | 6 | 0 | 0 | 6 |
| Day 6 | 6 | 0 | 0 | 6 |
| Day 7 | 6 | 0 | 0 | 6 |
| バックログ | 5 | 0 | 0 | 5 |
| **合計** | **49** | **0** | **0** | **49** |

---

## 🐛 既知の問題

| ID | 問題 | 影響 | ステータス |
|----|------|------|------------|
| - | なし | - | - |

---

## 💡 メモ

- プロジェクト開始: 2026-04-06
- MVP目標完成: 2026-04-12
- 使用言語: Svelte 5 (Frontend), Rust (Backend)
- ターゲットプラットフォーム: Android (Tauri 2)

---

*このファイルは毎日更新してください*
