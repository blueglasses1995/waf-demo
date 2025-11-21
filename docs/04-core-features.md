# AWS WAF コア機能一覧

## 目次
- [機能カテゴリー概要](#機能カテゴリー概要)
- [保護機能](#保護機能)
- [検査・フィルタリング機能](#検査フィルタリング機能)
- [管理機能](#管理機能)
- [観測機能](#観測機能)
- [統合機能](#統合機能)

## 機能カテゴリー概要

AWS WAFの機能は以下のカテゴリーに分類されます:

```
AWS WAF機能ツリー
│
├── 保護機能
│   ├── Web ACL (Access Control List)
│   ├── ルールとルールグループ
│   ├── AWS Managed Rules
│   └── アクション (Allow/Block/Count/Captcha/Challenge)
│
├── 検査・フィルタリング機能
│   ├── IPベースフィルタリング
│   ├── 地理的フィルタリング
│   ├── レートベースルール
│   ├── Bot Control
│   ├── アプリケーション層攻撃対策
│   │   ├── SQLインジェクション対策
│   │   ├── XSS対策
│   │   └── その他OWASP Top 10対策
│   ├── Fraud Control
│   │   ├── Account Takeover Prevention (ATP)
│   │   └── Account Creation Fraud Prevention (ACFP)
│   └── カスタムパターンマッチング
│
├── 管理機能
│   ├── API/CLI/SDK
│   ├── AWS Console
│   ├── CloudFormation/Terraform対応
│   ├── Firewall Manager統合
│   └── バージョン管理
│
├── 観測機能
│   ├── ログ記録
│   ├── メトリクス
│   └── サンプリングリクエスト
│
└── 統合機能
    ├── AWSサービス統合
    ├── Shield統合
    └── サードパーティ統合
```

## 保護機能

### 1. Web ACL (Access Control List)

**概要:**
Web ACLはAWS WAFの中心的なリソースで、ルールのコンテナとして機能します。

**主な特徴:**
- 最大1,500 WCU (Web ACL Capacity Units)
- 優先順位ベースのルール評価
- デフォルトアクション設定
- 複数リソースへの関連付け可能

**スコープ:**
- `REGIONAL`: ALB、API Gateway、AppSync等
- `CLOUDFRONT`: CloudFront distributions (グローバル)

**設定項目:**
```yaml
Web ACL:
  Name: string (必須)
  Scope: REGIONAL | CLOUDFRONT (必須)
  DefaultAction: Allow | Block (必須)
  Description: string (任意)
  Rules: [Rule配列] (任意)
  CustomResponseBodies: map (任意)
  TokenDomains: [string配列] (任意)
```

### 2. ルールとルールグループ

#### ルール (Rule)

**定義:**
単一の検査条件とアクションの組み合わせ。

**構成要素:**
- **Name**: ルール名
- **Priority**: 評価優先順位 (0から始まる整数)
- **Statement**: マッチ条件
- **Action**: マッチ時のアクション
- **VisibilityConfig**: ログ・メトリクス設定

**ルールタイプ:**

| タイプ | WCU | 説明 |
|-------|-----|------|
| Regular Rule | 変動 | 通常のマッチングルール |
| Rate-based Rule | 2+ | レート制限ルール |
| Group Reference Rule | 変動 | ルールグループ参照 |

#### ルールグループ (Rule Group)

**定義:**
再利用可能なルールのコレクション。

**タイプ:**
1. **カスタムルールグループ**
   - 自分で作成・管理
   - 複数のWeb ACLで共有可能
   - WCU: 最大1,500

2. **AWS Managed Rule Groups**
   - AWSが提供・管理
   - 自動更新
   - 追加料金なし (一部を除く)

3. **AWS Marketplace Managed Rule Groups**
   - サードパーティベンダー提供
   - 専門的な保護
   - 追加料金あり

**再利用の例:**
```
ルールグループ "MyCommonRules"
├── Rule 1: Block known bad IPs
├── Rule 2: Rate limit API
└── Rule 3: Geo block certain countries

↓ 参照

Web ACL A (Production)
Web ACL B (Staging)
Web ACL C (Development)
```

### 3. AWS Managed Rules

**主要なルールグループ:**

#### ベースライン保護

| ルールグループ名 | WCU | 説明 |
|----------------|-----|------|
| Core Rule Set (CRS) | 700 | OWASP Top 10対策 |
| Known Bad Inputs | 200 | 既知の悪意あるパターン |
| Admin Protection | 100 | 管理画面保護 |

#### アプリケーション特化

| ルールグループ名 | WCU | 対象 |
|----------------|-----|------|
| WordPress | 100 | WordPressサイト |
| PHP | 200 | PHPアプリケーション |
| Linux Operating System | 200 | Linuxベース |
| Windows Operating System | 200 | Windowsベース |
| Posix Operating System | 100 | POSIXシステム |

#### ユースケース特化

| ルールグループ名 | WCU | 用途 |
|----------------|-----|------|
| SQL Database | 200 | SQLi対策強化 |
| Anonymous IP List | 50 | 匿名プロキシブロック |
| IP Reputation List | 25 | 悪意あるIPブロック |

#### 高度な保護

| ルールグループ名 | 課金 | 説明 |
|----------------|------|------|
| Bot Control | 有料 | Bot検出・管理 |
| Account Takeover Prevention | 有料 | ログイン保護 |
| Account Creation Fraud Prevention | 有料 | アカウント作成保護 |

### 4. アクション

#### Allow
```
用途: 正当なトラフィックの許可
動作: リクエストを保護対象へ転送
終了: Yes
カスタマイズ: Custom headers追加可能
```

#### Block
```
用途: 悪意あるトラフィックの拒否
動作: 403 Forbiddenレスポンス
終了: Yes
カスタマイズ: カスタムレスポンスボディ設定可能
```

#### Count
```
用途: 監視・テスト
動作: カウントのみ、転送は継続
終了: No
使用例: 本番適用前のルールテスト
```

#### Captcha
```
用途: 人間検証
動作: Captchaチャレンジ提示
終了: 条件付き
使用例: Bot対策、ブルートフォース対策
```

#### Challenge
```
用途: ブラウザ検証
動作: JavaScriptチャレンジ
終了: 条件付き
使用例: 自動化ツール検出
```

## 検査・フィルタリング機能

### 1. IPベースフィルタリング

**IP Sets:**
- IPv4とIPv6サポート
- 最大10,000アドレス/範囲
- CIDRブロック対応
- 動的更新可能

**使用例:**
```json
{
  "IPSetReferenceStatement": {
    "ARN": "arn:aws:wafv2:region:account:regional/ipset/name/id"
  }
}
```

**ユースケース:**
- 既知の攻撃者IPブロック
- 内部IPのホワイトリスト
- 地域別アクセス制御

### 2. 地理的フィルタリング

**GeoMatch:**
- 国コードベース (ISO 3166)
- 195以上の国・地域対応
- CloudFrontのエッジロケーション情報利用

**使用例:**
```json
{
  "GeoMatchStatement": {
    "CountryCodes": ["US", "CA", "MX"]
  }
}
```

**制限事項:**
- VPN/プロキシ経由は検出困難
- IPベースのため100%正確ではない

### 3. レートベースルール

**機能:**
- 5分間のウィンドウで集計
- IPアドレス単位でカウント
- カスタム集約キー対応

**設定パラメータ:**
```json
{
  "RateBasedStatement": {
    "Limit": 2000,  // 5分間の最大リクエスト数
    "AggregateKeyType": "IP",  // 集約キー
    "ScopeDownStatement": {  // 対象絞り込み (任意)
      // 追加条件
    },
    "ForwardedIPConfig": {  // 転送IP設定 (任意)
      "HeaderName": "X-Forwarded-For",
      "FallbackBehavior": "MATCH"
    }
  }
}
```

**集約キータイプ:**
- `IP`: ソースIPアドレス
- `FORWARDED_IP`: X-Forwarded-For等のヘッダー
- `CONSTANT`: すべてのリクエストを集約
- `CUSTOM_KEYS`: カスタムキー (Header, Cookie, Query等)

**ユースケース:**
- DDoS対策
- APIレート制限
- ブルートフォース攻撃対策
- スクレイピング対策

### 4. Bot Control

**機能レベル:**

#### Common (無料)
```
- ボット管理の基本
- カテゴリー別分類
  ├── Verified Bot (Google, Bing等)
  ├── Monitoring
  ├── Scraping
  ├── Advertising
  └── その他
```

#### Targeted (有料)
```
Common機能 +
- 機械学習ベース検出
- TLS指紋認識
- ブラウザ自動化ツール検出
- より精度の高い分類
```

**Bot カテゴリー:**
- **Verified**: 検証済みBot (検索エンジンクローラー等)
- **Unverified**: 未検証Bot
- **Category: Monitoring**: 監視Bot
- **Category: Scraping**: スクレイパー
- **Category: Advertising**: 広告関連
- **Category: Search Engine**: 検索エンジン

**アクション例:**
```
Verified Bot → Allow
Category: Monitoring → Allow
Category: Scraping → Block
Category: Advertising → Challenge
Unknown → Captcha
```

### 5. アプリケーション層攻撃対策

#### SQLインジェクション検出

**SqliMatchStatement:**
```json
{
  "SqliMatchStatement": {
    "FieldToMatch": {
      "QueryString": {}
    },
    "TextTransformations": [
      {"Priority": 0, "Type": "URL_DECODE"},
      {"Priority": 1, "Type": "HTML_ENTITY_DECODE"}
    ]
  }
}
```

**検出パターン:**
- UNION SELECT
- OR 1=1
- ' OR ''='
- SQL関数呼び出し
- コメント構文

#### XSS (Cross-Site Scripting) 検出

**XssMatchStatement:**
```json
{
  "XssMatchStatement": {
    "FieldToMatch": {
      "Body": {}
    },
    "TextTransformations": [
      {"Priority": 0, "Type": "HTML_ENTITY_DECODE"},
      {"Priority": 1, "Type": "URL_DECODE"}
    ]
  }
}
```

**検出パターン:**
- `<script>` タグ
- `javascript:` プロトコル
- イベントハンドラー (onclick等)
- Data URIs

#### その他の攻撃対策

**対応する攻撃:**
- Path Traversal (../../../etc/passwd)
- Remote File Inclusion (RFI)
- Local File Inclusion (LFI)
- Command Injection
- XML External Entity (XXE)
- Server-Side Request Forgery (SSRF)

### 6. Fraud Control

#### Account Takeover Prevention (ATP)

**機能:**
- 不正なログイン試行検出
- 資格情報スタッフィング対策
- 漏洩資格情報チェック

**設定:**
```json
{
  "ATPConfig": {
    "LoginPath": "/login",
    "RequestInspection": {
      "PayloadType": "JSON",
      "UsernameField": {"Identifier": "/username"},
      "PasswordField": {"Identifier": "/password"}
    },
    "ResponseInspection": {
      "StatusCode": {"SuccessCodes": [200]},
      "Header": {
        "Name": "login-success",
        "SuccessValues": ["true"]
      }
    }
  }
}
```

**検出シグナル:**
- 同一IPからの大量失敗ログイン
- 漏洩資格情報の使用
- 異常なログインパターン

#### Account Creation Fraud Prevention (ACFP)

**機能:**
- 不正なアカウント作成検出
- 使い捨てメールアドレス検出
- Botによる大量作成防止

**ユースケース:**
- プロモーション悪用防止
- スパムアカウント作成防止
- リソース枯渇攻撃対策

### 7. カスタムパターンマッチング

#### ByteMatchStatement
```
検索文字列による完全/部分一致
位置指定:
- EXACTLY: 完全一致
- STARTS_WITH: 前方一致
- ENDS_WITH: 後方一致
- CONTAINS: 部分一致
- CONTAINS_WORD: 単語一致
```

#### RegexMatchStatement
```
正規表現パターンマッチング
PCRE (Perl Compatible Regular Expressions)
最大500文字のパターン
```

#### RegexPatternSet
```
複数の正規表現パターンをセット化
最大10パターン
再利用可能
```

#### SizeConstraintStatement
```
フィールドサイズの制約
比較演算子:
- EQ: 等しい
- NE: 等しくない
- LT: より小さい
- LE: 以下
- GT: より大きい
- GE: 以上
```

## 管理機能

### 1. API/CLI/SDK

**WAFV2 API:**
```
主要なAPI操作:
- CreateWebACL
- UpdateWebACL
- DeleteWebACL
- ListWebACLs
- GetWebACL
- AssociateWebACL
- DisassociateWebACL
- CreateRuleGroup
- UpdateRuleGroup
- CreateIPSet
- UpdateIPSet
```

**AWS CLI例:**
```bash
# Web ACL作成
aws wafv2 create-web-acl \
  --name MyWebACL \
  --scope REGIONAL \
  --default-action Block={} \
  --rules file://rules.json

# Web ACL一覧取得
aws wafv2 list-web-acls --scope REGIONAL

# ALBに関連付け
aws wafv2 associate-web-acl \
  --web-acl-arn <web-acl-arn> \
  --resource-arn <alb-arn>
```

### 2. Infrastructure as Code

#### CloudFormation
```yaml
Resources:
  MyWebACL:
    Type: AWS::WAFv2::WebACL
    Properties:
      Name: MyWebACL
      Scope: REGIONAL
      DefaultAction:
        Block: {}
      Rules:
        - Name: RateLimitRule
          Priority: 1
          Statement:
            RateBasedStatement:
              Limit: 2000
              AggregateKeyType: IP
          Action:
            Block: {}
          VisibilityConfig:
            SampledRequestsEnabled: true
            CloudWatchMetricsEnabled: true
            MetricName: RateLimitRule
```

#### Terraform
```hcl
resource "aws_wafv2_web_acl" "main" {
  name  = "my-web-acl"
  scope = "REGIONAL"

  default_action {
    block {}
  }

  rule {
    name     = "rate-limit"
    priority = 1

    statement {
      rate_based_statement {
        limit              = 2000
        aggregate_key_type = "IP"
      }
    }

    action {
      block {}
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "rate-limit"
      sampled_requests_enabled   = true
    }
  }
}
```

### 3. AWS Firewall Manager統合

**機能:**
- 組織全体でのWAFポリシー管理
- 複数アカウント・リージョンへの一括適用
- コンプライアンス監視

**ユースケース:**
- エンタープライズ環境
- マルチアカウント戦略
- 集中管理と監査

## 観測機能

### 1. ログ記録

**ログ出力先:**
- **Amazon S3**: 長期保存、分析
- **CloudWatch Logs**: リアルタイム監視
- **Kinesis Data Firehose**: ストリーミング処理

**ログ形式:**
```json
{
  "timestamp": 1614556800000,
  "formatVersion": 1,
  "webaclId": "arn:aws:wafv2:...",
  "terminatingRuleId": "Default_Action",
  "terminatingRuleType": "REGULAR",
  "action": "BLOCK",
  "terminatingRuleMatchDetails": [],
  "httpSourceName": "ALB",
  "httpSourceId": "app/my-alb/...",
  "ruleGroupList": [],
  "rateBasedRuleList": [],
  "nonTerminatingMatchingRules": [],
  "requestHeadersInserted": null,
  "responseCodeSent": null,
  "httpRequest": {
    "clientIp": "1.2.3.4",
    "country": "US",
    "headers": [...],
    "uri": "/path",
    "args": "param=value",
    "httpVersion": "HTTP/1.1",
    "httpMethod": "GET",
    "requestId": "..."
  }
}
```

**ログのフィルタリング:**
- ルール別
- アクション別
- カスタムフィルター

### 2. CloudWatch メトリクス

**標準メトリクス:**
- `AllowedRequests`: 許可されたリクエスト数
- `BlockedRequests`: ブロックされたリクエスト数
- `CountedRequests`: カウントされたリクエスト数
- `PassedRequests`: デフォルトアクションで処理

**ディメンション:**
- WebACL
- Rule
- RuleGroup
- Region

**カスタムメトリクス:**
各ルールで個別にメトリクス名設定可能

### 3. サンプリングリクエスト

**機能:**
- 最新3時間の最大500リクエストをサンプル
- マッチしたルールの詳細確認
- デバッグとチューニングに活用

**表示情報:**
- リクエスト詳細 (ヘッダー、URI等)
- マッチしたルール
- 実行されたアクション
- タイムスタンプ

## 統合機能

### 保護対象サービス

| サービス | スコープ | 説明 |
|---------|---------|------|
| CloudFront | CLOUDFRONT | CDN統合 |
| ALB | REGIONAL | L7ロードバランサー |
| API Gateway | REGIONAL | REST API |
| AppSync | REGIONAL | GraphQL API |
| Cognito User Pool | REGIONAL | 認証 |
| App Runner | REGIONAL | コンテナサービス |
| Verified Access | REGIONAL | ゼロトラスト |

### AWS Shield統合

**Shield Standard (無料):**
- L3/L4 DDoS対策
- 自動適用
- WAFと連携

**Shield Advanced (有料):**
- 高度なDDoS対策
- WAF無料利用
- DDoS Response Team (DRT)
- コスト保護

### その他のAWSサービス統合

**Amazon CloudWatch:**
- メトリクス監視
- アラーム設定
- ダッシュボード作成

**AWS Config:**
- 設定変更履歴
- コンプライアンスチェック

**AWS Lambda:**
- カスタムロジック実装
- 自動応答

**Amazon Athena:**
- ログ分析
- SQL クエリ

## まとめ

AWS WAFは以下の包括的な機能を提供します:

✅ **保護**: Web ACL、ルール、マネージドルール
✅ **検査**: IP、Geo、Rate、Bot、攻撃パターン
✅ **管理**: API、IaC、Firewall Manager
✅ **観測**: ログ、メトリクス、サンプリング
✅ **統合**: 多様なAWSサービス対応

次のセクションでは、各機能の詳細な使い方を学んでいきます。
