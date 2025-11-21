# ハンズオン3: レート制限の実装

## 目標
AWS WAFのレートベースルールを使用して、DDoS攻撃、ブルートフォース攻撃、APIの過剰使用から保護する方法を学びます。

## 所要時間
約60分

## 前提条件
- [ハンズオン1](../01-basic-web-acl/)と[ハンズオン2](../02-sql-injection-protection/)を完了していること
- レート制限の概念理解

## 概算コスト
- 追加コスト: $1〜2/月

## 学習内容
1. レートベースルールの設計
2. 異なる集約キーの使用
3. API保護のベストプラクティス
4. 負荷テストとチューニング
5. 段階的なレート制限

---

## ステップ1: レート制限の基礎

### 1.1 レートベースルールの仕組み

```
時間ウィンドウ: 5分間
集約キー: IPアドレス
しきい値: 2,000リクエスト

動作:
┌─────────────────────────────────────┐
│  IP: 1.2.3.4                        │
│  ┌─────────────────────────────┐   │
│  │  0分 → 1,000 req (許可)      │   │
│  │  2分 → 1,500 req (許可)      │   │
│  │  4分 → 2,100 req (ブロック!) │   │
│  └─────────────────────────────┘   │
└─────────────────────────────────────┘

ブロック後:
- 5分間ブロック継続
- 5分経過後、カウンターリセット
- 新たに計測開始
```

### 1.2 集約キーの種類

| 集約キー | 説明 | ユースケース |
|---------|------|-------------|
| IP | ソースIPアドレス | 一般的なレート制限 |
| FORWARDED_IP | X-Forwarded-Forヘッダー | プロキシ・ロードバランサー経由 |
| CONSTANT | すべてのリクエスト | APIグローバルレート制限 |
| CUSTOM_KEYS | カスタム | ユーザーID、APIキー等 |

---

## ステップ2: 基本的なレート制限の実装

### 2.1 シンプルなIPベースレート制限

```bash
cat > rate-limit-basic.json << 'EOF'
{
  "Name": "RateLimit-Basic-IP",
  "Priority": 0,
  "Statement": {
    "RateBasedStatement": {
      "Limit": 2000,
      "AggregateKeyType": "IP"
    }
  },
  "Action": {
    "Block": {
      "CustomResponse": {
        "ResponseCode": 429,
        "CustomResponseBodyKey": "rate-limit-exceeded"
      }
    }
  },
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "RateLimit-Basic-IP"
  }
}
EOF

# カスタムレスポンス
cat > custom-responses.json << 'EOF'
{
  "rate-limit-exceeded": {
    "ContentType": "APPLICATION_JSON",
    "Content": "{\"error\":\"Rate limit exceeded\",\"message\":\"Too many requests. Please try again later.\",\"retry_after\":300}"
  }
}
EOF

# Web ACL作成
aws wafv2 create-web-acl \
  --name RateLimitWebACL \
  --scope REGIONAL \
  --default-action Allow={} \
  --rules file://rate-limit-basic.json \
  --custom-response-bodies file://custom-responses.json \
  --visibility-config \
    SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=RateLimitWebACL \
  --region ap-northeast-1
```

### 2.2 テスト

```bash
# 負荷テストツール (Apache Bench)
ALB_DNS="your-alb-dns"

# 短時間に多数のリクエストを送信
ab -n 3000 -c 100 http://$ALB_DNS/

# 結果確認
# 正常: 200 OK (〜2000リクエスト)
# ブロック: 429 Too Many Requests (2000超過分)
```

---

## ステップ3: API保護用の高度なレート制限

### 3.1 エンドポイント別レート制限

```json
{
  "Name": "RateLimit-API-Login",
  "Priority": 0,
  "Statement": {
    "RateBasedStatement": {
      "Limit": 100,
      "AggregateKeyType": "IP",
      "ScopeDownStatement": {
        "ByteMatchStatement": {
          "SearchString": "/api/login",
          "FieldToMatch": {
            "UriPath": {}
          },
          "TextTransformations": [
            {"Priority": 0, "Type": "LOWERCASE"}
          ],
          "PositionalConstraint": "EXACTLY"
        }
      }
    }
  },
  "Action": {
    "Block": {}
  },
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "RateLimit-API-Login"
  }
}
```

### 3.2 複数エンドポイントの設定例

