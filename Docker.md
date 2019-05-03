# Docker
## docker-compose
複数のコンテナを使う Docker アプリケーションを、定義・実行するツール   
`docker-compose.yml`に定義したアプリケーションを構成する各サービスをコマンド一つでビルド、実行ができる  

## docker-compose exec
docker-composeで起動したコンテナにbashで入ったりコマンドを渡すことができる   
`$ docker-compose exec [サービス名] [コマンド]`
