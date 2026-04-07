# Oroka - プロジェクト計画書

> **最終更新**: 2026-04-06  
> **バージョン**: 1.0.0  
> **関連ドキュメント**: [SPEC.md](./SPEC.md)

---

## 📌 プロジェクト概要

**Oroka** は、Android端末で「紙の本撮影 / PDF選択 → Mistral OCR → Markdown蓄積 → 付箋風閲覧」ができる読書サポートアプリです。

### Core Value
- 撮影→抽出→メモが3タップで完了
- PDFも同等にOCR・メモ対応
- BYOK (Bring Your Own Key) でコスト管理
- キャッシュでAPI呼び出しを最適化

### 成功基準
| # | 基準 | 検証方法 |
|---|------|----------|
| 1 | APKビルド成功・実機インストール・基本操作検証 | 手動テスト |
| 2 | 50MB以内のPDF/画像が正常にOCR処理 | 手動テスト |
| 3 | 同一ファイル再送信がキャッシュで回避 | ログ確認 |
| 4 | OCR失敗時のエラー表示+再試行フロー | 手動テスト |

---

## 🏗️ 技術アーキテクチャ

```
┌─────────────────────────────────────────────────────────┐
│                    Frontend (Svelte 5)                  │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐│
│  │CameraView   │ │PdfPicker    │ │ MarkdownViewer      ││
│  │(Tauri Camera│ │(Tauri Dialog│ │ (svelte-markdown)   ││
│  │ Plugin)     │ │ Plugin)     │ │                     ││
│  └──────┬──────┘ └──────┬──────┘ └──────────┬──────────┘│
│         │               │                   │           │
│  ┌──────▼───────────────▼───────────────────▼──────────┐│
│  │              Svelte Stores (状態管理)               ││
│  │  - modeStore (paper | pdf)                          ││
│  │  - apiKeyStore (設定状態)                           ││
│  │  - booksStore (書籍データ)                          ││
│  └──────────────────────┬──────────────────────────────┘│
└─────────────────────────┼────────────────────────────────┘
                          │ IPC (invoke)
┌─────────────────────────▼────────────────────────────────┐
│                   Backend (Rust/Tauri 2)                 │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────┐ │
│  │ OCR Core       │ │ Storage Manager │ │ Crypto Util │ │
│  │ - client.rs    │ │ - paper_books   │ │ - SHA-256   │ │
│  │ - cache.rs     │ │ - pdf_docs      │ │ - Base64    │ │
│  └────────┬───────┘ └────────┬────────┘ └─────────────┘ │
│           │                  │                          │
│  ┌────────▼──────────────────▼──────────────────────────┐│
│  │              Tauri Commands (#[tauri::command])      ││
│  └──────────────────────┬───────────────────────────────┘│
└─────────────────────────┼────────────────────────────────┘
                          │ HTTPS
┌─────────────────────────▼────────────────────────────────┐
│                    Mistral OCR API                        │
│  POST https://api.mistral.ai/v1/ocr                      │
│  Authorization: Bearer {USER_API_KEY}                    │
└──────────────────────────────────────────────────────────┘
```

---

## 📂 ディレクトリ構造

