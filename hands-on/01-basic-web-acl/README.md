# ハンズオン1: 基本的なWeb ACLの作成

## 目標
AWS WAFの基本を学び、CloudFrontとALBを保護する最初のWeb ACLを作成します。

## 所要時間
約60分

## 前提条件
- AWSアカウント
- AWS CLIがインストール・設定済み
- 基本的なAWSの知識

## 概算コスト
- Web ACL: $5/月
- ルール: $1〜3/月
- リクエスト: テストトラフィックでは$1未満
- **合計: 約$10/月以下**

## 学習内容
1. Web ACLの作成
2. 基本的なルールの追加
3. リソースへの関連付け
4. テストとログの確認

---

## ステップ1: 環境準備

### 1.1 テスト用ALBの作成 (既存のALBがない場合)

#### CloudFormationテンプレート保存

`test-alb.yaml` として保存:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Test ALB for WAF Hands-on'

Parameters:
  VpcId:
    Type: AWS::EC2::VPC::Id
    Description: Select your VPC
  SubnetIds:
    Type: List<AWS::EC2::Subnet::Id>
    Description: Select at least 2 subnets in different AZs

Resources:
  # セキュリティグループ
  ALBSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Security group for test ALB
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0
      Tags:
        - Key: Name
          Value: waf-test-alb-sg

  # Application Load Balancer
  TestALB:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Name: waf-test-alb
      Scheme: internet-facing
      Type: application
      Subnets: !Ref SubnetIds
      SecurityGroups:
        - !Ref ALBSecurityGroup
      Tags:
        - Key: Name
          Value: waf-test-alb

  # ターゲットグループ (ダミー)
  TargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      Name: waf-test-tg
      Port: 80
      Protocol: HTTP
      VpcId: !Ref VpcId
      HealthCheckEnabled: false
      TargetType: ip

  # リスナー
  Listener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      DefaultActions:
        - Type: fixed-response
          FixedResponseConfig:
            StatusCode: '200'
            ContentType: text/plain
            MessageBody: 'Hello from WAF Test ALB!'
      LoadBalancerArn: !Ref TestALB
      Port: 80
      Protocol: HTTP

Outputs:
  ALBArn:
    Description: ARN of the test ALB
    Value: !Ref TestALB
    Export:
      Name: WAFTestALBArn

  ALBDNS:
    Description: DNS name of the test ALB
    Value: !GetAtt TestALB.DNSName
    Export:
      Name: WAFTestALBDNS
```

#### デプロイ

```bash
# VPCとSubnetのIDを確認
aws ec2 describe-vpcs --query 'Vpcs[0].VpcId' --output text
aws ec2 describe-subnets --query 'Subnets[?MapPublicIpOnLaunch==`true`].[SubnetId]' --output text

# スタック作成
aws cloudformation create-stack \
  --stack-name waf-test-alb \
  --template-body file://test-alb.yaml \
  --parameters \
    ParameterKey=VpcId,ParameterValue=vpc-xxxxx \
    ParameterKey=SubnetIds,ParameterValue=\"subnet-xxxxx,subnet-yyyyy\"

# 作成完了を待機
aws cloudformation wait stack-create-complete \
  --stack-name waf-test-alb

# ALB DNS名を取得
ALB_DNS=$(aws cloudformation describe-stacks \
  --stack-name waf-test-alb \
  --query 'Stacks[0].Outputs[?OutputKey==`ALBDNS`].OutputValue' \
  --output text)

echo "ALB DNS: $ALB_DNS"

