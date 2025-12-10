# 最終課題：Webベースファイル管理システムの設計と構築

## 1. 目的と概要

### 1.1 目的

本課題では、Windows環境上のWSL (Windows Subsystem for Linux) およびDocker技術を活用し、Webブラウザ経由でファイル操作が可能なファイルサーバー環境を構築する。これにより、OSの初期設定からコンテナ仮想化技術を用いたサービスデプロイ、永続化データ管理までの一連のサーバー構築技術を習得することを目的とする。

### 1.2 完成条件

- ホストOS（Windows）のWebブラウザから http://localhost:8080 へアクセスし、管理画面へのログインが可能であること
- GUI上でファイルのアップロード、ダウンロード、ディレクトリ作成等の基本操作が正常に動作すること
- データの永続化が設定され、コンテナ再起動後もデータが保持されること

## 2. システム構成

### 2.1 構成概要

本システムは、Dockerコンテナ上で動作する軽量ファイルマネージャー「FileBrowser」を採用する。ホストOS（Windows）とコンテナ間でのポートフォワーディングおよびボリュームマウントにより、サービスの提供とデータの永続化を実現する。

```
User (Host Browser) --HTTP:8080--> Container: FileBrowser
                                     |
                                     +-- Mount /srv --> ./files (データ領域)
                                     |
                                     +-- Mount /database --> ./filebrowser.db (設定DB)
```

### 2.2 ポート・ネットワーク設計

| 項目 | 設定値 | 備考 |
|------|--------|------|
| コンテナイメージ | `filebrowser/filebrowser:latest` | Alpine Linuxベースの軽量イメージ |
| 内部ポート | 80/tcp | コンテナ内Webサーバーポート |
| 公開ポート | 8080/tcp | ホスト側アクセスポート |
| ネットワーク | default (bridge) | Dockerデフォルトブリッジネットワーク |

## 3. 事前環境構築

### 3.1 前提条件

- 対象 OS とバージョン（例）
  - Windows 10 (バージョン 2004 以降) または Windows 11
  - 管理者権限（Administrator）を有していること
- 実行環境（例）
  - ローカル仮想環境: WSL2 (Windows Subsystem for Linux 2)
  - ディストリビューション: Ubuntu (20.04 LTS または 22.04 LTS 推奨)
- 利用ツール・パッケージ管理手段
  - **apt**: OSパッケージの管理・更新
  - **curl**: Dockerインストールスクリプトの取得
  - **docker**: コンテナランタイムおよびエンジン (Docker CE)
  - **docker** compose: マルチコンテナ・アプリケーションの定義・実行 (Docker Compose V2)
  - **nano**: 設定ファイルの編集
  - **FileBrowser**: 本システムで構築するWebファイル管理アプリケーション（Dockerイメージとして利用）
- ネットワーク条件
  - **運用形態**: ローカルネットワーク限定運用（インターネットへの公開は行わない）
  - **アクセスURL**: http://localhost:8080
  - **通信プロトコル**: HTTP（TLS/SSLによる暗号化は実装しないため、信頼できるネットワーク内での利用を前提とする）
- その他注意事項
  - **ユーザーID/グループID**: WSLデフォルトユーザーのIDである 1000 (PUID/PGID) を使用し、権限問題を回避する。
  - **ポート競合**: ホスト側の 8080 番ポートを使用するため、Skypeや他の開発サーバー等が同ポートを使用していないことを事前に確認する。

### 3.2 WSL (Ubuntu) の導入

Windows上でLinux環境を実行するため、WSL2およびUbuntuディストリビューションを導入する。

#### WSLの有効化

PowerShell（管理者権限）にて以下のコマンドを実行し、完了後にOSを再起動する。

```powershell
wsl --install
# wsl --install : WSL2およびデフォルトディストリビューション(Ubuntu)をインストールする
```

#### 初期設定

再起動後に起動するターミナルにて、UNIXユーザー名およびパスワードを設定する。

### 3.3 Docker Engine のインストール

Ubuntu環境にて、Docker実行環境を構築する。

