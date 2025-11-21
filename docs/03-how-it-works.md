# AWS WAFの仕組みとアーキテクチャ

## 目次
- [全体アーキテクチャ](#全体アーキテクチャ)
- [リクエスト処理フロー](#リクエスト処理フロー)
- [Web ACLの構造](#web-aclの構造)
- [ルール評価メカニズム](#ルール評価メカニズム)
- [統合パターン](#統合パターン)

## 全体アーキテクチャ

### コンポーネント図

```
┌─────────────────────────────────────────────────────────────┐
│                     AWS WAF アーキテクチャ                    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              管理プレーン (Control Plane)              │  │
│  ├───────────────────────────────────────────────────────┤  │
│  │  ・Web ACL管理                                        │  │
│  │  ・ルール/ルールグループ管理                          │  │
│  │  ・IPセット/Regexパターンセット管理                   │  │
│  │  ・設定の検証・保存・配布                            │  │
│  └───────────────────────────────────────────────────────┘  │
│                          ↓↑                                  │
│             設定配布 / ステータス報告                         │
│                          ↓↑                                  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              データプレーン (Data Plane)               │  │
│  ├───────────────────────────────────────────────────────┤  │
│  │  ・トラフィック検査エンジン                          │  │
│  │  ・ルール評価                                        │  │
│  │  ・アクション実行                                    │  │
│  │  ・メトリクス収集                                    │  │
│  │  ・ログ生成                                          │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                               │
└─────────────────────────────────────────────────────────────┘
         ↓                                        ↓
┌──────────────────┐                    ┌──────────────────┐
│  保護対象リソース │                    │   ログ/メトリクス │
│  ・CloudFront     │                    │  ・S3            │
│  ・ALB            │                    │  ・CloudWatch    │
│  ・API Gateway    │                    │  ・Kinesis       │
│  ・その他         │                    │                  │
└──────────────────┘                    └──────────────────┘
```

### リージョナル vs グローバル

AWS WAFは2つのスコープで動作します:

#### リージョナルスコープ

```
┌─────────────────────────────────────┐
│      ap-northeast-1 (東京)          │
│  ┌───────────────────────────────┐  │
│  │   Regional Web ACL            │  │
│  └───────────────────────────────┘  │
│              ↓                      │
│  ┌───────────────────────────────┐  │
│  │   ALB / API Gateway           │  │
│  │   AppSync / Cognito           │  │
│  │   App Runner / Verified Access│  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

- 特定のAWSリージョンに配置
- リージョナルサービス（ALB、API Gateway等）を保護
- リージョンごとに個別設定

#### グローバルスコープ (CloudFront)

```
┌─────────────────────────────────────────┐
│         Global (us-east-1に保存)         │
│  ┌───────────────────────────────────┐  │
│  │   Global Web ACL                  │  │
│  └───────────────────────────────────┘  │
│              ↓ 配布                     │
└─────────────┬───────────────────────────┘
              ↓
┌─────────────┴───────────────────────────┐
│    CloudFront (グローバル分散)           │
├─────────────────────────────────────────┤
│  東京エッジ │ シドニーエッジ │ その他     │
└─────────────────────────────────────────┘
```

- us-east-1リージョンで管理
- 全世界のCloudFrontエッジロケーションに配布
- グローバルな保護

## リクエスト処理フロー

### 詳細なフロー図

```
クライアント
    ↓
    │ 1. HTTPリクエスト送信
    ↓
┌────────────────────────────────────────┐
│  AWS WAF インスペクション開始           │
├────────────────────────────────────────┤
│  2. リクエストパース                    │
│     ・ヘッダー解析                      │
│     ・URIパース                         │
│     ・ボディ読み込み (必要な場合)      │
└────────────────────────────────────────┘
    ↓
┌────────────────────────────────────────┐
│  3. テキスト変換適用                   │
│     ・URL_DECODE                        │
│     ・HTML_ENTITY_DECODE                │
│     ・LOWERCASE                         │
│     ・その他                            │
└────────────────────────────────────────┘
    ↓
┌────────────────────────────────────────┐
│  4. Web ACLルール評価                  │
│     (優先順位順に処理)                 │
└────────────────────────────────────────┘
    ↓
    ├─ ルール1評価
    │   ├─ マッチ → アクション確認
    │   │   ├─ Block/Allow → [終了]
    │   │   └─ Count → [次へ]
    │   └─ 非マッチ → [次へ]
    ↓
    ├─ ルール2評価
    │   └─ ...
    ↓
    ├─ ルールN評価
    │   └─ ...
    ↓
┌────────────────────────────────────────┐
│  5. デフォルトアクション適用            │
│     (すべてのルールが非マッチの場合)   │
└────────────────────────────────────────┘
    ↓
┌────────────────────────────────────────┐
│  6. アクション実行                      │
│     ・Allow → リクエスト転送           │
│     ・Block → 403応答返却              │
│     ・Captcha → チャレンジページ表示   │
│     ・Count → ログのみ、転送           │
└────────────────────────────────────────┘
    ↓
┌────────────────────────────────────────┐
│  7. ログ記録                           │
│     ・リクエスト詳細                   │
│     ・マッチしたルール                 │
│     ・実行されたアクション             │
└────────────────────────────────────────┘
    ↓
┌────────────────────────────────────────┐
│  8. メトリクス更新                     │
│     ・リクエストカウント               │
│     ・ブロックカウント                 │
│     ・ルール別カウント                 │
└────────────────────────────────────────┘
    ↓
保護対象リソース (Allowの場合)
または
403エラーレスポンス (Blockの場合)
    ↓
クライアント
```

### タイミング図

```
時刻 →
0ms     5ms     10ms    15ms    20ms
│───────│───────│───────│───────│
├─ リクエスト受信
│
├─ WAF検査開始
│  │
│  ├─ パース (0.5ms)
│  │
│  ├─ ルール評価 (1-3ms)
│  │
│  ├─ アクション実行 (0.5ms)
│  │
│  └─ ログ記録 (非同期)
│
├─ バックエンド転送 (Allow時)
│
└─ レスポンス返却
```

**平均処理時間:**
- CloudFront統合: 1-3ms
- ALB統合: 3-7ms
- 複雑なルール: +2-5ms

## Web ACLの構造

### 階層構造

```
Web ACL
├── Name
├── Scope (REGIONAL / CLOUDFRONT)
├── Default Action (Allow / Block)
├── Rules (優先順位順)
│   ├── Rule 1 (Priority: 0)
│   │   ├── Name
│   │   ├── Statement (条件定義)
│   │   │   ├── Type (IPSet, ByteMatch, etc.)
│   │   │   ├── FieldToMatch (検査対象)
│   │   │   └── Text Transformations
│   │   ├── Action (Allow/Block/Count/Captcha)
│   │   └── Visibility Config
│   │
│   ├── Rule 2 (Priority: 1)
│   │   └── ...
│   │
│   └── Rule N
│
├── Visibility Config (全体のログ設定)
├── Custom Response Bodies (カスタムレスポンス)
├── Token Domains (Captcha用)
└── Association Config (関連付けリソース)
```

### Rule Statementの種類

#### 1. 基本的なマッチステートメント

```json
{
  "ByteMatchStatement": {
    "SearchString": "malicious-pattern",
    "FieldToMatch": {
      "UriPath": {}
    },
    "TextTransformations": [
      {"Priority": 0, "Type": "LOWERCASE"},
      {"Priority": 1, "Type": "URL_DECODE"}
    ],
    "PositionalConstraint": "CONTAINS"
  }
}
```

**種類:**
- `ByteMatchStatement`: バイト列マッチ
- `SqliMatchStatement`: SQLインジェクション検出
- `XssMatchStatement`: XSS検出
- `SizeConstraintStatement`: サイズ制約
- `GeoMatchStatement`: 地理的マッチ
- `IPSetReferenceStatement`: IPセット参照
- `RegexMatchStatement`: 正規表現マッチ
- `RegexPatternSetReferenceStatement`: 正規表現セット参照

#### 2. 論理結合ステートメント

```json
{
  "AndStatement": {
    "Statements": [
      {
        "GeoMatchStatement": {
          "CountryCodes": ["CN", "RU"]
        }
      },
      {
        "ByteMatchStatement": {
          "SearchString": "/admin",
          "FieldToMatch": {"UriPath": {}}
        }
      }
    ]
  }
}
```

**種類:**
- `AndStatement`: すべての条件が真
- `OrStatement`: いずれかの条件が真
- `NotStatement`: 条件の否定

#### 3. レートベースステートメント

```json
{
  "RateBasedStatement": {
    "Limit": 2000,
    "AggregateKeyType": "IP",
    "ScopeDownStatement": {
      "ByteMatchStatement": {
        "SearchString": "/api/",
        "FieldToMatch": {"UriPath": {}}
      }
    }
  }
}
```

#### 4. マネージドルールグループステートメント

```json
{
  "ManagedRuleGroupStatement": {
    "VendorName": "AWS",
    "Name": "AWSManagedRulesCommonRuleSet",
    "ExcludedRules": [],
    "ScopeDownStatement": null,
    "ManagedRuleGroupConfigs": []
  }
}
```

### FieldToMatch - 検査対象の指定

```
HTTP Request
├── Method
│   └── FieldToMatch: {"Method": {}}
│
├── URI
│   ├── UriPath: /path/to/resource
│   │   └── FieldToMatch: {"UriPath": {}}
│   └── QueryString: ?param=value
│       └── FieldToMatch: {"QueryString": {}}
│
├── Headers
│   ├── User-Agent: Mozilla/5.0
│   ├── Cookie: session=abc123
│   └── Custom-Header: value
│       └── FieldToMatch: {"SingleHeader": {"Name": "user-agent"}}
│       └── FieldToMatch: {"Headers": {}}  // すべてのヘッダー
│
└── Body
    ├── JSON: {"key": "value"}
    │   └── FieldToMatch: {"JsonBody": {"MatchPattern": ...}}
    │
    └── Other: raw data
        └── FieldToMatch: {"Body": {}}
```

**主なFieldToMatch:**
- `Method`: HTTPメソッド
- `UriPath`: URIパス
- `QueryString`: クエリ文字列
- `SingleHeader`: 特定のヘッダー
- `Headers`: すべてのヘッダー
- `Cookies`: Cookie
- `Body`: リクエストボディ
- `JsonBody`: JSONボディ
- `SingleQueryArgument`: 特定のクエリパラメータ

### Text Transformations - 変換処理

検査前にテキストを正規化します:

```
元のリクエスト: /Path%2FTo%2F%3Cscript%3E

適用変換:
1. URL_DECODE    → /Path/To/<script>
2. LOWERCASE     → /path/to/<script>
3. HTML_ENTITY_DECODE → /path/to/<script>

検査実行: パターンマッチング
```

**利用可能な変換:**
- `NONE`: 変換なし
- `COMPRESS_WHITE_SPACE`: 空白圧縮
- `HTML_ENTITY_DECODE`: HTMLエンティティデコード
- `LOWERCASE`: 小文字化
- `URL_DECODE`: URLデコード
- `URL_DECODE_UNI`: Unicode対応URLデコード
- `BASE64_DECODE`: Base64デコード
- `BASE64_DECODE_EXT`: 拡張Base64デコード
- `CMD_LINE`: コマンドライン正規化
- `NORMALIZE_PATH`: パス正規化
- `NORMALIZE_PATH_WIN`: Windowsパス正規化
- `REMOVE_NULLS`: NULL文字削除

## ルール評価メカニズム

### 優先順位ベースの評価

```
Web ACL
│
├── Rule (Priority: 0)  ← 最初に評価
│   Action: Block
│   Statement: IPSet match
│   → マッチした場合、即座にブロック（終了）
│
├── Rule (Priority: 1)
│   Action: Count
│   Statement: Geo match
│   → マッチしてもカウントのみ（継続）
│
├── Rule (Priority: 2)
│   Action: Allow
│   Statement: Regex match
│   → マッチした場合、即座に許可（終了）
│
└── Default Action: Block
    → すべてのルールが非マッチの場合に適用
```

### アクションの種類と動作

#### 1. Allow (許可)
```
効果: リクエストを保護対象リソースに転送
終了: Yes (以降のルール評価なし)
ログ: Yes
メトリクス: AllowedRequests カウンター増加
```

#### 2. Block (ブロック)
```
効果: 403 Forbiddenレスポンスを返却
終了: Yes (以降のルール評価なし)
ログ: Yes
メトリクス: BlockedRequests カウンター増加
カスタマイズ: カスタムレスポンスボディ設定可能
```

#### 3. Count (カウント)
```
効果: アクションなし（検査のみ）
終了: No (次のルールへ継続)
ログ: Yes
メトリクス: CountedRequests カウンター増加
用途: テスト、監視、段階的ロールアウト
```

#### 4. Captcha (チャレンジ)
```
効果: Captchaチャレンジを提示
終了: 条件付き
  - トークン未所持 → チャレンジページ表示
  - トークン所持 → 次のルールへ継続
ログ: Yes
メトリクス: CaptchaRequests カウンター増加
```

#### 5. Challenge (チャレンジ)
```
効果: ブラウザチャレンジ（JavaScript実行検証）
終了: 条件付き
  - チャレンジ未通過 → チャレンジ実行
  - チャレンジ通過 → 次のルールへ継続
ログ: Yes
用途: Botフィルタリング
```

### ラベルシステム

ラベルを使用してルール間でコンテキストを共有:

```
Rule 1: (Priority: 0)
  Statement: GeoMatch (Country: CN)
  Action: Count
  Label: "high-risk-country"

Rule 2: (Priority: 1)
  Statement: LabelMatchStatement
    Scope: LABEL
    Key: "high-risk-country"
  AND ByteMatchStatement
    SearchString: "/admin"
  Action: Block

→ 中国からの/adminアクセスのみブロック
```

**ラベルの特徴:**
- ルール評価中のみ有効
- リクエスト間で永続化されない
- 複雑な条件ロジックの実現

### Web ACL Capacity Units (WCU)

各ルールはWCUを消費します:

```
Web ACL (最大 1,500 WCU)
├── AWS Managed Rule: Core Rule Set (700 WCU)
├── Custom Rule 1: IP Set (1 WCU)
├── Custom Rule 2: Regex (25 WCU)
├── Custom Rule 3: Rate-based (2 WCU)
└── Custom Rule 4: Byte Match (10 WCU)

合計: 738 WCU / 1,500 WCU (49%)
```

**WCU管理のベストプラクティス:**
- 複雑なルールは慎重に追加
- 不要なルールは削除
- マネージドルールグループの選択的利用

## 統合パターン

### パターン1: CloudFront + WAF

```
Internet
    ↓
┌─────────────────────────────────────┐
│  CloudFront Distribution             │
│  ┌───────────────────────────────┐  │
│  │  Global Web ACL               │  │
│  │  (us-east-1で管理)            │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
    ↓
Origin (S3 / ALB / Custom)
```

**ユースケース:**
- グローバルなWebサイト
- CDN利用
- エッジでの保護

### パターン2: ALB + WAF

```
Internet
    ↓
┌─────────────────────────────────────┐
│  VPC (ap-northeast-1)                │
│  ┌───────────────────────────────┐  │
│  │  Regional Web ACL             │  │
│  └───────────────────────────────┘  │
│              ↓                       │
│  ┌───────────────────────────────┐  │
│  │  Application Load Balancer    │  │
│  └───────────────────────────────┘  │
│              ↓                       │
│  ┌───────────────────────────────┐  │
│  │  EC2 / ECS / Lambda            │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

**ユースケース:**
- リージョナルなアプリケーション
- VPC内のリソース保護
- マイクロサービス

### パターン3: API Gateway + WAF

```
Internet
    ↓
┌─────────────────────────────────────┐
│  API Gateway                         │
│  ┌───────────────────────────────┐  │
│  │  Regional Web ACL             │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
    ↓
Lambda / HTTP Integration
```

**ユースケース:**
- REST API保護
- WebSocket API保護
- サーバーレスアプリケーション

### パターン4: 多層防御

```
Internet
    ↓
CloudFront (Global WAF)
    ↓
ALB (Regional WAF)
    ↓
Application
```

**ユースケース:**
- 高度なセキュリティ要件
- 異なる層での異なるルール
- DDoS対策の多層化

## まとめ

AWS WAFの仕組みを理解することで:

1. **効果的なルール設計**が可能になります
2. **パフォーマンスの最適化**ができます
3. **トラブルシューティング**が容易になります
4. **コスト最適化**の判断ができます

次は、[コア機能一覧](./04-core-features.md)で、AWS WAFが提供するすべての機能を詳しく見ていきます。