```
project-root/
├── src/                              # 🌐 フロントエンド (Svelte 5 + Vite)
│   ├── lib/
│   │   ├── components/               # 共通UIコンポーネント
│   │   │   ├── Header.svelte
│   │   │   ├── ModeToggle.svelte
│   │   │   ├── Card.svelte
│   │   │   ├── FAB.svelte
│   │   │   ├── NoteSticky.svelte
│   │   │   └── ErrorOverlay.svelte
│   │   ├── stores/                   # Svelte Stores
│   │   │   ├── mode.ts
│   │   │   ├── apiKey.ts
│   │   │   └── books.ts
│   │   ├── ipc/                      # Tauri IPC 呼び出しラッパー
│   │   │   ├── ocr.ts
│   │   │   └── storage.ts
│   │   └── types/                    # TypeScript 型定義
│   │       └── index.ts
│   │
│   ├── features/
│   │   ├── home/                     # ホーム画面
│   │   │   ├── HomePage.svelte
│   │   │   ├── PaperList.svelte
│   │   │   └── PdfList.svelte
│   │   ├── camera/                   # カメラ撮影機能
│   │   │   └── CameraPage.svelte
│   │   ├── paper/                    # 紙の本詳細
│   │   │   ├── PaperDetailPage.svelte
│   │   │   └── PageViewer.svelte
│   │   ├── pdf/                      # PDF詳細
│   │   │   └── PdfDetailPage.svelte
│   │   └── settings/                 # 設定画面
│   │       └── SettingsPage.svelte
│   │
│   ├── App.svelte                    # アプリルート
│   ├── main.ts                       # エントリーポイント
│   └── app.css                       # グローバルスタイル
│
├── src-tauri/                        # ⚙️ バックエンド (Rust + Tauri 2)
│   ├── src/
│   │   ├── commands/                 # Tauri コマンド
│   │   │   ├── mod.rs
│   │   │   ├── ocr.rs
│   │   │   ├── storage.rs
│   │   │   └── settings.rs
│   │   │
│   │   ├── services/                 # ビジネスロジック
│   │   │   ├── mistral_client.rs
│   │   │   ├── cache.rs
│   │   │   └── hasher.rs
│   │   │
│   │   ├── models/                   # データモデル
│   │   │   ├── mod.rs
│   │   │   ├── paper_book.rs
│   │   │   ├── pdf_doc.rs
│   │   │   └── cache_entry.rs
│   │   │
│   │   ├── error.rs                  # エラー型定義
│   │   └── main.rs                   # Tauri setup
│   │
│   ├── Cargo.toml
│   ├── tauri.conf.json
│   └── capabilities/
│       ├── android.json
│       └── default.json
│
├── assets/                           # 静的アセット
│   ├── icons/                        # アプリアイコン
│   └── images/                       # プレースホルダー画像
│
├── tests/                            # テスト
│   ├── unit/
│   └── integration/
│
├── SPEC.md                           # 詳細仕様書
├── TODO.md                           # 実装タスク一覧
├── package.json
├── svelte.config.js
├── vite.config.ts
└── tsconfig.json
```

---

## 📅 7日間実装スケジュール

### Day 1: 基盤・環境・権限
**Goal**: Tauri + Svelte プロジェクトがAndroid実機で動作

| Task | 詳細 | Status |
|------|------|--------|
| D1-T1 | Tauri 2 + Svelte + Android SDK 環境構築 | ⬜ |
| D1-T2 | プロジェクト構造作成 (SPEC.md準拠) | ⬜ |
| D1-T3 | Tauri コマンド雛形作成 | ⬜ |
| D1-T4 | カメラ権限の実機検証 (tauri-plugin-camera) | ⬜ |
| D1-T5 | ストレージ権限の実機検証 | ⬜ |
| D1-T6 | Hello World APKビルド・インストール確認 | ⬜ |

**Deliverable**: 空っぽでも良いので、APKが実機動作する状態

---

### Day 2: BYOK・APIクライアント・キャッシュ
**Goal**: Mistral API呼び出しが成功する

| Task | 詳細 | Status |
|------|------|--------|
| D2-T1 | APIキー入力画面 + localStorage保存 | ⬜ |
| D2-T2 | Mistral APIクライアント実装 (reqwest) | ⬜ |
| D2-T3 | SHA-256ハッシュ計算サービス | ⬜ |
| D2-T4 | キャッシュ管理ロジック (cache_paper.json) | ⬜ |
| D2-T5 | エラー型定義 (OcrError enum) | ⬜ |
| D2-T6 | 手動テスト: API呼び出し成功確認 | ⬜ |

**Deliverable**: 有効なAPIキーでMistral OCRが成功する状態

---

### Day 3: 撮影・ファイル選択・バリデーション
**Goal**: 画像撮影〜OCR処理のフローが完成

