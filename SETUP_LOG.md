# active_job_example セットアップログ

## 実行日時
2026-06-15

## 環境情報

- **Ruby**: 2.7.8p225 (2023-03-30)
- **Rails**: 6.0.6.1
- **Node.js**: v24.16.0
- **Yarn**: 4.16.0
- **プロジェクトパス**: `/Users/h_iwao_yri/dev/2026-06-train/pfct-ror-book-admin/active_job_example`

## 実行したコマンド

```bash
# 1. Ruby バージョン設定
rbenv local 2.7.8

# 2. rails_wrapper.rb 作成（logger gem問題の対策）
cat > rails_wrapper.rb << 'EOF'
#!/usr/bin/env ruby
require 'logger'
load Gem.bin_path('railties', 'rails')
EOF

chmod +x rails_wrapper.rb

# 3. プロジェクト作成
ruby rails_wrapper.rb new active_job_example

# 4. bin/rails と bin/rake の修正
# 各ファイルの先頭に `require 'logger'` を追加

# 5. webpacker インストール完了
cd active_job_example
bin/rails webpacker:install
```

## 発生した問題と解決方法

### 問題1: logger gem の NameError

**エラー内容**:
```
uninitialized constant ActiveSupport::LoggerThreadSafeLevel::Logger (NameError)
```

**原因**:
Ruby 2.7.8 + Rails 6.0.x の組み合わせで発生する既知の問題

**解決方法**:
1. `rails_wrapper.rb` を使用してプロジェクト作成
2. 作成後、`bin/rails` と `bin/rake` の先頭に `require 'logger'` を追加

### 問題2: webpacker インストールの中断

**原因**:
プロジェクト作成時の logger エラーにより webpacker:install タスクが中断

**解決方法**:
bin/rails と bin/rake を修正後、手動で実行:
```bash
bin/rails webpacker:install
```

## プロジェクト構造

```
active_job_example/
├── app/
│   ├── assets/
│   ├── channels/
│   ├── controllers/
│   ├── helpers/
│   ├── javascript/
│   ├── jobs/          # ← Active Job関連のディレクトリ
│   ├── mailers/
│   ├── models/
│   └── views/
├── bin/
│   ├── rails          # logger require 追加済み
│   ├── rake           # logger require 追加済み
│   ├── setup
│   ├── webpack
│   └── webpack-dev-server
├── config/
│   ├── webpack/       # webpacker設定
│   ├── application.rb
│   ├── database.yml
│   ├── routes.rb
│   └── webpacker.yml
├── db/
├── test/
├── .ruby-version      # 2.7.8
├── Gemfile
├── Gemfile.lock
├── package.json
├── yarn.lock
└── README.md
```

## 動作確認

```bash
$ bin/rails -v
Rails 6.0.6.1

$ ruby -v
ruby 2.7.8p225 (2023-03-30 revision 1f4d455848) [arm64-darwin25]
```

## 次のステップ

Active Job の学習を始める準備が整いました。以下のコマンドで開発を開始できます：

```bash
# データベース作成
bin/rails db:create

# サーバー起動
bin/rails server

# ジョブ生成
bin/rails generate job JobName

# コンソール起動
bin/rails console
```

## 参考資料

- セットアップガイド: `../RAILS_SETUP_GUIDE.md`
- Rails Guides - Active Job: https://guides.rubyonrails.org/active_job_basics.html