#### パッケージの更新とインストール

```bash
sudo apt update && sudo apt upgrade -y
# sudo apt update     : パッケージリストを最新に更新する
# sudo apt upgrade -y : インストール済みパッケージを最新バージョンにアップグレードする（-y で確認を自動承認）

curl -fsSL https://get.docker.com -o get-docker.sh
# curl -fsSL https://get.docker.com -o get-docker.sh : Docker公式のインストールスクリプトをダウンロードして get-docker.sh に保存する
# -f : HTTPエラーをサイレント処理、-s : 進捗表示なし、-S : エラーのみ表示、-L : リダイレクト追跡

sudo sh get-docker.sh
# sudo sh get-docker.sh : ダウンロードしたスクリプトを実行してDockerをインストールする
```

#### 権限設定

一般ユーザーでDockerコマンドを実行可能にするため、ユーザーをdockerグループに追加する。<br>
(これを行っても実行できなかった場合、以下のdockerから始まるコマンドの前にsudoをつければ良い。)

```bash
sudo usermod -aG docker $USER
# sudo usermod -aG docker $USER : 現在のユーザー（$USER）をdockerグループに追加する（-a : 追加、-G : グループ指定）
```

> **注意**: 設定反映のため、コマンド実行後にセッションを再起動（ターミナルの再立ち上げ）すること。

## 4. 実装手順

### 4.1 プロジェクトディレクトリの作成

本システムに必要な設定ファイルおよびデータ領域を配置するディレクトリを作成する。

```bash
mkdir ~/file-server
# mkdir ~/file-server : ホームディレクトリ直下に "file-server" という新しいディレクトリを作成する

cd ~/file-server
# cd ~/file-server : 作成したディレクトリに移動する
```

### 4.2 永続化領域の準備

コンテナ破棄時にデータが消失しないよう、ホスト側にマウントするディレクトリとデータベースファイルを事前に作成する。

```bash
mkdir files
# mkdir files : ファイル保存用のディレクトリを作成する

touch filebrowser.db
# touch filebrowser.db : 設定データベース用の空ファイルを作成する
```

### 4.3 環境変数の定義 (.env)

構成管理の観点から、ユーザーID等の環境依存値を .env ファイルに分離して管理する。

```bash
nano .env
# nano .env : nano エディタで .env ファイルを新規作成・編集する
```

```env
# filepath: .env

# 実行ユーザーID設定（各自の環境のIDに置き換えてください）
PUID=1000
PGID=1000

# タイムゾーン（環境に応じて変更）
TZ=Asia/Tokyo
```

> **nano の保存方法**: 編集後、`Ctrl + O` でファイル名を確認して `Enter` キーを押す。その後 `Ctrl + X` でエディタを終了する。

### 4.4 Docker Compose 定義 (.yml)

コンテナの構成定義を行う。

```bash
nano docker-compose.yml
# nano docker-compose.yml : nano エディタで docker-compose.yml ファイルを新規作成・編集する
```

```yaml
# filepath: docker-compose.yml

services:
  filebrowser:
    image: filebrowser/filebrowser:latest
    container_name: filebrowser
    # 環境変数から実行ユーザーを指定
    user: ${PUID}:${PGID}
    ports:
      - "8080:80"
    volumes:
      # データ領域のバインドマウント
      - ./files:/srv
      # データベースのバインドマウント
      - ./filebrowser.db:/database/filebrowser.db
    # 自動再起動設定（OS起動時も自動起動）
    restart: always
    security_opt:
      - no-new-privileges:true
```

> **nano の保存方法**: 編集後、`Ctrl + O` でファイル名を確認して `Enter` キーを押す。その後 `Ctrl + X` でエディタを終了する。

## 5. サービスの起動と管理

### 5.1 サービスのデプロイ

Docker Composeを使用してコンテナをバックグラウンドモードで起動する。設定ファイル（docker-compose.yml）を変更した際も、このコマンドを実行することで変更が反映される。

```bash
docker compose up -d
# docker compose up -d : docker-compose.yml に基づいてコンテナをバックグラウンドで起動する（-d : デタッチモード）
```

