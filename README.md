# SAML IdP (Keycloak)

本リポジトリは SAML 検証専用の Keycloak を単体で起動します。
既存スタックに依存せず、デフォルトの bridge ネットワークのみで動作します。

## 1. 前提
- Docker が利用可能であること
- まずは ブラウザからの動作確認（localhost）を主目的とします

## 2. イメージの用意

### A. 本リポジトリの Dockerfile をビルド（推奨）

```sh
# リポジトリ直下（Dockerfile がある場所）
docker build -t saml-idp:24 .
```

B. 公式 Bitnami イメージを利用（ビルド不要）

そのまま使う場合（以降のイメージ名を置き換え）
```
IMAGE=bitnami/keycloak:24
```

以下の例は saml-idp:24 を前提に記載しています。B 案の場合はイメージ名を読み替えてください。

## 3. クイックスタート（起動・確認・停止）

### 起動

```sh
docker run -d \
  --name saml \
  -p 18080:8080 \
  -e KEYCLOAK_ADMIN=admin \
  -e KEYCLOAK_ADMIN_PASSWORD=admin \
  -e KEYCLOAK_DATABASE_VENDOR=dev-file \
  saml-idp:24
```

### アクセス
- 管理コンソール: http://localhost:18080
- 初期ユーザー: admin / admin

### 停止・削除

```sh
docker logs -f saml          # ログ
docker restart saml          # 再起動
docker stop saml             # 停止
docker rm -f saml            # 削除
```