| Task | 詳細 | Status |
|------|------|--------|
| D3-T1 | カメラ撮影画面 + プレビュー | ⬜ |
| D3-T2 | 画像リサイズ (幅2000px, JPEG 85%) | ⬜ |
| D3-T3 | PDF選択ダイアログ | ⬜ |
| D3-T4 | ファイルサイズチェック (50MB) | ⬜ |
| D3-T5 | Base64エンコード処理 | ⬜ |
| D3-T6 | リサイズ後OCR処理テスト | ⬜ |

**Deliverable**: 撮影→リサイズ→OCR→表示の Happy Path 完成

---

### Day 4: OCR処理・保存・表示
**Goal**: OCR結果が正しく保存・表示される

| Task | 詳細 | Status |
|------|------|--------|
| D4-T1 | Base64 → Mistral API → JSON応答解析 | ⬜ |
| D4-T2 | paper_books.json 保存ロジック | ⬜ |
| D4-T3 | pdf_docs.json 保存ロジック | ⬜ |
| D4-T4 | svelte-markdown による表示 | ⬜ |
| D4-T5 | ホーム画面: Paper/PDFモード切替 | ⬜ |
| D4-T6 | カード一覧表示 (Paper/PDF) | ⬜ |

**Deliverable**: OCR結果をアプリ内で閲覧できる状態

---

### Day 5: メモ機能・UX改善
**Goal**: 付箋メモ機能完成 + UX問題解消

| Task | 詳細 | Status |
|------|------|--------|
| D5-T1 | メモ入力コンポーネント | ⬜ |
| D5-T2 | タグ付け機能 (最大5タグ) | ⬜ |
| D5-T3 | メモ保存・編集・削除 | ⬜ |
| D5-T4 | PDFリフロービューア | ⬜ |
| D5-T5 | ページジャンプ機能 | ⬜ |
| D5-T6 | last_read_page 保存・復元 | ⬜ |

**Deliverable**: メモ機能が動作する状態

---

### Day 6: エラー処理・QA・実機テスト
**Goal**: 全エラーパスが確認され、 пользователя体験が完了

| Task | 詳細 | Status |
|------|------|--------|
| D6-T1 | エラーオーバーレイコンポーネント | ⬜ |
| D6-T2 | 再試行ロジック (最大3回) | ⬜ |
| D6-T3 | ネットワークエラー処理 | ⬜ |
| D6-T4 | Android実機 全フロー検証 | ⬜ |
| D6-T5 | 大ファイル・低速通信テスト | ⬜ |
| D6-T6 | エラーメッセージ最終調整 | ⬜ |

**Deliverable**: テストチェックリスト全項目確認済み

---

### Day 7: リリース準備
**Goal**: 配布可能なAPKが完成

| Task | 詳細 | Status |
|------|------|--------|
| D7-T1 | APKビルド・署名設定 | ⬜ |
| D7-T2 | バージョン管理 (app version) | ⬜ |
| D7-T3 | 初回起動フロー (APIキー未設定誘導) | ⬜ |
| D7-T4 | プライバシーポリシー (最小版) | ⬜ |
| D7-T5 | 利用規約 (最小版) | ⬜ |
| D7-T6 | テスト配布準備 (APKエクスポート) | ⬜ |

**Deliverable**: 配布可能なAPK

---

## 🔗 データフロー詳細

### 紙の本撮影フロー
```
[Step 1: 撮影]
ユーザー ──📷──▶ CameraView.svelte
                       │
                       ▼
              [Tauri Camera Plugin]
                       │
                       ▼
              [Base64画像データ]
                       │
[Step 2: リサイズ]     │
         ──────────────┤
                       ▼
              [image crate: 幅2000px]
                       │
                       ▼
              [JPEG (quality: 85)]
                       │
[Step 3: ハッシュ]     │
         ──────────────┤
                       ▼
              [SHA-256 計算]
                       │
                       ▼
              [file_hash: sha256:xxx]
                       │
[Step 4: キャッシュ確認]
                       │
              ┌────────┴────────┐
              │                 │
         [cache_hit]       [cache_miss]
              │                 │
              ▼                 ▼
        [即座にMarkdown]   [Step 5: OCR]
              │                 │
              │          ┌─────┴─────┐
              │          │           │
              │     [画像送信]  [PDF送信]
              │          │           │
              │          └─────┬─────┘
              │                │
              │                ▼
              │       [Mistral API]
              │                │
              │                ▼
              │       [pages[].markdown]
              │                │
              │                ▼
              │       [cache_paper.json 保存]
              │                │
              │                ▼
              │       [paper_books.json 保存]
              │                │
              └────────────────┤
                               ▼
                      [UI 更新通知]
                               │
                               ▼
                    [MarkdownViewer 表示]
```

