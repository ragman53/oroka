# Oroka - 統合読書サポートアプリ 仕様書 (v1.0.0)

> **プロジェクト名**: Oroka (折り返し/反転を意味する日本語)  
> **プラットフォーム**: Android (Tauri 2 + Svelte)  
> **目標**: 7日間でMVP完成・テスト配布

---

## 1. 概要とCore Value

### 1.1 コンセプト
「紙の本」と「PDF」を一つのアプリで管理し、OCRでテキストを抽出して読書メモ・タグ付けできる。  
**ユーザーへの約束**: 撮影→抽出→メモが3タップで完了する、直感的な読書支援。

### 1.2 主要機能 (MVP)

| 機能 | 説明 | 優先度 |
|------|------|--------|
| F1: 紙の本撮影OCR | カメラでページ撮影 → Mistral OCR → Markdown抽出 | P0 |
| F2: PDF選択OCR | PDFファイル選択 → Mistral OCR → Markdown抽出 | P0 |
| F3: BYOK設定 | ユーザーがMistral APIキーを入力・保存 | P0 |
| F4: OCRキャッシュ | SHA-256で同一ファイルを判定し、API呼び出しを省コスト化 | P0 |
| F5: 読書メモ | 抽出したテキストに付箋風メモ・タグ付け | P1 |
| F6: リフロー表示 | PDF OCR結果のMarkdownをページ単位で閲覧 | P1 |
| F7: エラー表示+再試行 | OCR失敗時の明確なエラーメッセージと回復フロー | P0 |

### 1.3 ユーザー体験フロー (Happy Path)

```
[起動]
  ├─ APIキー未設定 → 設定画面へ誘導 (HelpTooltip付き)
  └─ APIキー設定済み → ホーム画面

[ホーム: Paperモード / PDFモード切替]
  ├─ Paperモード (デフォルト)
  │   ├─ 📷 新規撮影 → カメラ起動 → 撮影 → リサイズ(幅2000px) → 保存
  │   │   └─ file_hash計算 → cache確認 → [Hit:即表示 / Miss:OCR送信]
  │   └─ 📚 一覧表示 → カードタップ → 詳細閲覧 + メモ編集
  │
  └─ PDFモード
      ├─ 📄 PDF選択 → ファイルピッカー → 50MBチェック
      │   └─ file_hash計算 → cache確認 → [Hit/Miss判定]
      └─ 📖 一覧表示 → タップ → Markdown閲覧 (ページジャンプ対応)
```

---

## 2. 技術スタック

### 2.1 フロントエンド
| 技術 | バージョン | 用途 |
|------|------------|------|
| Svelte | 5.x | UIフレームワーク |
| Vite | 6.x | ビルドツール |
| TypeScript | 5.x | 型安全 |
| @nickers甚/svelte-markdown | 0.4.x | Markdown描画 |

### 2.2 バックエンド
| 技術 | バージョン | 用途 |
|------|------------|------|
| Rust | 1.85+ | Tauri backend |
| Tauri | 2.x | ネイティブAPI |
| reqwest | 0.12 | HTTPクライアント |
| serde/serde_json | 1.0 | シリアライズ |
| sha2 | 0.10 | SHA-256ハッシュ |
| image | 0.25 | 画像リサイズ |

### 2.3 外部API
| サービス | endpoint | コスト |
|----------|----------|--------|
| Mistral OCR | `https://api.mistral.ai/v1/ocr` | Pay-as-you-go |

---

## 3. 機能仕様

### 3.1 F1: 紙の本撮影OCR

#### ユーザー操作
1. ホーム画面下部の FAB (Floating Action Button) 「📷」をタップ
2. カメラプレビュー表示
3. 撮影ボタン押下 → 画像取得
4. 自動トリミング & リサイズ (幅2000px, JPEG quality: 85)
5. 処理中インジケーター表示
6. **Hit時**: キャッシュから即座にMarkdown取得、ページ一覧に追加
7. **Miss時**: Mistral API呼び出し → 結果保存 → ページ一覧に追加

#### 技術詳細
- **カメラ**: Tauri Camera Plugin (`tauri-plugin-camera`)
- **リサイズ理由**: Mistral APIは10MB制限、且つ処理速度向上
- **画像形式**: JPEG (ファイルサイズ最適化)
- **ハッシュ**: ファイル全体からSHA-256計算 (streamingで省メモリ)

