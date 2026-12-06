# skeleton: Golang用テンプレートプロジェクト

## What is this skeleton?

An answered question from #1, in brief: this is a starting template for a gRPC-first Go microservice setup where each
service runs next to a [Dapr](https://dapr.io) sidecar. The contract layer is protobuf-only — `api/<svc>/v1/*.proto` is
the single source of truth, `buf` generates both the Go stubs (`gen/go`) and an OpenAPIv2/grpc-gateway HTTP surface
(`gen/openapiv2`), so every service is reachable as gRPC (port 50001, routed by the `dapr-app-id` header) and as JSON
over HTTP/2 through the api-gateway (port 58080; `localhost.http` has ready-made requests).

`backend/svc/greeter` and `backend/svc/echo` are the two example services to copy: a proto definition, a thin handler
package, manifests (`manifests/base`, kustomize overlays for localhost/production on a kind cluster), a per-service
Dapr sidecar, and skaffold pipelines (`skaffold dev` for the hot-reload loop, `skaffold run -p production` to deploy).
The Japanese sections below describe the exact steps to rename the template and to add a new service.

## テンプレートを利用してプロジェクトを始める
### プロジェクトのパス変更

下記のコマンドを初回のみ実行してください。

```bash
./init.sh {{ user_name }}/{{ project_name }}

# ex:
#   ./init.sh hogehoge/fugafuga
```

### マイクロサービスの追加

1. `api/{{ マイクロサービス名 }}/v1` にて.protoの追加
1. `backend/svc/{{ マイクロサービス名 }}` にてgRPCアプリケーションの追加
1. `Makefile` にて SERVICES 変数に `backend/svc/{{ マイクロサービス名 }}` を設定
1. `manifests/base/svc-{{ マイクロサービス名 }}.yaml` としてマニフェストの追加
1. `skaffold.app.yaml` にて追加したマイクロサービスのコンテナイメージのビルドを追加

## Requirements

このプロジェクトでは、

- [buf](https://docs.buf.build/)

などを使用します。初回のみ

```bash
make install
```

で必要なツールをインストールしてください。

## for developer
### ProtocolBuffersからコードを生成＆フォーマットやLinterを実施する

```bash
make
```

### ローカル(kind)環境を準備する

```bash
make kind
```

### アプリケーションをビルド＆デプロイする

```bash
make dev
```

### ローカル環境(kind)を削除する

```bash
make clean
```

## Production環境へのデプロイ

下記のコマンドを実施することでデプロイできます。

```bash
make deploy-production
```

もし、デプロイ済みのアプリケーションを削除する場合は

```bash
make destroy-production
```
