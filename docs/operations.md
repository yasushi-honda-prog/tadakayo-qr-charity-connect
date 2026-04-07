# 運用ガイド

## 運用の前提
- 決済は PayPay for Developers / 楽天ペイ API を使用する
- Cloud Run + Firestore + Secret Manager + Cloud NAT を前提とする
- Webhookの署名検証と重複排除（idempotency）は必須

## 日次・週次オペレーション
- 決済件数をプロバイダ管理画面とFirestoreで突合
- 失敗/返金イベントの件数を確認し、異常があれば原因を特定
- 寄付者からの問い合わせに備え、決済IDと寄付記録の紐付けを確認

## Webhook運用

### 受信時の必須チェック
1. リクエスト署名の検証
2. 既知イベントの判定（payment.completed / failed / refunded など）
3. 既処理判定（決済ID + イベントIDで重複排除）

### 失敗時の取り扱い
- 署名不一致: 401を返し、監視に通知
- 不正なペイロード: 400を返し、ログに詳細を残す
- 一時障害: 500を返し、プロバイダ側の再送に備える

### 再送・再処理
- 再送が来た場合でも idempotent に処理
- 手動再処理は、Firestoreのステータスを基準に再計算

## 監視とアラート
- Webhook 4xx/5xx 率の急上昇をアラート
- 署名検証失敗率が一定以上になったら即通知
- 決済成功率が異常に低下した場合は運用連絡

## セキュリティ運用
- APIキー/署名鍵は Secret Manager で管理し、ログ出力禁止
- WebhookのIP制限が可能な場合はホワイトリスト化
- PII（氏名/メール/電話番号など）はログに残さない

## 寄付者対応
- Firestoreの寄付記録から決済IDで検索できるようにする
- 領収書の発行フローは、寄付者からの依頼時に対応

## コスト管理
- Cloud NATの固定費 + 通信量の増減を月次で確認
- 決済手数料はプロバイダ管理画面の明細で確認

### Sandbox環境 VPCネットワーキング一時停止（2026-04-08〜）

**背景**: 本番申請見込み未定のため、Cloud NAT + VPCコネクタ + 静的IP の固定費（月約¥3,500）を削減。詳細は ADR-002 参照。

**停止したリソース**:
| リソース | 名前 | 構成値 |
|---|---|---|
| 静的IP | `qr-payment-nat-ip-sandbox` | `34.84.72.66` / PREMIUM / asia-northeast1 |
| Cloud Router | `qr-payment-router-sandbox` | network=`qr-payment-vpc-sandbox` |
| Cloud NAT | `qr-payment-nat-sandbox` | MANUAL_ONLY / ALL_SUBNETWORKS_ALL_IP_RANGES / logs=ERRORS_ONLY |
| VPCコネクタ | `qr-pay-conn-sandbox` | 10.8.0.0/28 / e2-micro / min=2 max=3 / throughput 200-300 |
| Cloud Run egress設定 | `qr-payment-api-sandbox` | `vpc-access-egress=all-traffic` → 解除 |

**残存リソース**: VPC `qr-payment-vpc-sandbox` + サブネット `qr-payment-subnet-sandbox` (10.0.0.0/24) は月額課金なしのため保持。

### 再構築手順（本番申請フェーズ開始時に実施）

```bash
P=tadakayo-qr-connect
R=asia-northeast1

# 1. 静的IP取得（新規IPが割当される。旧 34.84.72.66 は取り戻せない）
gcloud compute addresses create qr-payment-nat-ip-sandbox \
  --region=$R --project=$P --network-tier=PREMIUM

# 2. Cloud Router作成
gcloud compute routers create qr-payment-router-sandbox \
  --network=qr-payment-vpc-sandbox --region=$R --project=$P

# 3. Cloud NAT作成
gcloud compute routers nats create qr-payment-nat-sandbox \
  --router=qr-payment-router-sandbox \
  --nat-custom-subnet-ip-ranges= \
  --nat-all-subnet-ip-ranges \
  --nat-external-ip-pool=qr-payment-nat-ip-sandbox \
  --enable-logging --log-filter=ERRORS_ONLY \
  --region=$R --project=$P

# 4. VPCコネクタ作成
gcloud compute networks vpc-access connectors create qr-pay-conn-sandbox \
  --region=$R --project=$P \
  --network=qr-payment-vpc-sandbox \
  --range=10.8.0.0/28 \
  --machine-type=e2-micro \
  --min-instances=2 --max-instances=3 \
  --min-throughput=200 --max-throughput=300

# 5. Cloud Run に VPCコネクタ再アタッチ
gcloud run services update qr-payment-api-sandbox \
  --region=$R --project=$P \
  --vpc-connector=qr-pay-conn-sandbox \
  --vpc-egress=all-traffic

# 6. 新しい静的IPを決済プロバイダにallowlist登録申請
gcloud compute addresses describe qr-payment-nat-ip-sandbox \
  --region=$R --project=$P --format="value(address)"
```

**所要時間**: 15〜30分。新IPの決済プロバイダ側申請は別途リードタイム。

## 障害時の一次対応
- 決済API障害: 寄付ボタンを停止し、ステータスページに誘導
- Webhook障害: 再送で復旧するまでロールバックせず、ログで追跡

## 参考リンク
- [PayPay for Developers](https://paypay.ne.jp/store-online/)
- [楽天ペイ（オンライン決済）](https://checkout.rakuten.co.jp/biz/)
