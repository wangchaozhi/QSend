<div align="center">

<img src="docs/logo.svg" width="96" height="96" alt="QSend Logo" />

# QSend

**軽量・高速なネイティブ C++ デスクトップ HTTP API ワークベンチ — ローカルコレクション、環境変数管理、Postman インポート／エクスポート対応。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/QSend?color=007aff&label=Release)](https://github.com/wangchaozhi/QSend/releases)
[![Build, test and release](https://github.com/wangchaozhi/QSend/actions/workflows/ci-release.yml/badge.svg)](https://github.com/wangchaozhi/QSend/actions/workflows/ci-release.yml)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/QSend?style=flat&color=f59e0b)](https://github.com/wangchaozhi/QSend/stargazers)

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/QSend/releases/latest)

</div>

---

QSend は、ネイティブ C++17（Qt Widgets / Qt Network / CMake）で構築されたデスクトップ向け HTTP API デバッグツールです。Postman でよく行う日常的なリクエスト送信・レスポンス検証・ローカルコレクション・環境変数管理に焦点を当てた拡張可能な MVP です。

**[開発ロードマップ](ROADMAP.md)**：マルチリクエストワークベンチ、Postman v2.1/v3.0 移行、スクリプト・自動化、API 仕様、マルチプロトコル、チームコラボレーションに向けた段階的な計画をまとめています（計画項目は未実装です）。

![QSend デスクトップ UI](docs/images/qsend-preview.png)

Windows x64・macOS Universal・Linux x64 の CI ビルド、18 件の機能テスト、デプロイパッケージの起動検証をすべて通過しており、Windows では公開 HTTPS に対する実機検証も完了しています。詳細は [TEST_REPORT.md](TEST_REPORT.md) を参照してください。

## ダウンロードと実行

[GitHub Releases](https://github.com/wangchaozhi/QSend/releases) からお使いの環境に合わせてダウンロードしてください：
- **Windows x64**：解凍して `QSend.exe` を実行
- **macOS Universal**：`QSend.app` を実行
- **Linux x64**：解凍して `./run-qsend.sh` を実行

パッケージ内の依存ファイルはそのまま保持してください。Qt の別途インストールは不要です。

CMake バージョンと一致する `vX.Y.Z` タグをプッシュすると、3 プラットフォームのビルド・テスト・検証・自動リリースが実行されます。詳細は [docs/RELEASING.md](docs/RELEASING.md) を参照してください。

オフラインデモを試す場合は、ソースディレクトリで `python scripts/run-demo-server.py` を起動し、アプリ内で `examples/local-demo.postman_collection.json` をインポートしてください（`127.0.0.1:8765` のみ待ち受け、`Ctrl+C` で終了）。Python はこの任意デモサーバーのみで使用し、アプリ本体はネイティブ C++ です。

## 主な機能

- 一般的な HTTP メソッドおよびカスタムメソッド、有効／無効切替可能なクエリパラメータとヘッダー。
- 4 種類のボディ形式：なし、JSON、プレーンテキスト、`application/x-www-form-urlencoded`。
- Bearer Token、Basic 認証、`{{variable}}` 形式の環境変数展開。
- 非同期リクエスト、タイムアウト設定、キャンセル、同一オリジンへの自動リダイレクト（最大 10 回）。
- ステータスコード、所要時間、サイズ、レスポンスヘッダー、生レスポンス、JSON 整形ビューア。
- ローカルコレクション、実行履歴、複数環境管理、Postman v2.1 Collection JSON のインポート／エクスポート。
- cURL コマンドコピー、レスポンスコピー、ファイル保存。

レスポンスは最大 **10 MiB** まで保持し、超過時は受信を停止して切り捨て通知を表示します。4xx/5xx レスポンスのボディも確認可能です。自動リダイレクトは同一オリジン（スキーム・ホスト・ポート一致）に限定され、クロスオリジンはブロックされます。

## ソースからのビルド

CMake 3.21+、C++17 対応コンパイラ、Qt 6.5+（**Widgets / Network**、テスト有効時は **Qt Test**）が必要です。Windows ではコンパイラと一致する Qt パッケージ（例：MSVC 2022 x64 と `msvc2022_64`）を使用してください。

Qt Creator で `CMakeLists.txt` を開き、対応する Qt 6 Kit を選択してビルド・実行できます。

Windows では付属のビルドスクリプトも利用できます：

```powershell
.\scripts\build-windows.ps1 -QtPath C:\Qt\6.8.3\msvc2022_64 -DeployDir .\dist
```

コマンドラインからのビルド例：

```sh
cmake -S . -B build -DCMAKE_PREFIX_PATH="<Qt インストール先>/<バージョン>/<ツールチェーン>" -DBUILD_TESTING=ON
cmake --build build --config Release --parallel
ctest --test-dir build -C Release --output-on-failure
```

Linux / macOS の単一構成ジェネレータでは `-DCMAKE_BUILD_TYPE=Release` を指定してください。Windows（x64 Native Tools Command Prompt for VS 2022）での完全な例：

```bat
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DCMAKE_PREFIX_PATH="C:/Qt/6.8.3/msvc2022_64" -DBUILD_TESTING=ON
cmake --build build --config Release --parallel
set "PATH=C:\Qt\6.8.3\msvc2022_64\bin;%PATH%"
ctest --test-dir build -C Release --output-on-failure
build\Release\QSend.exe
```

Windows で依存ランタイムを収集する例：

```bat
mkdir dist
copy build\Release\QSend.exe dist\QSend.exe
C:\Qt\6.8.3\msvc2022_64\bin\windeployqt.exe --release dist\QSend.exe
```

## 使い方

1. 新規リクエストを作成し、名前・HTTP メソッド・`http://` または `https://` から始まる URL を入力します。
2. **Params** / **Headers** にキーと値を追加します（チェックを外すと保持したまま送信対象外にできます）。
3. **Body** と **Auth** を設定して送信します。
4. 保存したリクエストは左側のコレクションから、過去の送信は履歴から復元できます。

環境変数は二重波括弧で記述します（例：`{{baseUrl}}/api/users`、`{{token}}`）。未定義の変数が参照されている場合は送信前にエラーを表示します。

Form ボディは **1 行につき `key=value`** で入力すると、UTF-8 で自動 URL エンコードされます（スペースは `+`）。最初の `=` でキーと値を分割し、空の値や重複キーもサポートします。

cURL エクスポートは **POSIX shell** 形式のクォートを使用し（Bash / zsh / Git Bash 向け）、展開後の認証情報を含みます。クロスオリジンリダイレクト仕様の違いから `-L` は自動付与しません。

## データ保存と互換範囲

コレクション・履歴・環境変数・認証設定は `QStandardPaths::AppDataLocation` 配下の `workspace.json` に**平文 JSON（非暗号化）**として保存されます（Windows の既定は `%APPDATA%\QSend\QSend\workspace.json`）。`QSend.exe --workspace path/to/workspace.json` で独立ワークスペースを指定できます。ショートカット：`Ctrl+Enter` 送信、`Ctrl+S` 保存、`Ctrl+N` 新規作成。プレビューは先頭 1 MiB まで表示し、保存時は受信済みデータ（最大 10 MiB）を書き出します。

Postman インポートはネストされたフォルダ（`フォルダ / リクエスト` として展開）、クエリパラメータ、ヘッダー、生 JSON/テキスト、urlencoded フォーム、Bearer/Basic 認証に対応します。

現在、WebSocket・gRPC・JavaScript スクリプト／アサーション・クラウド同期・OAuth フロー・multipart アップロード・証明書管理・自動 Cookie 管理は未対応です。

## コード構成

```text
src/
  main.cpp                  エントリーポイント
  core/
    models.*                リクエスト・レスポンス・ワークスペースモデルと変数展開
    requestengine.*         リクエスト構築、非同期通信、キャンセル・タイムアウト、cURL 出力
    workspacestore.*        JSON 永続化と Postman Collection インポート／エクスポート
  ui/
    mainwindow.*            メインウィンドウ、リクエストエディタ、レスポンスビューア
    keyvaluetable.*         有効／無効切替可能なキー・バリューテーブル
    jsonhighlighter.*       JSON シンタックスハイライター
    theme.h                 UI テーマ定義
tests/
  core_tests.cpp            ローカル HTTP ピアと永続化テスト
  ui_tests.cpp              UI フローテスト
```

## ライセンス

QSend のソースコードは [MIT License](LICENSE) の下で公開されています。Qt およびその他のサードパーティコンポーネントは各ライセンスに従います。