#### エッジケース
- | ケース | 対応 |
  |--------|------|
  | カメラ権限なし | 権限要求ダイアログ → 拒否時: 設定画面への誘導 |
  | 撮影失敗 | 「撮影に失敗しました」トースト + 再試行ボタン |
  | ブレ・暗所撮影 | エラー検出はMVPでは行わない (将来版で追加) |

### 3.2 F2: PDF選択OCR

#### ユーザー操作
1. PDFモードに切り替え
2. 「+ PDF追加」ボタンをタップ
3. システムファイルピッカー起動
4. PDF選択 → MimeType検証
5. **サイズチェック**: >50MB → エラー表示「ファイルが大きすぎます (50MB以下にしてください)」
6. SHA-256ハッシュ計算
7. キャッシュ確認 → Hit/Miss判定
8. **Miss時**: Base64エンコード → Mistral API送信
9. 進捗表示 (ページ数 / 総ページ数)
10. 完了後: Markdown保存 + メタデータ更新

#### 技術詳細
- **PDF選択**: Tauri Dialog Plugin (`tauri-plugin-dialog`)
- **ファイルサイズ制限**: 50MB (Mistral API制限+ネットワーク安定性考慮)
- **Base64エンコード**: Rust標準ライブラリ使用
- **Markdown分割**: `<!-- page: N -->` でページ区切り

#### エッジケース
- | ケース | 対応 |
  |--------|------|
  | PDF以外を選択 | MimeType検証エラー → 「PDFファイルを選択してください」 |
  | 暗号化PDF | APIがエラーを返す → 「このPDFは処理できません」 |
  | マルチメディアPDF | 画像ベースの可能性 → 処理継続 (警告表示なし) |

### 3.3 F3: BYOK設定

#### ユーザー操作
1. 設定アイコン (⚙️) をタップ
2. API Key入力画面
3. Masked input (●●●●●●●●)
4. 保存 → キーの妥当性チェック (先頭数文字で形式検証)
5. テスト呼び出し (任意) → 成功確認
6. ホームに戻る

#### 技術詳細
- **保存先**: Tauri's Secure Storage (Keychain on Android)
- **入力検証**: `sk-` プレフィックス + 長さチェック
- **テスト呼び出し**: `$0.10/百万トークン` 覚悟で、本当に検証したい場合

#### セキュリティ考慮
- APIキーはログ出力しない
- エラーメッセージでキーを表示しない
- 端末からのデータ送信はHTTPSのみ

### 3.4 F4: OCRキャッシュ

#### キャッシュ判定フロー
```
ファイルパス/Blob
    │
    ▼
┌─────────────────┐
│ SHA-256 計算    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ cache_paper.json│ ←紙の撮影画像用
│ cache_pdf.json  │ ←PDFファイル用 (別管理)
│ を参照          │
└────────┬────────┘
         │
    ┌────┴────┐
    │ Match?  │
    └────┬────┘
      Yes │  No
          ▼    ▼
    ┌──────┐  ┌──────────┐
    │ HIT  │  │ MISS     │
    │      │  │ API呼び出し│
    └──────┘  └──────────┘
```

#### 技術詳細
- **キャッシュキー**: `sha256:{hex_digest}`
- **保存場所**: `{app_data}/cache_paper.json`, `{app_data}/cache_pdf.json`
- **TTL**: 無期限 (MVPでは手動削除のみで対応)
- **容量管理**: MVPでは実装しない (v1.0でLRU追加予定)

#### キャッシュ失效条件
- ユーザーが明示的に「再OCR」を選んだ場合
- アプリデータ削除時

### 3.5 F5: 読書メモ

#### ユーザー操作
1. Paperモードでページカードをタップ
2. OCR済みテキスト + メモ入力エリア表示
3. テキストを選択 → 「メモ追加」ボタン出現
4. メモ入力 → タグ選択/作成 (最大5タグ)
5. 保存 → paper_books.json更新

#### データモデル
```typescript
interface Note {
  id: string;           // UUID v4
  content: string;      // メモ本文 (max: 2000文字)
  tags: string[];       // タグリスト (max: 5)
  created_at: string;   // ISO 8601
  updated_at: string;   // ISO 8601
}

interface Page {
  id: string;
  page_number: number;  // ユーザーが付けた番号 (任意)
  source_image: string; // 画像パス
  file_hash: string;    // SHA-256ハッシュ
  ocr_markdown: string; // 抽出テキスト
  notes: Note[];        // メモ一覧
  captured_at: string;  // ISO 8601
}
```

