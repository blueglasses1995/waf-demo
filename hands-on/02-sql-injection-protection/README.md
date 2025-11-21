# ハンズオン2: SQLインジェクション対策

## 目標
AWS WAFを使用してSQLインジェクション攻撃から Webアプリケーションを保護する方法を学びます。

## 所要時間
約45分

## 前提条件
- [ハンズオン1](../01-basic-web-acl/)を完了していること
- SQLインジェクションの基本的な理解

## 概算コスト
- 追加コスト: $1〜2/月

## 学習内容
1. SQLインジェクション攻撃の理解
2. AWS Managed RulesによるSQLi対策
3. カスタムルールの作成
4. 実際の攻撃シミュレーション
5. False Positiveの対処

---

## ステップ1: SQLインジェクションとは

### 1.1 攻撃の仕組み

**脆弱なコード例:**
```python
# 危険なコード
username = request.GET['username']
password = request.GET['password']
query = f"SELECT * FROM users WHERE username='{username}' AND password='{password}'"
```

**攻撃例:**
```
正常: username=john&password=secret123
      SQL: SELECT * FROM users WHERE username='john' AND password='secret123'

攻撃: username=admin'--&password=anything
      SQL: SELECT * FROM users WHERE username='admin'--' AND password='anything'
      結果: パスワードチェックがバイパスされる
```

### 1.2 一般的なSQLインジェクションパターン

```sql
-- コメントアウト
admin'--
admin'#
admin'/*

-- OR条件
' OR '1'='1
' OR 1=1--

-- UNION攻撃
' UNION SELECT NULL,NULL,NULL--
' UNION SELECT username,password FROM users--

-- 時間ベース
'; WAITFOR DELAY '00:00:05'--
' AND SLEEP(5)--

-- エラーベース
' AND 1=CONVERT(int,(SELECT @@version))--
```

---

## ステップ2: テスト環境の構築

### 2.1 脆弱なWebアプリケーションのデプロイ

`vulnerable-app.py` (Flask アプリケーション):

```python
from flask import Flask, request, jsonify
import sqlite3

app = Flask(__name__)

# データベース初期化
def init_db():
    conn = sqlite3.connect(':memory:', check_same_thread=False)
    c = conn.cursor()
    c.execute('''CREATE TABLE users
                 (id INTEGER PRIMARY KEY, username TEXT, password TEXT, email TEXT)''')
    c.execute("INSERT INTO users VALUES (1, 'admin', 'admin123', 'admin@example.com')")
    c.execute("INSERT INTO users VALUES (2, 'user1', 'pass123', 'user1@example.com')")
    conn.commit()
    return conn

db = init_db()

@app.route('/')
def index():
    return '''
    <h1>脆弱なログインページ (テスト用)</h1>
    <form action="/login" method="get">
        Username: <input type="text" name="username"><br>
        Password: <input type="password" name="password"><br>
        <input type="submit" value="Login">
    </form>
    '''

@app.route('/login')
def login():
    username = request.args.get('username', '')
    password = request.args.get('password', '')

    # 危険: SQLインジェクション脆弱性
    query = f"SELECT * FROM users WHERE username='{username}' AND password='{password}'"

    try:
        c = db.cursor()
        c.execute(query)
        result = c.fetchone()

        if result:
            return jsonify({
                'status': 'success',
                'message': f'Welcome {result[1]}!',
                'email': result[3],
                'query': query  # デバッグ用 (本番では絶対にしないこと!)
            })
        else:
            return jsonify({
                'status': 'failed',
                'message': 'Invalid credentials',
                'query': query
            }), 401
    except Exception as e:
        return jsonify({
            'status': 'error',
            'message': str(e),
            'query': query
        }), 500

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

### 2.2 Dockerコンテナでのデプロイ

`Dockerfile`:

```dockerfile
FROM python:3.9-slim
WORKDIR /app
RUN pip install flask
COPY vulnerable-app.py .
EXPOSE 8080
CMD ["python", "vulnerable-app.py"]
```

`docker-compose.yml`:

```yaml
version: '3.8'
services:
  web:
    build: .
    ports:
      - "8080:8080"
    environment:
      - FLASK_ENV=development
```

**デプロイ:**

```bash
# ディレクトリ作成
mkdir sqli-test-app
cd sqli-test-app

# ファイル作成 (上記の内容をコピー)
# vulnerable-app.py, Dockerfile, docker-compose.yml

# コンテナ起動
docker-compose up -d