```json
[
  {
    "Name": "RateLimit-API-Login",
    "Priority": 0,
    "Statement": {
      "RateBasedStatement": {
        "Limit": 100,
        "AggregateKeyType": "IP",
        "ScopeDownStatement": {
          "ByteMatchStatement": {
            "SearchString": "/api/login",
            "FieldToMatch": {"UriPath": {}},
            "TextTransformations": [{"Priority": 0, "Type": "NONE"}],
            "PositionalConstraint": "CONTAINS"
          }
        }
      }
    },
    "Action": {"Block": {}},
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "RateLimit-Login"
    }
  },
  {
    "Name": "RateLimit-API-General",
    "Priority": 1,
    "Statement": {
      "RateBasedStatement": {
        "Limit": 2000,
        "AggregateKeyType": "IP",
        "ScopeDownStatement": {
          "ByteMatchStatement": {
            "SearchString": "/api/",
            "FieldToMatch": {"UriPath": {}},
            "TextTransformations": [{"Priority": 0, "Type": "NONE"}],
            "PositionalConstraint": "STARTS_WITH"
          }
        }
      }
    },
    "Action": {"Block": {}},
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "RateLimit-API"
    }
  },
  {
    "Name": "RateLimit-Static-Assets",
    "Priority": 2,
    "Statement": {
      "RateBasedStatement": {
        "Limit": 10000,
        "AggregateKeyType": "IP",
        "ScopeDownStatement": {
          "OrStatement": {
            "Statements": [
              {
                "ByteMatchStatement": {
                  "SearchString": ".css",
                  "FieldToMatch": {"UriPath": {}},
                  "TextTransformations": [{"Priority": 0, "Type": "LOWERCASE"}],
                  "PositionalConstraint": "ENDS_WITH"
                }
              },
              {
                "ByteMatchStatement": {
                  "SearchString": ".js",
                  "FieldToMatch": {"UriPath": {}},
                  "TextTransformations": [{"Priority": 0, "Type": "LOWERCASE"}],
                  "PositionalConstraint": "ENDS_WITH"
                }
              },
              {
                "ByteMatchStatement": {
                  "SearchString": ".png",
                  "FieldToMatch": {"UriPath": {}},
                  "TextTransformations": [{"Priority": 0, "Type": "LOWERCASE"}],
                  "PositionalConstraint": "ENDS_WITH"
                }
              }
            ]
          }
        }
      }
    },
    "Action": {"Block": {}},
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "RateLimit-Static"
    }
  }
]
```

---

## ステップ4: カスタムキーによるレート制限

### 4.1 APIキーベースのレート制限

```json
{
  "Name": "RateLimit-By-APIKey",
  "Priority": 0,
  "Statement": {
    "RateBasedStatement": {
      "Limit": 1000,
      "AggregateKeyType": "CUSTOM_KEYS",
      "CustomKeys": [
        {
          "Header": {
            "Name": "X-API-Key"
          }
        }
      ]
    }
  },
  "Action": {
    "Block": {}
  },
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "RateLimit-APIKey"
  }
}
```

### 4.2 複数キーの組み合わせ

```json
{
  "Name": "RateLimit-IP-And-UserAgent",
  "Priority": 0,
  "Statement": {
    "RateBasedStatement": {
      "Limit": 500,
      "AggregateKeyType": "CUSTOM_KEYS",
      "CustomKeys": [
        {
          "IP": {}
        },
        {
          "Header": {
            "Name": "User-Agent"
          }
        }
      ]
    }
  },
  "Action": {
    "Block": {}
  },
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "RateLimit-IP-UA"
  }
}
```

---

## ステップ5: X-Forwarded-Forの処理

### 5.1 プロキシ経由の正しい設定

```json
{
  "Name": "RateLimit-With-XFF",
  "Priority": 0,
  "Statement": {
    "RateBasedStatement": {
      "Limit": 2000,
      "AggregateKeyType": "FORWARDED_IP",
      "ForwardedIPConfig": {
        "HeaderName": "X-Forwarded-For",
        "FallbackBehavior": "MATCH"
      }
    }
  },
  "Action": {
    "Block": {}
  },
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "RateLimit-XFF"
  }
}
```

**FallbackBehavior:**
- `MATCH`: ヘッダーがない場合もマッチさせる
- `NO_MATCH`: ヘッダーがない場合はマッチさせない

---

## ステップ6: 段階的レート制限 (Tiered Rate Limiting)

### 6.1 複数しきい値の実装