#### UI仕様
- 付箋風デザイン: 便箋色背景 (#FFFDE7)、左ボーダー (4px, #FFC107)
- メモ追加時のアニメーション: slide-in (200ms ease-out)
- タグ表示: pill shape (#E3F2FD background, #1976D2 text)

### 3.6 F6: リフロー表示 (PDF)

#### ユーザー操作
1. PDFモード → ドキュメント一覧から選択
2. Markdown表示画面
3. ヘッダーにページインジケーター (Page 3 / 15)
4. 目次クリック →該当セクションへジャンプ
5. 自動保存: スクロール位置を `last_read_page` として保存

#### 技術詳細
- **ページジャンプ**: `<!-- page: N -->` コメントを正規表現で検出
- **自動保存**: スクロール停止後 2秒で debounce 保存
- **目次生成**: Markdown見出し (`#`, `##`, `###`) から自動生成

### 3.7 F7: エラー表示 + 再試行

#### エラークラス分類 (Rust)
```rust
enum OcrError {
    NetworkError(String),      // ネットワーク不通
    ApiKeyError,                // 認証失敗
    FileSizeError,              // 50MB超
    ParseError(String),         // レスポンス解析失敗
    RateLimitError,             // API制限
    UnknownError(String),       // 予期しないエラー
}
```

#### ユーザーへのエラーメッセージ
| エラー | メッセージ | アクション |
|--------|-----------|-----------|
| NetworkError | 「ネットワークに接続できません。Wi-Fiを確認してください。」 | [再試行] [キャンセル] |
| ApiKeyError | 「APIキーが無効です。設定を確認してください。」 | [設定へ] |
| FileSizeError | 「ファイルが大きすぎます。50MB以下のPDFを選択してください。」 | [OK] |
| ParseError | 「テキストの抽出に失敗しました。別のページを試してください。」 | [別のページ] [キャンセル] |
| RateLimitError | 「サービスが一時的に混み合っています。しばらくお待ちください。」 | [再試行] [キャンセル] |

#### UI仕様
- エラー表示: 全画面overlay (半透明黒背景)
- メッセージ: 中央配置、アイコン付き (❌)
- ボタン: 最大2つ (primary: 再試行, secondary: キャンセル)
- 再試行回数制限: 3回 (4回目で「サポートに連絡」表示)

---

## 4. データアーキテクチャ

### 4.1 ファイル構造
```
{APP_DATA}/                    # Tauri AppDataDir
├── paper_books.json           # 紙の本データ (断片収集)
├── pdf_docs.json              # PDF文書データ (文書管理)
├── cache_paper.json           # 紙の本OCRキャッシュ
├── cache_pdf.json             # PDF OCRキャッシュ
├── images/                    # 撮影画像
│   └── {book_id}/
│       └── {page_id}.jpg
├── pdfs/                      # 選択済みPDF (バックアップ)
│   └── {doc_id}.pdf
├── markdowns/                 # PDF→Markdown変換結果
│   └── {doc_id}.md
└── covers/                    # カバー画像 (将来用)
    └── {book_id}.jpg
```

### 4.2 JSONスキーマ

#### paper_books.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["books", "version"],
  "properties": {
    "version": { "type": "string", "const": "1.0" },
    "books": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "title", "pages", "created_at"],
        "properties": {
          "id": { "type": "string", "format": "uuid" },
          "title": { "type": "string", "maxLength": 200 },
          "author": { "type": "string", "maxLength": 100 },
          "cover": { "type": "string", "nullable": true },
          "pages": {
            "type": "array",
            "items": { "$ref": "#/definitions/Page" }
          },
          "created_at": { "type": "string", "format": "date-time" },
          "updated_at": { "type": "string", "format": "date-time" }
        }
      }
    }
  },
  "definitions": {
    "Page": {
      "type": "object",
      "required": ["id", "ocr_markdown", "captured_at"],
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "page_number": { "type": "integer", "minimum": 1 },
        "source_image": { "type": "string" },
        "file_hash": { "type": "string", "pattern": "^sha256:[a-f0-9]{64}$" },
        "ocr_markdown": { "type": "string" },
        "notes": {
          "type": "array",
          "items": { "$ref": "#/definitions/Note" }
        },
        "captured_at": { "type": "string", "format": "date-time" }
      }
    },
    "Note": {
      "type": "object",
      "required": ["id", "content", "created_at"],
      "properties": {
        "id": { "type": "string", "format": "uuid" },
        "content": { "type": "string", "maxLength": 2000 },
        "tags": { "type": "array", "items": { "type": "string" }, "maxItems": 5 },
        "created_at": { "type": "string", "format": "date-time" },
        "updated_at": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

#### pdf_docs.json
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["documents", "version"],
  "properties": {
    "version": { "type": "string", "const": "1.0" },
    "documents": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "title", "file_hash", "created_at"],
        "properties": {
          "id": { "type": "string", "format": "uuid" },
          "title": { "type": "string", "maxLength": 200 },
          "source_file": { "type": "string" },
          "file_hash": { "type": "string", "pattern": "^sha256:[a-f0-9]{64}$" },
          "markdown_path": { "type": "string" },
          "total_pages": { "type": "integer", "minimum": 1 },
          "last_read_page": { "type": "integer", "minimum": 1 },
          "bookmarks": {
            "type": "array",
            "items": { "type": "integer", "minimum": 1 }
          },
          "created_at": { "type": "string", "format": "date-time" },
          "updated_at": { "type": "string", "format": "date-time" }
        }
      }
    }
  }
}
```

### 4.3 データフロー
```
[紙の本撮影]
┌─────────┐    ┌──────────┐    ┌─────────┐    ┌──────────┐
│ Camera  │───▶│ Resize   │───▶│ SHA-256 │───▶│ Cache    │
└─────────┘    └──────────┘    └─────────┘    │ Lookup   │
                                                └────┬─────┘
                                                     │
                              ┌──────────────────────┼──────────────────────┐
                              │                      │                      │
                              ▼                      ▼                      ▼
                       ┌──────────┐          ┌──────────┐          ┌──────────┐
                       │   HIT    │          │  MISS    │          │  ERROR   │
                       │  Return  │          │ Mistral  │          │  Show    │
                       │  cached  │          │   API    │          │  Dialog  │
                       │  result  │          └────┬─────┘          └──────────┘
                       └──────────┘               │
                                                    ▼
                                           ┌───────────────┐
                                           │ Save to JSON  │
                                           │ + Cache       │
                                           └───────────────┘