# 動作確認
curl "http://localhost:8080/login?username=admin&password=admin123"
```

---

## ステップ3: 攻撃のシミュレーション (WAF無し)

### 3.1 正常なログイン

```bash
# 正常なリクエスト
curl "http://localhost:8080/login?username=admin&password=admin123"

# レスポンス:
# {
#   "status": "success",
#   "message": "Welcome admin!",
#   "email": "admin@example.com"
# }
```

### 3.2 SQLインジェクション攻撃

```bash
# 攻撃1: コメントアウトでパスワードバイパス
curl "http://localhost:8080/login?username=admin'--&password=anything"

# レスポンス: success (脆弱!)

# 攻撃2: OR '1'='1'
curl "http://localhost:8080/login?username=admin&password=' OR '1'='1"

# レスポンス: success (脆弱!)

# 攻撃3: UNION攻撃
curl "http://localhost:8080/login?username=' UNION SELECT 1,2,3,4--&password=x"

# レスポンス: エラーまたは成功 (情報漏洩の可能性)
```

### 3.3 攻撃ログの記録

```bash
# 攻撃パターンをファイルに保存
cat > sqli-attacks.txt << 'EOF'
admin'--
admin' OR '1'='1'--
admin' UNION SELECT NULL--
' OR 1=1--
'; DROP TABLE users--
admin' AND 1=2 UNION SELECT NULL, username, password, email FROM users--
EOF

# 各攻撃を実行
while IFS= read -r payload; do
  echo "Testing: $payload"
  curl -G --data-urlencode "username=$payload" --data-urlencode "password=test" \
    "http://localhost:8080/login" | jq '.'
  echo "---"