### 5.2 運用コマンド一覧

| 目的 | コマンド | 動作詳細 |
|------|---------|---------|
| 停止・削除 | `docker compose down` | コンテナとネットワークを停止・削除する。マウントしているデータ（filesフォルダ等）は消えない。 |
| 一時停止 | `docker compose stop` | コンテナを削除せず、プロセスのみ停止する。 |
| 再開 | `docker compose start` | stop で停止したコンテナを再開する。 |
| 再起動 | `docker compose restart` | 動作が不安定な場合などに、プロセスを再起動する。 |
| ログ確認 | `docker compose logs` | エラーログなどを確認する。リアルタイムで見たい場合は `docker compose logs -f` を使用。 |
| 状態確認 | `docker compose ps` | コンテナが起動中（Up）か、停止中（Exited）かを確認する。 |
| 更新 | `docker compose pull` | 最新のDockerイメージをダウンロードする。その後 `up -d` することでバージョンアップが可能。 |

## 6. 動作検証

### 6.1 稼働確認

コンテナが正常に起動していることを確認する。STATUSが Up となっていること。

```bash
docker compose ps
# docker compose ps : docker-compose.yml で定義したサービスの状態を表示する（STATUS が Up なら正常起動）
```

### 6.2 初期パスワードの確認

FileBrowserの初回起動時、セキュリティ強化のためランダムなパスワードが自動生成されます。以下のコマンドでログを確認し、初期パスワードを取得してください。

```bash
docker compose logs filebrowser
# docker compose logs filebrowser : filebrowser コンテナのログを全て表示する
```

ログ内に以下のような行を探してください：

```
User 'admin' initialized with randomly generated password: xxxxxxxxxx
```

表示されたランダムな文字列がパスワードです。このパスワードを使用して、以下の認証情報でログインしてください。

### 6.3 ブラウザアクセス確認

ホストOSのブラウザより http://localhost:8080 へアクセスし、以下の初期認証情報にてログインを行う。

| 項目 | 値 |
|------|-----|
| Username | admin |
| Password | （ログから確認したランダムパスワード） |

> **注意**: ログイン不可の場合は後述のトラブルシューティングを参照。

### 6.4 機能検証

以下の操作を行い、正常に動作することを確認した。

- **アップロード**: ローカルの任意のファイルをドラッグ＆ドロップでアップロードできること
- **永続化確認**: コンテナを `docker compose down` で削除した後、再度 `up -d` で起動しても、アップロードしたファイルが消失せずに残っていること

## 7. トラブルシューティング

### 7.1 ログイン認証エラー

**現象**: 初期パスワードでログインできず、「Invalid username or password」となる。

**原因**: FileBrowserの初回起動時に生成されたランダムパスワードが誤っている、または確認できていない場合があります。

**対処**:

#### 方法1: ログからパスワードを再確認する（推奨）

以下のコマンドでログを表示し、ランダムに生成されたパスワードを再度確認します。

```bash
docker compose logs filebrowser | grep "randomly generated password"
# docker compose logs filebrowser : filebrowser コンテナのログを全て表示する
# | grep "randomly generated password" : パイプでフィルタリングし、パスワード関連の行のみ表示する
```

> **ヒント**: ログが多い場合は上記のようにgrepで検索することで、パスワード行を素早く見つけられます。

#### 方法2: パスワードを強制リセットする

ログからパスワードが確認できない場合は、パスワードを強制リセットします。この際、データベースがロックされている可能性があるため、一度コンテナを停止してから実行します。

```bash
docker compose stop
# docker compose stop : 実行中のコンテナを停止する（削除はしない）

docker compose run --rm filebrowser -d /database/filebrowser.db users update admin --password password_admin_123
# docker compose run --rm filebrowser ... : 一時的なコンテナを起動してコマンドを実行し、終了後に削除する
# -d /database/filebrowser.db : データベースファイルのパスを指定する
# users update admin : admin ユーザーの情報を更新する
# --password password_admin_123 : 新しいパスワードを設定する（12文字以上推奨）

docker compose start
# docker compose start : 停止しているコンテナを再開する
```