[PDF選択]
┌─────────┐    ┌──────────┐    ┌─────────┐    ┌──────────┐
│ Dialog  │───▶│ Size     │───▶│ SHA-256 │───▶│ Cache    │
└─────────┘    │ Check    │    └─────────┘    │ Lookup   │
               └──────────┘                   └────┬─────┘
                                                     │
                              ┌──────────────────────┼──────────────────────┐
                              │                      │                      │
                              ▼                      ▼                      ▼
                       ┌──────────┐          ┌──────────┐          ┌──────────┐
                       │   HIT    │          │  MISS    │          │  ERROR   │
                       │ Load MD  │          │ Mistral  │          │  Show    │
                       │  from    │          │  Batch   │          │  Dialog  │
                       │  cache   │          │   API    │          └──────────┘
                       └──────────┘          └────┬─────┘
                                                  │
                                                  ▼
                                         ┌───────────────┐
                                         │ Generate .md  │
                                         │ Save + Index   │
                                         └───────────────┘
```

---

## 5. API仕様

### 5.1 Mistral OCR API

#### Endpoint
```
POST https://api.mistral.ai/v1/ocr
Authorization: Bearer {API_KEY}
Content-Type: application/json
```

#### Request (画像)
```json
{
  "model": "mistral-ocr-latest",
  "document": {
    "type": "document_url",
    "document_url": "data:image/jpeg;base64,{BASE64_DATA}"
  },
  "include_image_base_url": false
}
```

#### Request (PDF)
```json
{
  "model": "mistral-ocr-latest",
  "document": {
    "type": "document_url",
    "document_url": "data:application/pdf;base64,{BASE64_DATA}"
  },
  "include_image_base_url": false
}
```

#### Response
```json
{
  "id": "ocr_xxx",
  "object": "chat.completion",
  "model": "mistral-ocr-latest",
  "pages": [
    {
      "index": 0,
      "markdown": "# Page 1 Content...",
      "images": [],
      "metrics": {
        "pages_read": 1,
        "characters": 1234
      }
    }
  ]
}
```

#### Error Response
```json
{
  "error": {
    "message": "Invalid API key",
    "type": "authentication_error",
    "code": 401
  }
}
```

### 5.2 Tauri IPC Commands

```rust
// OCR関連
#[tauri::command]
async fn process_image(base64_data: String, file_name: String) -> Result<OcrResult, OcrError>;