# 動作確認
curl http://$ALB_DNS
# 出力: Hello from WAF Test ALB!
```

---

## ステップ2: 最初のWeb ACLを作成

### 2.1 ルール定義ファイルの作成

`web-acl-rules.json` として保存:

```json
{
  "Name": "MyFirstWebACL",
  "Scope": "REGIONAL",
  "DefaultAction": {
    "Allow": {}
  },
  "Description": "My first Web ACL for learning",
  "Rules": [
    {
      "Name": "BlockBadIPs",
      "Priority": 0,
      "Statement": {
        "IPSetReferenceStatement": {
          "Arn": "IP_SET_ARN_PLACEHOLDER"
        }
      },
      "Action": {
        "Block": {}
      },
      "VisibilityConfig": {
        "SampledRequestsEnabled": true,
        "CloudWatchMetricsEnabled": true,
        "MetricName": "BlockBadIPs"
      }
    },
    {
      "Name": "RateLimitAPI",
      "Priority": 1,
      "Statement": {
        "RateBasedStatement": {
          "Limit": 2000,
          "AggregateKeyType": "IP"
        }
      },
      "Action": {
        "Block": {}
      },
      "VisibilityConfig": {
        "SampledRequestsEnabled": true,
        "CloudWatchMetricsEnabled": true,
        "MetricName": "RateLimitAPI"
      }
    },
    {
      "Name": "AWSManagedRulesCommon",
      "Priority": 2,
      "Statement": {
        "ManagedRuleGroupStatement": {
          "VendorName": "AWS",
          "Name": "AWSManagedRulesCommonRuleSet"
        }
      },
      "OverrideAction": {
        "None": {}
      },
      "VisibilityConfig": {
        "SampledRequestsEnabled": true,
        "CloudWatchMetricsEnabled": true,
        "MetricName": "AWSManagedRulesCommon"
      }
    }
  ],
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "MyFirstWebACL"
  }
}
```

### 2.2 IPセットの作成

```bash
# 悪意のあるIPのセットを作成 (テスト用に自分のIPを含める)
MY_IP=$(curl -s ifconfig.me)

cat > ip-set.json << EOF
{
  "Name": "BadIPSet",
  "Scope": "REGIONAL",
  "Description": "Test IP set for blocking",
  "IPAddressVersion": "IPV4",
  "Addresses": [
    "192.0.2.0/24",
    "198.51.100.0/24"
  ]
}
EOF

# IPセット作成
aws wafv2 create-ip-set \
  --name BadIPSet \
  --scope REGIONAL \
  --ip-address-version IPV4 \
  --addresses 192.0.2.0/24 198.51.100.0/24 \
  --region ap-northeast-1

# IPセットARNを取得
IP_SET_ARN=$(aws wafv2 list-ip-sets \
  --scope REGIONAL \
  --region ap-northeast-1 \
  --query "IPSets[?Name=='BadIPSet'].ARN" \
  --output text)

echo "IP Set ARN: $IP_SET_ARN"
```

### 2.3 Web ACLの作成

```bash
# ルールファイルのプレースホルダーを置換
sed "s|IP_SET_ARN_PLACEHOLDER|$IP_SET_ARN|g" web-acl-rules.json > web-acl-final.json

# Web ACL作成
aws wafv2 create-web-acl \
  --name MyFirstWebACL \
  --scope REGIONAL \
  --default-action Allow={} \
  --rules file://web-acl-final.json \
  --visibility-config \
    SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=MyFirstWebACL \
  --region ap-northeast-1

# Web ACL ARNを取得
WEB_ACL_ARN=$(aws wafv2 list-web-acls \
  --scope REGIONAL \
  --region ap-northeast-1 \
  --query "WebACLs[?Name=='MyFirstWebACL'].ARN" \
  --output text)

echo "Web ACL ARN: $WEB_ACL_ARN"
```

---

## ステップ3: ALBにWeb ACLを関連付け

```bash
# ALB ARNを取得
ALB_ARN=$(aws cloudformation describe-stacks \
  --stack-name waf-test-alb \
  --query 'Stacks[0].Outputs[?OutputKey==`ALBArn`].OutputValue' \
  --output text)

# Web ACLをALBに関連付け
aws wafv2 associate-web-acl \
  --web-acl-arn $WEB_ACL_ARN \
  --resource-arn $ALB_ARN \
  --region ap-northeast-1

# 関連付けの確認
aws wafv2 get-web-acl-for-resource \
  --resource-arn $ALB_ARN \
  --region ap-northeast-1
```

---

## ステップ4: テストとログ確認

### 4.1 正常なリクエストのテスト

```bash
# 正常なリクエスト (許可されるべき)
curl -i http://$ALB_DNS

# レスポンス確認
# HTTP/1.1 200 OK
# Hello from WAF Test ALB!
```

### 4.2 レート制限のテスト

```bash
# レート制限テスト用スクリプト
cat > rate-test.sh << 'EOF'
#!/bin/bash
ALB_DNS=$1
for i in {1..100}; do
  curl -s -o /dev/null -w "%{http_code}\n" http://$ALB_DNS &