```json
[
  {
    "Name": "RateLimit-Tier1-Warning",
    "Priority": 0,
    "Statement": {
      "RateBasedStatement": {
        "Limit": 1500,
        "AggregateKeyType": "IP"
      }
    },
    "Action": {
      "Count": {}
    },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "RateLimit-Tier1"
    }
  },
  {
    "Name": "RateLimit-Tier2-Captcha",
    "Priority": 1,
    "Statement": {
      "RateBasedStatement": {
        "Limit": 2000,
        "AggregateKeyType": "IP"
      }
    },
    "Action": {
      "Captcha": {}
    },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "RateLimit-Tier2"
    }
  },
  {
    "Name": "RateLimit-Tier3-Block",
    "Priority": 2,
    "Statement": {
      "RateBasedStatement": {
        "Limit": 3000,
        "AggregateKeyType": "IP"
      }
    },
    "Action": {
      "Block": {}
    },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "RateLimit-Tier3"
    }
  }
]
```

**動作:**
```
0-1,500 req/5min     → 許可
1,501-2,000 req/5min → カウント (警告)
2,001-3,000 req/5min → Captcha (確認)
3,001+ req/5min      → ブロック
```

---

## ステップ7: 負荷テストとチューニング

### 7.1 負荷テストツールのセットアップ

**Locustによる負荷テスト:**

`locustfile.py`:

```python
from locust import HttpUser, task, between
import random

class WebsiteUser(HttpUser):
    wait_time = between(0.1, 0.5)

    @task(10)
    def view_homepage(self):
        self.client.get("/")

    @task(5)
    def view_api(self):
        self.client.get("/api/data")

    @task(2)
    def login_attempt(self):
        self.client.post("/api/login", json={
            "username": f"user{random.randint(1, 100)}",
            "password": "test123"
        })

    @task(1)
    def static_assets(self):
        assets = ["/style.css", "/script.js", "/logo.png"]
        self.client.get(random.choice(assets))
```

**実行:**

```bash
# Locustインストール
pip install locust

# 負荷テスト実行
locust -f locustfile.py --host=http://$ALB_DNS \
  --users 100 --spawn-rate 10 --run-time 5m --headless

# 結果確認
# - リクエスト成功率
# - レスポンスタイム
# - エラー率
```

### 7.2 メトリクス分析

```bash
# CloudWatchメトリクスから分析
aws cloudwatch get-metric-statistics \
  --namespace AWS/WAFV2 \
  --metric-name BlockedRequests \
  --dimensions \
    Name=Rule,Value=RateLimit-Basic-IP \
    Name=WebACL,Value=RateLimitWebACL \
    Name=Region,Value=ap-northeast-1 \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 60 \
  --statistics Sum Average Maximum \
  --region ap-northeast-1
```

### 7.3 しきい値のチューニング

```bash
# 分析スクリプト
cat > analyze-rate-limit.sh << 'EOF'
#!/bin/bash

# 過去24時間のデータ取得
aws cloudwatch get-metric-statistics \
  --namespace AWS/WAFV2 \
  --metric-name AllowedRequests \
  --dimensions Name=WebACL,Value=RateLimitWebACL Name=Region,Value=ap-northeast-1 \
  --start-time $(date -u -d '24 hours ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Sum Maximum Average \
  --region ap-northeast-1 \
  --output json > allowed.json

aws cloudwatch get-metric-statistics \
  --namespace AWS/WAFV2 \
  --metric-name BlockedRequests \
  --dimensions Name=WebACL,Value=RateLimitWebACL Name=Region,Value=ap-northeast-1 \
  --start-time $(date -u -d '24 hours ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Sum Maximum Average \
  --region ap-northeast-1 \
  --output json > blocked.json

# 分析
echo "=== Rate Limit Analysis ==="
echo "Allowed Requests:"
jq '.Datapoints | map(.Sum) | add' allowed.json
echo "Blocked Requests:"
jq '.Datapoints | map(.Sum) | add' blocked.json
echo "Block Rate:"
jq -s '.[1].Datapoints | map(.Sum) | add / (.[0].Datapoints | map(.Sum) | add) * 100' allowed.json blocked.json

# 推奨しきい値計算
echo "Recommended Limit (95th percentile):"
jq '.Datapoints | map(.Sum) | sort | .[(.| length * 0.95 | floor)]' allowed.json
EOF

chmod +x analyze-rate-limit.sh
./analyze-rate-limit.sh
```