#[tauri::command]
async fn process_pdf(file_path: String) -> Result<OcrResult, OcrError>;

#[tauri::command]
async fn check_cache(file_hash: String, cache_type: CacheType) -> Result<Option<OcrResult>, OcrError>;

// ストレージ関連
#[tauri::command]
async fn save_paper_book(book: PaperBook) -> Result<(), StorageError>;

#[tauri::command]
async fn get_paper_books() -> Result<PaperBooksData, StorageError>;

#[tauri::command]
async fn save_pdf_doc(doc: PdfDoc) -> Result<(), StorageError>;

#[tauri::command]
async fn get_pdf_docs() -> Result<PdfDocsData, StorageError>;

// 設定関連
#[tauri::command]
async fn save_api_key(key: String) -> Result<(), ConfigError>;

#[tauri::command]
async fn get_api_key() -> Result<Option<String>, ConfigError>;
```

---

## 6. UI/UX仕様

### 6.1 画面一覧

| 画面ID | 名称 | パス | 説明 |
|--------|------|------|------|
| S1 | ホーム | `/` | Paper/PDFモード切替 + 一覧表示 |
| S2 | カメラ撮影 | `/camera` | カメラプレビュー + 撮影ボタン |
| S3 | Paper詳細 | `/paper/:id` | ページ一覧 + メモ閲覧 |
| S4 | PDF詳細 | `/pdf/:id` | Markdown閲覧 (リフロー) |
| S5 | 設定 | `/settings` | APIキー入力 + アプリ情報 |
| S6 | エラーオーバーレイ | overlay | 全画面エラー表示 |

### 6.2 コンポーネント

#### Navigation Header
- 左: 戻るボタン (◀) / モード切替ピル
- 中央: タイトル
- 右: 設定アイコン (⚙️)

#### Mode Toggle
```
[Paper] | [PDF]
```
- 現在選択中: 背景#1976D2, 白テキスト
- 非選択: 背景transparent, #666666テキスト
- タップで即座切替 (アニメーション: 150ms slide)

#### Card Component (Paper)
```
┌─────────────────────────────┐
│ 📷 [サムネイル画像]           │
├─────────────────────────────┤
│ タイトル                     │
│ p.42 | 2026-04-06           │
│ タグ: [重要] [引用]          │
└─────────────────────────────┘
```
- カードサイズ: 幅100%, height: auto
- corner radius: 12px
- shadow: 0 2px 8px rgba(0,0,0,0.1)

#### Card Component (PDF)
```
┌─────────────────────────────┐
│ 📄 [アイコン]                │
├─────────────────────────────┤
│ ドキュメント名               │
│ 15ページ | p.7で途中        │
└─────────────────────────────┘
```

#### FAB (Floating Action Button)
- 位置: 右下 (16pxマージン)
- サイズ: 56x56px
- アイコン: 📷 (Paper), ➕ (PDF)
- shadow: 0 4px 12px rgba(0,0,0,0.2)

#### Note Sticky
```
┌─────────────────────────────┐
│ ▌ メモ内容                  │
│    [タグ1] [タグ2]          │
│                      11:30 │
└─────────────────────────────┘
```
- 背景: #FFFDE7 (便箋色)
- 左ボーダー: 4px solid #FFC107
- corner radius: 0 8px 8px 0

#### Error Overlay
```
┌─────────────────────────────┐
│                             │
│         ❌                  │
│                             │
│    エラーメッセージが        │
│    ここに表示されます        │
│                             │
│   [再試行]    [キャンセル]   │
│                             │
└─────────────────────────────┘
```
- 背景: rgba(0,0,0,0.7)
- コンテンツ: 中央配置、白背景カード (radius: 16px)
- アニメーション: fade-in 200ms

### 6.3 カラーパレット
| 名前 | HEX | 用途 |
|------|-----|------|
| Primary | #1976D2 | CTAボタン、選択状態 |
| Primary Dark | #1565C0 | ボタン押下時 |
| Secondary | #FFC107 | 付箋左ボーダー、警告 |
| Background | #FAFAFA | 画面背景 |
| Surface | #FFFFFF | カード背景 |
| Text Primary | #212121 | 本文テキスト |
| Text Secondary | #757575 | サブテキスト |
| Error | #D32F2F | エラーアイコン、メッセージ |
| Success | #388E3C | 成功トースト |

### 6.4 タイポグラフィ
| スタイル | フォント | サイズ | 行高 | 用途 |
|----------|----------|--------|------|------|
| H1 | System | 24sp | 1.3 | 画面タイトル |
| H2 | System | 20sp | 1.3 | セクション見出し |
| H3 | System | 16sp | 1.4 | カードタイトル |
| Body | System | 14sp | 1.5 | 本文 |
| Caption | System | 12sp | 1.4 | 日付、サブテキスト |
| Button | System | 14sp | 1.0 | ボタンラベル |

### 6.5 スペーシング (8pt Grid)
| 名前 | 値 | 用途 |
|------|-----|------|
| xs | 4px | アイコン内间距 |
| sm | 8px | コンポーネント内间距 |
| md | 16px | セクション间距 |
| lg | 24px | 画面端マージン |
| xl | 32px | 大きな间隔 |

---

## 7. テスト戦略

### 7.1 テスト対象

| レベル | 対象 | ツール | 覆盖率目標 |
|--------|------|--------|-----------|
| Unit | Rust Backend | `cargo test` | 80%+ |
| Unit | Svelte Components | Vitest | 70%+ |
| Integration | IPC Commands | 手動テスト | 100% 主要フロー |
| E2E | ユーザーフロー | 手動チェックリスト | 全Happy Path |

### 7.2 手動テストチェックリスト

#### F1: 紙の本撮影OCR
- [ ] カメラ権限許可→撮影→OCR完了
- [ ] カメラ権限拒否→設定誘導
- [ ] キャッシュHit→API呼び出しなし確認
- [ ] 50MB超画像→リサイズ確認
- [ ] オフライン時→エラーメッセージ表示

#### F2: PDF選択OCR
- [ ] PDF選択→OCR完了 (1ページ)
- [ ] PDF選択→OCR完了 (10ページ以上)
- [ ] PDF以外選択→エラーメッセージ
- [ ] 50MB超PDF→エラーメッセージ
- [ ] 暗号化PDF→エラーメッセージ

#### F3: BYOK設定
- [ ] 有効なAPIキー→保存成功
- [ ] 無効なAPIキー形式→バリデーションエラー
- [ ] APIキー未設定→ホーム画面に誘導

#### F7: エラー表示
- [ ] ネットワークエラー→再試行ボタン動作
- [ ] 3回再試行→サポート連絡表示

---

## 8. セキュリティ要件

| 要件 | 実装 |
|------|------|
| APIキー保護 | Tauri's Keychain (Android Keystore) |
| 通信暗号化 | HTTPS必須 |
| ログ抑止 | APIキーはログ出力しない |
| データ削除 | アプリ削除で全データ削除 |

---

## 9. パフォーマンス目標

| 指標 | 目標値 |
|------|--------|
| アプリ起動時間 (Cold) | < 3秒 |
| カメラ→OCR開始 | < 1秒 |
| OCR結果表示 (1ページ) | < 10秒 |
| PDF OCR (10ページ) | < 60秒 |
| リストスクロール | 60fps維持 |

---

## 10. アクセシビリティ

| 項目 | 要件 |
|------|------|
| コントラスト比 | 4.5:1以上 |
| タッチターゲット | 最小48x48dp |
| スクリーンリーダー | TalkBack compatible |
| 文字サイズ | ユーザーはシステム設定に従う |

---

## 11. 承認・法的要件

- [ ] プライバシーポリシー (GDPR準拠)
- [ ] 利用規約
- [ ] オープンソースライセンス表示 (MIT)

---

## 12. インクルード項目

| 項目 | 場所 |
|------|------|
| Mistral API 利用制限 | ユーザーは各自のアカウント制限に従う |
| データ保存場所 | ユーザーのAndroid端末内のみ |
| 第三者共有 | なし |

---

*最終更新: 2026-04-06 | バージョン: 1.0.0-draft*