done < sqli-attacks.txt
```

---

## ステップ4: WAFによるSQLインジェクション対策

### 4.1 Web ACLの作成

```bash
# SQLインジェクション対策用Web ACL
cat > sqli-protection-rules.json << 'EOF'
[
  {
    "Name": "AWS-AWSManagedRulesSQLiRuleSet",
    "Priority": 0,
    "Statement": {
      "ManagedRuleGroupStatement": {
        "VendorName": "AWS",
        "Name": "AWSManagedRulesSQLiRuleSet"
      }
    },
    "OverrideAction": {
      "None": {}
    },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "AWS-SQLi-RuleSet"
    }
  },
  {
    "Name": "Custom-SQLi-QueryString",
    "Priority": 1,
    "Statement": {
      "SqliMatchStatement": {
        "FieldToMatch": {
          "QueryString": {}
        },
        "TextTransformations": [
          {
            "Priority": 0,
            "Type": "URL_DECODE"
          },
          {
            "Priority": 1,
            "Type": "HTML_ENTITY_DECODE"
          }
        ]
      }
    },
    "Action": {
      "Block": {
        "CustomResponse": {
          "ResponseCode": 403,
          "CustomResponseBodyKey": "sqli-blocked"
        }
      }
    },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "Custom-SQLi-QueryString"
    }
  },
  {
    "Name": "Custom-SQLi-Body",
    "Priority": 2,
    "Statement": {
      "SqliMatchStatement": {
        "FieldToMatch": {
          "Body": {
            "OversizeHandling": "CONTINUE"
          }
        },
        "TextTransformations": [
          {
            "Priority": 0,
            "Type": "URL_DECODE"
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
      "MetricName": "Custom-SQLi-Body"
    }
  }
]
EOF

# カスタムレスポンスボディ
cat > custom-response.json << 'EOF'
{
  "sqli-blocked": {
    "ContentType": "APPLICATION_JSON",
    "Content": "{\"error\":\"Potential SQL injection detected\",\"message\":\"Your request has been blocked due to security policy\"}"
  }
}
EOF

# Web ACL作成
aws wafv2 create-web-acl \
  --name SQLiProtectionWebACL \
  --scope REGIONAL \
  --default-action Allow={} \
  --rules file://sqli-protection-rules.json \
  --custom-response-bodies file://custom-response.json \
  --visibility-config \
    SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=SQLiProtectionWebACL \
  --region ap-northeast-1
```

### 4.2 ALBへの適用

```bash
# Web ACL ARN取得
WEB_ACL_ARN=$(aws wafv2 list-web-acls \
  --scope REGIONAL \
  --region ap-northeast-1 \
  --query "WebACLs[?Name=='SQLiProtectionWebACL'].ARN" \
  --output text)

# ALB ARN取得 (ハンズオン1で作成したもの)
ALB_ARN=$(aws elbv2 describe-load-balancers \
  --names waf-test-alb \
  --query 'LoadBalancers[0].LoadBalancerArn' \
  --output text)

# 関連付け
aws wafv2 associate-web-acl \
  --web-acl-arn $WEB_ACL_ARN \
  --resource-arn $ALB_ARN \
  --region ap-northeast-1
```

---

## ステップ5: WAF有効時の攻撃テスト

### 5.1 同じ攻撃を再実行

```bash
# ALB DNS取得
ALB_DNS=$(aws elbv2 describe-load-balancers \
  --names waf-test-alb \
  --query 'LoadBalancers[0].DNSName' \
  --output text)

# 正常なリクエスト (許可されるべき)
curl "http://$ALB_DNS/login?username=admin&password=admin123"
# 期待: 200 OK

# 攻撃1: コメントアウト (ブロックされるべき)
curl -i "http://$ALB_DNS/login?username=admin'--&password=anything"
# 期待: 403 Forbidden

# 攻撃2: OR '1'='1' (ブロックされるべき)
curl -i "http://$ALB_DNS/login?username=admin&password=' OR '1'='1"
# 期待: 403 Forbidden

# 攻撃3: UNION攻撃 (ブロックされるべき)
curl -i "http://$ALB_DNS/login?username=' UNION SELECT 1,2,3,4--&password=x"
# 期待: 403 Forbidden
```

### 5.2 自動テストスクリプト

```bash
cat > test-sqli-protection.sh << 'EOF'
#!/bin/bash

ALB_DNS=$1
RESULTS_FILE="sqli-test-results.txt"

echo "Testing SQL Injection Protection" > $RESULTS_FILE
echo "================================" >> $RESULTS_FILE
echo "" >> $RESULTS_FILE

# 正常なリクエスト
echo "[LEGITIMATE] Normal login" >> $RESULTS_FILE
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" \
  "http://$ALB_DNS/login?username=admin&password=admin123")
echo "Result: $HTTP_CODE (Expected: 200)" >> $RESULTS_FILE
echo "" >> $RESULTS_FILE

# 攻撃パターン
declare -a attacks=(
  "admin'--"
  "admin' OR '1'='1'--"
  "' OR 1=1--"
  "admin' UNION SELECT NULL--"
  "'; DROP TABLE users--"
  "admin' AND SLEEP(5)--"
)

for attack in "${attacks[@]}"; do
  echo "[ATTACK] Payload: $attack" >> $RESULTS_FILE
  HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" \
    -G --data-urlencode "username=$attack" --data-urlencode "password=test" \
    "http://$ALB_DNS/login")
  echo "Result: $HTTP_CODE (Expected: 403)" >> $RESULTS_FILE

  if [ "$HTTP_CODE" == "403" ]; then
    echo "✓ BLOCKED" >> $RESULTS_FILE
  else
    echo "✗ NOT BLOCKED (SECURITY ISSUE!)" >> $RESULTS_FILE
  fi
  echo "" >> $RESULTS_FILE
done

cat $RESULTS_FILE
EOF

chmod +x test-sqli-protection.sh
./test-sqli-protection.sh $ALB_DNS
```

---

## ステップ6: False Positive の対処

### 6.1 False Positive の検出

```bash
# 正当なクエリだがSQLiと誤検出される可能性のあるケース
# 例: O'Reilly という名前の検索

curl -i -G --data-urlencode "username=O'Reilly" \
  "http://$ALB_DNS/search"

# もし403が返ってきたら、False Positive
```

### 6.2 ルールの調整

**オプション1: 特定のルールを Count モードに変更**

```bash
# サンプリングリクエストで問題のルールを特定
aws wafv2 get-sampled-requests \
  --web-acl-arn $WEB_ACL_ARN \
  --rule-metric-name Custom-SQLi-QueryString \
  --scope REGIONAL \
  --time-window \
    StartTime=$(date -u -d '1 hour ago' +%s),EndTime=$(date -u +%s) \
  --max-items 100 \
  --region ap-northeast-1

# 問題のルールをCountモードに
# (update-web-aclコマンドで更新)
```

**オプション2: 例外ルールの追加**

```json
{
  "Name": "Whitelist-OReilly",
  "Priority": 0,
  "Statement": {
    "ByteMatchStatement": {
      "SearchString": "O'Reilly",
      "FieldToMatch": {
        "QueryString": {}
      },
      "TextTransformations": [
        {"Priority": 0, "Type": "NONE"}
      ],
      "PositionalConstraint": "CONTAINS"
    }
  },
  "Action": {
    "Allow": {}
  },
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "Whitelist-OReilly"
  }
}
```

**オプション3: AWS Managed Rulesのルール除外**

```json
{
  "Name": "AWS-AWSManagedRulesSQLiRuleSet",
  "Priority": 0,
  "Statement": {
    "ManagedRuleGroupStatement": {
      "VendorName": "AWS",
      "Name": "AWSManagedRulesSQLiRuleSet",
      "ExcludedRules": [
        {"Name": "SQLi_QUERYARGUMENTS"}
      ]
    }
  },
  "OverrideAction": {
    "None": {}
  },
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "AWS-SQLi-RuleSet"
  }
}
```

---

## ステップ7: モニタリングとアラート

### 7.1 CloudWatch Alarmの設定

```bash
# SQLi攻撃検出時のアラーム
aws cloudwatch put-metric-alarm \
  --alarm-name "WAF-SQLi-Attack-Detected" \
  --alarm-description "Alert when SQL injection attempts are blocked" \
  --metric-name BlockedRequests \
  --namespace AWS/WAFV2 \
  --statistic Sum \
  --period 300 \
  --threshold 10 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1 \
  --dimensions \
    Name=Rule,Value=Custom-SQLi-QueryString \
    Name=WebACL,Value=SQLiProtectionWebACL \
    Name=Region,Value=ap-northeast-1 \
  --region ap-northeast-1