done
wait
EOF

chmod +x rate-test.sh

# 100リクエストを並列実行
./rate-test.sh $ALB_DNS | sort | uniq -c

# 期待される結果:
# 一部が 200 (許可)
# 一部が 403 (ブロック - レート制限に引っかかった場合)
```

### 4.3 CloudWatchメトリクスの確認

```bash
# 過去1時間のAllowedRequestsメトリクスを取得
aws cloudwatch get-metric-statistics \
  --namespace AWS/WAFV2 \
  --metric-name AllowedRequests \
  --dimensions Name=Rule,Value=ALL Name=WebACL,Value=MyFirstWebACL Name=Region,Value=ap-northeast-1 \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Sum \
  --region ap-northeast-1

# BlockedRequestsメトリクスを取得
aws cloudwatch get-metric-statistics \
  --namespace AWS/WAFV2 \
  --metric-name BlockedRequests \
  --dimensions Name=Rule,Value=ALL Name=WebACL,Value=MyFirstWebACL Name=Region,Value=ap-northeast-1 \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Sum \
  --region ap-northeast-1
```

### 4.4 サンプリングされたリクエストの確認

```bash
# Web ACL IDを取得
WEB_ACL_ID=$(echo $WEB_ACL_ARN | cut -d'/' -f3)

# サンプリングされたリクエストを取得
aws wafv2 get-sampled-requests \
  --web-acl-arn $WEB_ACL_ARN \
  --rule-metric-name MyFirstWebACL \
  --scope REGIONAL \
  --time-window \
    StartTime=$(date -u -d '1 hour ago' +%s),EndTime=$(date -u +%s) \
  --max-items 10 \
  --region ap-northeast-1
```

---

## ステップ5: ログ記録の設定

### 5.1 S3バケットの作成

```bash
# ログ保存用S3バケット作成
BUCKET_NAME="aws-waf-logs-$(aws sts get-caller-identity --query Account --output text)-$(date +%s)"

aws s3 mb s3://$BUCKET_NAME --region ap-northeast-1

