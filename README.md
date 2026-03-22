# Claude Code 環境

## プロジェクト概要
Claude Code は、AI モデルである Claude を利用するための Docker ベースの環境です。このプロジェクトは、Claude を簡単に導入し、開発者が自分のアプリケーションに組み込むのを助けることを目的としています。

## 特徴
- Docker による簡単な環境構築
- 複数の環境設定をサポー���
- スムーズなインストールと使用方法
- Docker Compose による管理

## 要件
- Docker のインストール
- Docker Compose のインストール

## インストール手順
1. リポジトリをクローンします。
   ```bash
   git clone https://github.com/shinji-infosys/container-claude-code.git
   cd container-claude-code
   ```
2. 必要な Docker イメージをビルドします。
   ```bash
   docker-compose build
   ```

## 使用方法
`docker-compose up` コマンドを使ってアプリケーションを起動します。
```bash
docker-compose up
```
このコマンドを実行すると、必要なコンテナが立ち上がり、Claude を利用する準備が整います。

## Docker Compose の使用
Docker Compose を使用してプロジェクトを簡単に管理し、サービスを起動することができます。
通常のサービスを開始するには、以下のコマンドを実行します。
```bash
docker-compose up
```

コンテナを停止するには、以下のコマンドを実行します。
```bash
docker-compose down
```