---

## ステップ8: ホワイトリストとの組み合わせ

### 8.1 信頼できるIPの除外

```json
{
  "Name": "Whitelist-Trusted-IPs",
  "Priority": 0,
  "Statement": {
    "IPSetReferenceStatement": {
      "Arn": "arn:aws:wafv2:region:account:regional/ipset/TrustedIPs/id"
    }
  },
  "Action": {
    "Allow": {}
  },
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "Whitelist-Trusted"
  }
}
```

### 8.2 レート制限からの除外

```json
{
  "Name": "RateLimit-Exclude-Trusted",
  "Priority": 1,
  "Statement": {
    "RateBasedStatement": {
      "Limit": 2000,
      "AggregateKeyType": "IP",
      "ScopeDownStatement": {
        "NotStatement": {
          "Statement": {
            "IPSetReferenceStatement": {
              "Arn": "arn:aws:wafv2:region:account:regional/ipset/TrustedIPs/id"
            }
          }
        }
      }
    }
  },
  "Action": {
    "Block": {}
  },
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "RateLimit-Exclude-Trusted"
  }
}
```

---

## ステップ9: 実環境デプロイのベストプラクティス

### 9.1 段階的ロールアウト

```
フェーズ1: Countモードで監視 (1週間)
    ↓
フェーズ2: しきい値を高めに設定 (1週間)
    ↓
フェーズ3: 適切なしきい値に調整
    ↓
フェーズ4: 継続的な監視と調整
```

### 9.2 アラート設定

```bash
# レート制限ブロック数のアラーム
aws cloudwatch put-metric-alarm \
  --alarm-name "WAF-RateLimit-High-Block-Rate" \
  --alarm-description "Alert when rate limit blocks exceed threshold" \
  --metric-name BlockedRequests \
  --namespace AWS/WAFV2 \
  --statistic Sum \
  --period 300 \
  --threshold 1000 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 2 \
  --dimensions \
    Name=Rule,Value=RateLimit-Basic-IP \
    Name=WebACL,Value=RateLimitWebACL \
    Name=Region,Value=ap-northeast-1 \
  --region ap-northeast-1

# False Positive検出用
aws cloudwatch put-metric-alarm \
  --alarm-name "WAF-RateLimit-Potential-False-Positive" \
  --alarm-description "Alert when block rate is unusually high" \
  --metric-name BlockedRequests \
  --namespace AWS/WAFV2 \
  --statistic Sum \
  --period 300 \
  --threshold 5000 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1 \
  --treat-missing-data notBreaching \
  --dimensions \
    Name=WebACL,Value=RateLimitWebACL \
    Name=Region,Value=ap-northeast-1 \
  --region ap-northeast-1
```

---

## ステップ10: クリーンアップ

```bash
# Web ACL削除
WEB_ACL_ARN=$(aws wafv2 list-web-acls \
  --scope REGIONAL \
  --region ap-northeast-1 \
  --query "WebACLs[?Name=='RateLimitWebACL'].ARN" \
  --output text)

WEB_ACL_ID=$(echo $WEB_ACL_ARN | cut -d'/' -f3)
LOCK_TOKEN=$(aws wafv2 get-web-acl \
  --name RateLimitWebACL \
  --scope REGIONAL \
  --id $WEB_ACL_ID \
  --region ap-northeast-1 \
  --query 'LockToken' \
  --output text)

aws wafv2 delete-web-acl \
  --name RateLimitWebACL \
  --scope REGIONAL \
  --id $WEB_ACL_ID \
  --lock-token $LOCK_TOKEN \
  --region ap-northeast-1

# CloudWatchアラーム削除
aws cloudwatch delete-alarms \
  --alarm-names \
    WAF-RateLimit-High-Block-Rate \
    WAF-RateLimit-Potential-False-Positive \
  --region ap-northeast-1
```

---

## 学んだこと

✅ レートベースルールの設計と実装
✅ 様々な集約キーの使用方法
✅ エンドポイント別のレート制限
✅ カスタムキーによる柔軟な制御
✅ 段階的レート制限の実装
✅ 負荷テストとチューニング
✅ 実環境デプロイのベストプラクティス

## 次のステップ

[ハンズオン4: Bot Control導入](../04-bot-control/README.md)に進んで、Bot対策を学びましょう。

## 参考資料

- [Rate-based rule statement](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html)
- [DDoS Best Practices](https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/)
