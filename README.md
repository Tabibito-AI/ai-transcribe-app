# AI Transcribe - 音声転写・翻訳・要約アプリケーション

## 概要

**AI Transcribe** は、高度なAI機能を活用して音声コンテンツを転写、翻訳、要約するフルスタックWebアプリケーションです。React、TypeScript、Express、tRPCで構築され、Manusプラットフォームの AI サービス（OpenAI の Whisper API による音声認識と GPT-4o による知的テキスト処理）とシームレスに統合されています。

**本番環境URL:** https://aitranscribe-uthyoeln.manus.space

## メイン画面

![AI Transcribe メイン画面](docs/screenshot-main.jpg)

*音声録音セクション、開始/停止ボタン、タイマー表示、使用方法を備えたメインインターフェース*

## 主な機能

### 1. **音声録音・転写機能**
- リアルタイムマイクアクセスとブラウザ許可ダイアログ処理
- 複数の音声形式対応（WebM、MP3、WAV、OGG）
- WebM/Opus形式の自動WAV変換
- Whisper APIによる高精度な音声テキスト変換
- 15言語以上の多言語対応

### 2. **多言語翻訳機能**
- OpenAI GPT-4o モデルを使用（Manus LLM API経由）
- 15言語以上対応：
  - 日本語
  - 英語
  - スペイン語
  - フランス語
  - ドイツ語
  - 中国語
  - 韓国語
  - アラビア語
  - ヒンディー語
  - ロシア語
  - ポルトガル語
  - イタリア語
  - オランダ語
  - ポーランド語
  - その他多数

### 3. **AI要約生成機能**
- 3段階の要約レベル：
  - **短（短）**: 1～2文で要点をまとめた要約
  - **中（中）**: 3～5文の包括的な要約
  - **詳細（詳細）**: すべての重要な詳細を含む完全な要約
- GPT-4oを使用した文脈を考慮した要約

### 4. **ユーザーフレンドリーなUI**
- ダークモード設計とモダンなUI/UX
- リアルタイムステータス更新とエラーハンドリング
- トースト通知によるユーザーフィードバック
- デスクトップとモバイルデバイスに対応したレスポンシブデザイン
- 録音タイマーと音量レベルインジケーター

## 技術スタック

### フロントエンド
- **React 19** - UIフレームワーク
- **TypeScript** - 型安全性
- **Tailwind CSS 4** - スタイリング
- **tRPC** - 型安全なAPI通信
- **Wouter** - 軽量ルーティング
- **Sonner** - トースト通知
- **Lucide React** - アイコン

### バックエンド
- **Express 4** - Webサーバーフレームワーク
- **Node.js** - ランタイム環境
- **tRPC 11** - 型安全なRPCフレームワーク
- **Drizzle ORM** - データベースアクセス
- **MySQL/TiDB** - データベース

### AI/MLサービス（Manusプラットフォーム）
- **Whisper API** - 音声テキスト変換
- **OpenAI GPT-4o** - LLM API経由の翻訳・要約
- **S3ストレージ** - 音声ファイル保存

## プロジェクト構成

```
ai_transcribe_app/
├── client/
│   ├── public/              # 静的アセット
│   ├── src/
│   │   ├── components/      # 再利用可能なUIコンポーネント
│   │   ├── contexts/        # Reactコンテキスト
│   │   ├── pages/           # ページコンポーネント
│   │   ├── lib/             # ユーティリティとヘルパー
│   │   ├── App.tsx          # メインアプリコンポーネント
│   │   ├── main.tsx         # エントリーポイント
│   │   └── index.css        # グローバルスタイル
│   └── index.html           # HTMLテンプレート
├── server/
│   ├── _core/               # コアサーバーインフラ
│   │   ├── llm.ts           # LLM統合
│   │   ├── voiceTranscription.ts  # Whisper API統合
│   │   ├── context.ts       # リクエストコンテキスト
│   │   └── trpc.ts          # tRPCセットアップ
│   ├── db.ts                # データベースクエリ
│   ├── routers.ts           # tRPCプロシージャ
│   └── storage.ts           # S3ストレージヘルパー
├── drizzle/
│   └── schema.ts            # データベーススキーマ
├── shared/
│   └── const.ts             # 共有定数
└── package.json             # 依存関係
```