```

### 7.2 ログ分析

```bash
# S3に保存されたログから SQLi攻撃を分析
aws s3 cp s3://$BUCKET_NAME/ . --recursive --exclude "*" --include "*.gz"

# ログ解析
for file in *.gz; do
  gunzip -c $file | jq 'select(.terminatingRuleId == "Custom-SQLi-QueryString") | {
    timestamp: .timestamp,
    clientIp: .httpRequest.clientIp,
    uri: .httpRequest.uri,
    action: .action
  }'
done
```

---

## ステップ8: ベストプラクティスの実装

### 8.1 多層防御

```
Layer 1: Input Validation (アプリケーション側)
    ↓
Layer 2: AWS WAF (SQLi検出とブロック)
    ↓
Layer 3: Prepared Statements (データベース側)
```

### 8.2 定期的なテスト

```bash
# 週次でセキュリティテストを実行
cat > weekly-sqli-test.sh << 'EOF'
#!/bin/bash
# Cron: 0 2 * * 1 (毎週月曜 2:00)

ALB_DNS="your-alb-dns"
REPORT_EMAIL="security@example.com"

./test-sqli-protection.sh $ALB_DNS

# 結果をメールで送信
aws ses send-email \
  --from security@example.com \
  --to security@example.com \
  --subject "Weekly WAF SQLi Protection Test Report" \
  --text file://sqli-test-results.txt
EOF
```

---

## ステップ9: クリーンアップ

```bash
# Web ACL関連付け解除
aws wafv2 disassociate-web-acl \
  --resource-arn $ALB_ARN \
  --region ap-northeast-1

# Web ACL削除
WEB_ACL_ID=$(echo $WEB_ACL_ARN | cut -d'/' -f3)
LOCK_TOKEN=$(aws wafv2 get-web-acl \
  --name SQLiProtectionWebACL \
  --scope REGIONAL \
  --id $WEB_ACL_ID \
  --region ap-northeast-1 \
  --query 'LockToken' \
  --output text)

aws wafv2 delete-web-acl \
  --name SQLiProtectionWebACL \
  --scope REGIONAL \
  --id $WEB_ACL_ID \
  --lock-token $LOCK_TOKEN \
  --region ap-northeast-1

# テストアプリケーション停止
cd sqli-test-app
docker-compose down
```

---

## 学んだこと

✅ SQLインジェクション攻撃の仕組み
✅ AWS Managed RulesによるSQLi対策
✅ カスタムSQLi検出ルールの作成
✅ False Positiveの識別と対処
✅ テキスト変換の重要性
✅ 攻撃のシミュレーションとテスト
✅ モニタリングとアラートの設定

## 次のステップ

[ハンズオン3: レート制限の実装](../03-rate-limiting/README.md)に進んで、DDoS対策を学びましょう。

## 参考資料

- [OWASP SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
- [AWS WAF SQLi Match Statement](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-sqli-match.html)
- [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html)