# バケットポリシー設定
cat > bucket-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AWSLogDeliveryWrite",
      "Effect": "Allow",
      "Principal": {
        "Service": "delivery.logs.amazonaws.com"
      },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::$BUCKET_NAME/*",
      "Condition": {
        "StringEquals": {
          "s3:x-amz-acl": "bucket-owner-full-control"
        }
      }
    },
    {
      "Sid": "AWSLogDeliveryAclCheck",
      "Effect": "Allow",
      "Principal": {
        "Service": "delivery.logs.amazonaws.com"
      },
      "Action": "s3:GetBucketAcl",
      "Resource": "arn:aws:s3:::$BUCKET_NAME"
    }
  ]
}
EOF

aws s3api put-bucket-policy \
  --bucket $BUCKET_NAME \
  --policy file://bucket-policy.json
```

### 5.2 ログ記録の有効化

```bash
# Kinesis Firehoseの代わりにS3への直接ログ記録
aws wafv2 put-logging-configuration \
  --logging-configuration \
    ResourceArn=$WEB_ACL_ARN,LogDestinationConfigs=arn:aws:s3:::$BUCKET_NAME \
  --region ap-northeast-1

echo "Logging enabled to bucket: $BUCKET_NAME"
```

### 5.3 ログの確認

```bash
# いくつかリクエストを送信
for i in {1..10}; do
  curl -s http://$ALB_DNS > /dev/null
done

# 数分待ってからログを確認
sleep 300

# ログファイル一覧
aws s3 ls s3://$BUCKET_NAME/ --recursive

# 最新のログファイルをダウンロードして確認
LATEST_LOG=$(aws s3 ls s3://$BUCKET_NAME/ --recursive | sort | tail -n 1 | awk '{print $4}')
aws s3 cp s3://$BUCKET_NAME/$LATEST_LOG - | gunzip | jq '.'
```

---

## ステップ6: ルールのテストと調整

### 6.1 Countモードでのテスト

実際にブロックする前に、Countモードでルールの影響を確認:

```bash
# Web ACLを更新してルールをCountモードに変更
cat > update-rules.json << EOF
{
  "Name": "MyFirstWebACL",
  "Scope": "REGIONAL",
  "Id": "$(echo $WEB_ACL_ARN | cut -d'/' -f3)",
  "DefaultAction": {
    "Allow": {}
  },
  "Rules": [
    {
      "Name": "RateLimitAPI",
      "Priority": 0,
      "Statement": {
        "RateBasedStatement": {
          "Limit": 100,
          "AggregateKeyType": "IP"
        }
      },
      "Action": {
        "Count": {}
      },
      "VisibilityConfig": {
        "SampledRequestsEnabled": true,
        "CloudWatchMetricsEnabled": true,
        "MetricName": "RateLimitAPITest"
      }
    }
  ],
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "MyFirstWebACL"
  }
}
EOF

# ロックトークンを取得
LOCK_TOKEN=$(aws wafv2 get-web-acl \
  --name MyFirstWebACL \
  --scope REGIONAL \
  --id $(echo $WEB_ACL_ARN | cut -d'/' -f3) \
  --region ap-northeast-1 \
  --query 'LockToken' \
  --output text)

# Web ACL更新
aws wafv2 update-web-acl \
  --name MyFirstWebACL \
  --scope REGIONAL \
  --id $(echo $WEB_ACL_ARN | cut -d'/' -f3) \
  --default-action Allow={} \
  --rules file://update-rules.json \
  --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=MyFirstWebACL \
  --lock-token $LOCK_TOKEN \
  --region ap-northeast-1
```

---

## ステップ7: クリーンアップ

**重要**: 課金を避けるため、不要なリソースは削除してください。

```bash
# Web ACLの関連付け解除
aws wafv2 disassociate-web-acl \
  --resource-arn $ALB_ARN \
  --region ap-northeast-1

# Web ACL削除
LOCK_TOKEN=$(aws wafv2 get-web-acl \
  --name MyFirstWebACL \
  --scope REGIONAL \
  --id $(echo $WEB_ACL_ARN | cut -d'/' -f3) \
  --region ap-northeast-1 \
  --query 'LockToken' \
  --output text)

aws wafv2 delete-web-acl \
  --name MyFirstWebACL \
  --scope REGIONAL \
  --id $(echo $WEB_ACL_ARN | cut -d'/' -f3) \
  --lock-token $LOCK_TOKEN \
  --region ap-northeast-1

# IPセット削除
IP_SET_ID=$(echo $IP_SET_ARN | cut -d'/' -f3)
IP_SET_LOCK_TOKEN=$(aws wafv2 get-ip-set \
  --name BadIPSet \
  --scope REGIONAL \
  --id $IP_SET_ID \
  --region ap-northeast-1 \
  --query 'LockToken' \
  --output text)

aws wafv2 delete-ip-set \
  --name BadIPSet \
  --scope REGIONAL \
  --id $IP_SET_ID \
  --lock-token $IP_SET_LOCK_TOKEN \
  --region ap-northeast-1

# CloudFormationスタック削除
aws cloudformation delete-stack \
  --stack-name waf-test-alb

# S3バケットの中身を削除してからバケットを削除
aws s3 rm s3://$BUCKET_NAME --recursive
aws s3 rb s3://$BUCKET_NAME
```

---

## 学んだこと

✅ Web ACLの基本構造
✅ ルールの作成と優先順位
✅ IPセットの使用方法
✅ レートベースルールの実装
✅ AWS Managed Rulesの利用
✅ リソースへの関連付け
✅ メトリクスとログの確認
✅ テストとデバッグの方法

## 次のステップ

[ハンズオン2: SQLインジェクション対策](../02-sql-injection-protection/README.md)に進んで、より高度なセキュリティ対策を学びましょう。

## トラブルシューティング

### Web ACL作成エラー

**エラー**: `InvalidParameterException`

**原因**: ルールのJSON構文エラー

**解決**: JSONファイルをjqで検証
```bash
jq . web-acl-rules.json
```

### 関連付けエラー

**エラー**: `WAFUnavailableEntityException`

**原因**: Web ACLがまだ作成中

**解決**: 数秒待ってから再試行

### ログが表示されない

**原因**: ログ配信には5〜10分かかる

**解決**: 十分な時間を待つ

## 参考資料

- [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/)
- [AWS WAF API Reference](https://docs.aws.amazon.com/waf/latest/APIReference/)