## データベーススキーマ

### テーブル一覧

**audioSessions（音声セッション）**
- `id`: セッション識別子（UUID）
- `userId`: ユーザーID（匿名ユーザーは0）
- `status`: セッションステータス（recording、completed、failed）
- `createdAt`: タイムスタンプ

**transcriptions（転写結果）**
- `id`: プライマリキー
- `sessionId`: 音声セッションへの参照
- `userId`: ユーザーID
- `originalText`: 転写テキスト
- `language`: 検出言語
- `createdAt`: タイムスタンプ

**translations（翻訳履歴）**
- `id`: プライマリキー
- `sessionId`: 音声セッションへの参照
- `userId`: ユーザーID
- `originalText`: 元のテキスト
- `translatedText`: 翻訳テキスト
- `targetLanguage`: 対象言語
- `createdAt`: タイムスタンプ

**summaries（要約履歴）**
- `id`: プライマリキー
- `sessionId`: 音声セッションへの参照
- `userId`: ユーザーID
- `originalText`: 元のテキスト
- `summaryText`: 生成された要約
- `summaryType`: 要約タイプ（short、medium、detailed）
- `createdAt`: タイムスタンプ

## APIエンドポイント（tRPCプロシージャ）

### 音声管理
- `audio.startSession()` - 新しい録音セッションを初期化
- `audio.stopSession(sessionId)` - 録音セッションを終了
- `audio.uploadAudio(sessionId, audioBase64, mimeType)` - 録音音声をアップロード
- `audio.transcribeAudio(sessionId, audioUrl, language)` - 音声をテキストに転写
- `audio.getTranscription(sessionId)` - 転写結果を取得

### 翻訳
- `audio.translate(sessionId, text, targetLanguage)` - テキストを対象言語に翻訳
- `audio.getTranslations(sessionId)` - 翻訳履歴を取得

### 要約生成
- `audio.generateSummary(sessionId, text, summaryType)` - AI要約を生成
- `audio.getSummary(sessionId)` - 要約結果を取得

## Manusプラットフォームへのデプロイ方法

### 前提条件
1. ManusアカウントとAPIアクセス
2. Node.js 22.13.0以上
3. pnpmパッケージマネージャー

### 環境変数（Manusによって自動注入）
```
DATABASE_URL=mysql://...
JWT_SECRET=...
VITE_APP_ID=...
OAUTH_SERVER_URL=...
VITE_OAUTH_PORTAL_URL=...
BUILT_IN_FORGE_API_URL=https://forge.manus.im/v1
BUILT_IN_FORGE_API_KEY=...
VITE_APP_TITLE=AI Transcribe
VITE_APP_LOGO=...
```

### デプロイ手順

1. **リポジトリをクローン**
   ```bash
   git clone https://github.com/Tabibito-AI/ai-transcribe-app.git
   cd ai-transcribe-app
   ```

2. **依存関係をインストール**
   ```bash
   pnpm install
   ```

3. **データベースをセットアップ**
   ```bash
   pnpm db:push
   ```

4. **プロジェクトをビルド**
   ```bash
   pnpm build
   ```

5. **Manusプラットフォームにデプロイ**
   - Manusマネジメントダッシュボードで新しいプロジェクトを作成
   - 「Web App」テンプレートを選択（server、database、userフィーチャー付き）
   - このリポジトリをアップロード
   - 環境変数を設定
   - 「Publish」をクリックしてデプロイ

### ローカル開発

```bash
# 依存関係をインストール
pnpm install

# 開発サーバーを起動（http://localhost:3000で実行）
pnpm dev

# データベースマイグレーションを実行
pnpm db:push

# 本番用にビルド
pnpm build

# 本番ビルドをプレビュー
pnpm preview
```

## 主要な実装詳細

### 音声録音ワークフロー
1. ユーザーが「開始」ボタンをクリック
2. ブラウザがマイク許可をリクエスト
3. MediaRecorderがWebM/Opus形式で音声をキャプチャ
4. 停止時に音声をbase64に変換
5. base64データをtRPC mutationでバックエンドに送信
6. バックエンドがS3ストレージにアップロード
7. Whisper APIが音声を転写
8. 結果がデータベースに保存

