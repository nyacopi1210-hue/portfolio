# AWS Webインフラストラクチャポートフォリオ

ALB・EC2・RDSを使った3層Webアーキテクチャを構築した。

初期構築ではHTTPで動作確認を行い、その後、独自ドメイン・Route 53・ACMを追加してHTTPS化した。


## 構成図

![AWS構成図](docs/architecture.png)


## 30秒サマリ


- AWS上で、セキュリティとコストを考慮したWebシステム構成を設計・構築することを課題とした。
- ALB、EC2×2、RDS、NAT Gateway、Route 53、ACMを使用した。
- 2AZ構成とし、ALBをPublic Subnet、EC2とRDSをPrivate Subnetに配置した。
- ALB経由でのWeb表示、2台のEC2からRDSへの接続、Private Subnet内のEC2から外向き通信ができることを確認した。
- 独自ドメインを取得し、Route 53でALBへの名前解決を設定した。
- ACMでSSL/TLS証明書を発行し、ALBにHTTPSリスナーを設定した。


## 検証結果

### Webサーバの動作確認

`systemctl status nginx` を実行し、2台のEC2で `active (running)` を確認した。

### EC2 → RDS の接続確認

```bash
mysql -h <RDS_ENDPOINT> -u <DB_USER> -p
```

出力（抜粋）

```text
Welcome to the MySQL monitor.
```

2台のEC2からRDSへ接続できることを確認した。

### EC2 → Internet の通信確認

`curl https://checkip.amazonaws.com` を実行し、2台のPrivate EC2から外向きIPアドレスが返ることを確認した。これにより、NAT Gateway経由でインターネットへ通信できることを確認した。

### ALBの冗長化確認

EC2を1台停止し、停止側が `Unused`、稼働中のEC2が `Healthy` になることを確認した。
ALB経由で稼働中EC2のWebページが表示され、1台停止時でもサービスを継続できることを確認した。

### HTTPS通信の確認

独自ドメインへ https:// でアクセスし、Webページが正常に表示されることを確認した。
Route 53で独自ドメインからALBへの名前解決を行い、ACMで発行したSSL/TLS証明書をALBのHTTPSリスナーに設定した。これにより、利用者からALBまでの通信をHTTPS化した。


## 判断の記録

[Decision Logを見る](docs/design-log.md)


## 1番詰まったところ

- **症状**：EC2を1台停止後も、ブラウザでは停止側のページが表示された。
- **立てた仮説**：ALBの切り替え不良、稼働中EC2の応答不良、ブラウザキャッシュ。
- **確かめたこと**：
  - Target Groupで、稼働中EC2が `Healthy`、停止側が `Unused` になっていることを確認した。
  - EC2にSSH接続し、`curl localhost` を実行。nginxが正しいページを返すことを確認した。
  - PCのPowerShellで `curl http://<ALB_DNS_NAME>` を実行。ALB経由で稼働中EC2のページが返ることを確認した。
- **直した箇所**：設定変更は行わず、シークレットモードで再確認した。正常表示されたため、ブラウザキャッシュの影響と判断した。


## 作り直すなら

- RDS：Single-AZ → Multi-AZ化して可用性を高める。
- NAT Gateway：1台 → 各AZに配置して単一障害点を減らす。
- ~~通信：HTTP → ACMを利用してHTTPS化する。~~
　→対応済み：HTTP→ACMを利用してHTTPS化を実施。
- 構築方法：手動 → TerraformでIaC化し、再現性を高める。
- ※ 現在、上記の改善点を踏まえ、TerraformによるIaC化に取り組んでいます。
      [Terraform版ポートフォリオはこちら](https://github.com/nyacopi1210-hue/aws-terraform-portfolio)（作成中）