> **注意**: `password_admin_123` は手順書用のダミーパスワードです。ログイン後、管理画面から必ず強固なパスワードに変更してください。

### 7.2 権限エラー (Permission Denied)

**現象**: ファイルアップロード時にエラーが発生する、または設定が保存できない。

**原因**: マウント先のディレクトリ所有権が root になっている。

**対処**:

```bash
sudo chown -R $USER:$USER ./files ./filebrowser.db
# sudo chown -R $USER:$USER ./files ./filebrowser.db : files ディレクトリと filebrowser.db ファイルの所有者を現在のユーザーに変更する
# -R : ディレクトリ内のファイルを再帰的に処理する

docker compose restart
# docker compose restart : 実行中のコンテナを再起動する
```

### 7.3 コンテナ名の競合エラー (Conflict)

**現象**: `docker compose up -d` 実行時に `Conflict. The container name "/filebrowser" is already in use` というエラーが発生する。

**原因**: 過去に作成した同名のコンテナが残存している（停止のみで削除されていない、または失敗したコンテナが残っている）。

**対処**:

```bash
docker rm -f filebrowser
# docker rm -f filebrowser : "filebrowser" という名前のコンテナを強制削除する（-f : 強制終了して削除）

docker compose up -d
# docker compose up -d : docker-compose.yml に基づいてコンテナをバックグラウンドで起動する（-d : デタッチモード）
```

### 7.4 ポート競合エラー (Port Allocated)

**現象**: 起動時に `Bind for 0.0.0.0:8080 failed: port is already allocated` というエラーが出る。

**原因**: 他のアプリケーション（Skype、他のWebサーバーなど）が既に8080番ポートを使用している。

**対処**: `docker-compose.yml` を編集し、左側のポート番号を変更する（例: `8081:80`）。変更後は http://localhost:8081 でアクセスする。

### 7.5 データベース破損 (Database Malformed)

**現象**: ログに `database disk image is malformed` や `panic` が表示され、コンテナが再起動を繰り返す（Restarting状態になる）。

**原因**: コンテナ稼働中にPCを強制終了するなどして、データベースファイルが壊れた場合に発生する。

**対処**: データベースファイルを削除し、初期化状態から再構築する（※アップロードしたファイル自体は消えない）。

```bash
docker compose down
# docker compose down : 実行中のコンテナとネットワークを停止・削除する

rm filebrowser.db
# rm filebrowser.db : 破損したデータベースファイルを削除する

touch filebrowser.db
# touch filebrowser.db : 新しい空のデータベースファイルを作成する

docker compose up -d
# docker compose up -d : docker-compose.yml に基づいてコンテナをバックグラウンドで起動する（-d : デタッチモード）
```

> **注意**: この対処を行うと、パスワードもリセットされ、初回起動時に新しいランダムパスワードが生成されます。ログから新しいパスワードを確認してください。

### 7.6 接続不可 (Connection Refused / Timeout)

**現象**: ブラウザで localhost:8080 にアクセスしてもページが表示されない。

**対処**:

```bash
docker compose ps
# docker compose ps : docker-compose.yml で定義したサービスの状態を表示する（STATUS が Up なら正常起動）

docker compose logs
# docker compose logs : 全サービスのログを表示してエラーを確認する
```

1. `docker compose ps` で STATUS が Up になっているか確認する
2. Exited の場合は `docker compose logs` でエラーを確認する
3. Windows側のファイアウォールやセキュリティソフトが通信を遮断していないか確認する
4. 一時的に無効化して接続できる場合は、ファイアウォールのルールにポート8080の許可を追加する

## 8. セキュリティ配慮

本環境は開発・学習用途を想定しているため、本番運用の際は以下のセキュリティ対策を実施すること。

### 8.1 初期パスワードの変更（必須）

FileBrowserの初回起動時に生成されたランダムパスワードは、ログイン後に必ず強固なパスワードに変更してください。管理画面内の設定メニューから実行可能です。