### 翻訳プロセス
1. ユーザーが対象言語を選択
2. tRPC mutationがテキストと言語をバックエンドに送信
3. バックエンドがManus LLM API経由でOpenAI GPT-4oを呼び出し
4. 翻訳結果がデータベースに保存
5. フロントエンドが翻訳テキストを表示

### 要約生成プロセス
1. ユーザーが要約タイプを選択（短/中/詳細）
2. tRPC mutationがテキストとタイプをバックエンドに送信
3. バックエンドが適切なプロンプトでOpenAI GPT-4oを呼び出し
4. 要約が生成されてデータベースに保存
5. フロントエンドが要約を表示

## エラーハンドリング

アプリケーションには以下のための包括的なエラーハンドリングが含まれています：
- マイクアクセスが拒否または利用不可
- 音声ファイル形式の非互換性
- API呼び出し中のネットワーク障害
- 転写サービスエラー
- データベース操作の失敗

すべてのエラーはトースト通知でユーザーに表示され、実行可能なメッセージが提供されます。

## パフォーマンス考慮事項

- **音声形式変換**: WebM/OpusはWhisper API互換性のためにWAVに自動変換
- **ファイルサイズ制限**: 最大16MBの音声ファイルサイズ
- **キャッシング**: セッションデータはキャッシュされてデータベースクエリを最小化
- **遅延読み込み**: UIコンポーネントは高速な初期読み込みのためコード分割

## セキュリティ

- **認証不要**: アプリケーションは公開アクセス可能（Manusの設定で制限可能）
- **HTTPS専用**: すべての通信は暗号化
- **S3ストレージ**: 音声ファイルはアクセス制御付きでS3に安全に保存
- **APIキー管理**: 認証情報はManusプラットフォームで管理

## ブラウザ互換性

- Chrome/Chromium 90以上
- Firefox 88以上
- Safari 14以上
- Edge 90以上

## 対応音声形式

- WebM（Opusコーデック）
- MP3
- WAV
- OGG
- M4A
- FLAC

## 対応言語

- 日本語（ja）
- 英語（en）
- スペイン語（es）
- フランス語（fr）
- ドイツ語（de）
- 中国語簡体字（zh-CN）
- 中国語繁体字（zh-TW）
- 韓国語（ko）
- アラビア語（ar）
- ヒンディー語（hi）
- ロシア語（ru）
- ポルトガル語（pt）
- イタリア語（it）
- オランダ語（nl）
- ポーランド語（pl）

## 今後の拡張予定

1. **ユーザーアカウント**: ユーザー認証とセッション管理の追加
2. **履歴管理**: 過去の転写の保存と取得
3. **バッチ処理**: 複数ファイルのアップロード対応
4. **カスタムプロンプト**: ユーザーが翻訳/要約プロンプトをカスタマイズ可能
5. **エクスポート機能**: 転写、翻訳、要約をPDF/DOCX形式でダウンロード
6. **リアルタイム協業**: セッションを他のユーザーと共有
7. **高度な分析**: 使用統計と人気言語の追跡

## トラブルシューティング

### マイクが動作しない
- ブラウザのマイクアクセス許可を確認
- マイクが接続され、動作していることを確認
- 別のブラウザを試す

### 転写が失敗する
- 音声ファイルが破損していないことを確認
- ファイルサイズが16MB以下であることを確認
- インターネット接続が安定していることを確認

### 翻訳/要約エラー
- ManusダッシュボードでAPIクォータ制限を確認
- 環境変数が正しく設定されていることを確認
- サーバーログで詳細なエラーメッセージを確認

## サポートとドキュメント

- **Manusプラットフォーム**: https://manus.im
- **OpenAI API**: https://platform.openai.com/docs
- **tRPCドキュメント**: https://trpc.io
- **Reactドキュメント**: https://react.dev

## ライセンス

このプロジェクトはManusプラットフォーム上での使用を想定して提供されています。

## 貢献

問題報告、機能リクエスト、または貢献については、開発チームにお問い合わせください。

---

**最終更新**: 2025年11月
**バージョン**: 1.0.0
**ステータス**: 本番環境対応
**デプロイURL**: https://aitranscribe-uthyoeln.manus.space