### PDF選択フロー
```
[Step 1: ファイル選択]
ファイルピッカー ──▶ PDF選択
                        │
                        ▼
              [MimeType検証: application/pdf]
                        │
                        ▼
              [ファイルサイズ: ≤50MB?]
                        │
                   ┌────┴────┐
                   │         │
              [OK]        [NG: エラー]
                   │         │
                   ▼         ▼
              [SHA-256]  [エラーメッセージ]
                   │
                   ▼
          [cache_pdf.json 照合]
                   │
              ┌────┴────┐
              │         │
         [Hit]      [Miss]
              │         │
              ▼         ▼
        [.md 読込]  [Base64 エンコード]
              │         │
              │         ▼
              │   [Mistral API .batch]
              │         │
              │         ▼
              │   [全ページOCR]
              │         │
              │         ▼
              │   [<!-- page: N --> で分割]
              │         │
              │         ▼
              │   [markdowns/{id}.md 保存]
              │         │
              │         ▼
              │   [cache_pdf.json 保存]
              │         │
              └────┬────┘
                   │
                   ▼
          [pdf_docs.json 更新]
                   │
                   ▼
          [リフロー表示画面]
```

---

## 📊 リスクと対策

| リスク | 影響 | 確率 | 対策 |
|--------|------|------|------|
| Mistral API 利用不可 | 高 | 低 | 代替API (Google Cloud Vision, AWS Textract) 調査 |
| カメラ権限ユーザーの誤解 | 中 | 中 | 初回許可ダイアログのカスタム説明追加 |
| Large PDF (100MB超) | 中 | 中 | 警告表示 + 分割処理オプション |
| Scoped Storage 対応問題 | 高 | 中 | Tauri AppDir 使用で回避 (確認要) |
| キャッシュ肥大化 | 低 | 高 | v1.0 でLRU導入 |

---

## 📚 参考リソース

### ドキュメント
- [Mistral OCR API Documentation](https://docs.mistral.ai/api)
- [Tauri 2 Documentation](https://v2.tauri.app)
- [Svelte 5 Documentation](https://svelte.dev/docs)

### サンプルコード
- [Mistral OCR Rust Example](https://github.com/okhsunrog/mistral_ocr)
- [Tauri + Svelte Template](https://github.com/tauri-apps/create-tauri-app)

### Rust Crates
| Crate | バージョン | 用途 |
|-------|-----------|------|
| reqwest | 0.12 | HTTPクライアント |
| serde | 1.0 | シリアライズ |
| serde_json | 1.0 | JSON操作 |
| sha2 | 0.10 | SHA-256 |
| image | 0.25 | 画像処理 |
| base64 | 0.22 | Base64エンコード |
| uuid | 1.0 | UUID生成 |
| tokio | 1.0 | 非同期ランタイム |
| thiserror | 2.0 | エラー型 |
| chrono | 0.4 | 日時処理 |

---

## 🔮 Post-MVP ロードマップ

### v0.2 (1-2週間後)
- PDFリフロー表示の改善 (CSS組版)
- クラウド同期オプション
- 読書進捗の統計表示

### v0.3 (1ヶ月後)
- ISBN API連携 (書籍メタデータ自動取得)
- ハイライト共有機能
- オフラインOCRオプション調査 (NDLOCR-Lite)

### v0.4 (3ヶ月後)
- 完全オフラインモード
- iOS / Desktop対応
- データエクスポート (JSON/CSV)

### v1.0 (6ヶ月後)
- プラグインアーキテクチャ (OCRバックエンド切替)
- 共同編集・共有機能
- LRUキャッシュ実装

---

*この計画書はMVP完成まで継続的に更新されます*