```bash
docker compose stop
# docker compose stop : 実行中のコンテナを停止する（削除はしない）

docker compose run --rm filebrowser -d /database/filebrowser.db users update admin --password your_strong_password_here
# docker compose run --rm filebrowser ... : 一時的なコンテナを起動してコマンドを実行し、終了後に削除する
# -d /database/filebrowser.db : データベースファイルのパスを指定する
# users update admin : admin ユーザーの情報を更新する
# --password your_strong_password_here : 新しいパスワードを設定する（12文字以上推奨）

docker compose start
# docker compose start : 停止しているコンテナを再開する
```

> **重要**: 初期ランダムパスワード運用を避け、強固で予測不可能なパスワードへの変更を強制します。

### 8.2 アクセス制限

#### 方法1: ファイアウォール設定（Windows側）

ローカルネットワークのみからのアクセスに限定する場合、ファイアウォールでアクセス元を制限する。

```powershell
New-NetFirewallRule -DisplayName "FileBrowser" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8080 -RemoteAddress 127.0.0.1
# New-NetFirewallRule ... : Windows ファイアウォール規則を新規作成する
# -DisplayName "FileBrowser" : ルール名を "FileBrowser" とする
# -Direction Inbound : 受信トラフィックのみを対象とする
# -Action Allow : マッチしたトラフィックを許可する
# -Protocol TCP : TCP プロトコルを指定する
# -LocalPort 8080 : ローカル ポート 8080 を指定する
# -RemoteAddress 127.0.0.1 : リモートアドレス 127.0.0.1（ローカルホストのみ）に制限する
```

#### 方法2: リバースプロキシの導入

Nginxなどを前段に配置し、TLS（SSL）終端を行うことで、通信の暗号化を実現する。

### 8.3 通信の暗号化（本番環境）

本環境ではHTTPを使用しているため、ローカル環境以外での運用には適さない。

以下の対策を検討すること：

- **自己署名証明書の使用**: テスト環境用のHTTPS対応
- **Let's Encrypt**: インターネット公開時の無料SSL証明書取得
- **VPN接続**: リモートアクセス時の暗号化通信確保

### 8.4 ファイルシステムの権限設定

コンテナ内でのファイル操作権限を適切に設定する。

```bash
chmod 700 ./files
# chmod 700 ./files : files ディレクトリのアクセス権限を設定する（7=所有者は読み書き実行可、0=グループ不可、0=その他不可）

chmod 600 ./filebrowser.db
# chmod 600 ./filebrowser.db : filebrowser.db ファイルのアクセス権限を設定する（6=所有者は読み書き可、0=グループ不可、0=その他不可）

ls -l
# ls -l : files と filebrowser.db の所有者が現在のユーザーであることを確認する（詳細リスト表示）
```

### 8.5 .env ファイルの秘密情報管理

`.env` ファイルには環境依存情報が含まれるため、バージョン管理システムから除外すること。

```bash
echo ".env" >> .gitignore
# echo ".env" >> .gitignore : .env ファイルを .gitignore に追記する（>> は追記、> は上書き）

echo "filebrowser.db" >> .gitignore
# echo "filebrowser.db" >> .gitignore : filebrowser.db ファイルを .gitignore に追記する

echo "files/" >> .gitignore
# echo "files/" >> .gitignore : files ディレクトリを .gitignore に追記する
```

### 8.6 ログの監視と保存

エラーや異常アクセスを検知するため、定期的にログを確認する。

```bash
docker compose logs -f filebrowser
# docker compose logs -f filebrowser : filebrowser コンテナのログをリアルタイムで表示する（-f : follow モード、終了は Ctrl+C）

docker compose logs filebrowser > filebrowser.log
# docker compose logs filebrowser > filebrowser.log : filebrowser コンテナのログをファイルに保存する（> はリダイレクト）
```

## 9. 参考資料

- https://github.com/filebrowser/filebrowser
- https://note.com/tama_774/n/n7cf570d2e538
- https://qiita.com/Shiro-neko-kamen/items/82cbdfaeb291164333be