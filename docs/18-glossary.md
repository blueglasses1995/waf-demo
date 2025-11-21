# AWS WAF 用語集

## A

### ACL (Access Control List)
アクセス制御リスト。AWS WAFでは、Web ACLがトラフィックのフィルタリングルールを定義します。

### Action
ルールがマッチした際に実行される動作。Allow、Block、Count、Captcha、Challengeがあります。

### Aggregate Key
レートベースルールで使用される集約キー。IP、FORWARDED_IP、CONSTANT、CUSTOM_KEYSのいずれか。

### ALB (Application Load Balancer)
AWS のレイヤー7ロードバランサー。WAFで保護可能なリソースの一つ。

### AWS Managed Rules
AWSが管理・提供するマネージドルールグループ。自動的に更新されます。

## B

### Block Action
リクエストをブロックし、403 Forbiddenレスポンスを返すアクション。

### Bot Control
Botトラフィックを検出・管理するAWS WAFの機能。Common(無料)とTargeted(有料)の2レベル。

### ByteMatchStatement
特定のバイト列にマッチするルールステートメント。

## C

### Capacity Units
→ WCU参照

### Captcha Action
人間検証のためのCaptchaチャレンジを提示するアクション。

### Challenge Action
ブラウザチャレンジ(JavaScript実行検証)を行うアクション。

### CloudFront
AWS のCDNサービス。グローバルなWeb ACLで保護可能。

### Count Action
リクエストをカウントのみ行い、通過させるアクション。テストや監視に使用。

### Custom Response
ブロック時に返すカスタムHTTPレスポンス。

## D

### Default Action
Web ACL内のすべてのルールにマッチしなかった場合に適用されるアクション。

### DDoS (Distributed Denial of Service)
分散型サービス拒否攻撃。AWS WAFとShieldで対策可能。

## F

### False Positive
正当なトラフィックを誤って攻撃と判定すること。

### FieldToMatch
ルールで検査する対象フィールド(URIパス、ヘッダー、ボディ等)。

### Firewall Manager
複数アカウント・リージョンでWAFポリシーを管理するAWSサービス。

### Forwarded IP
X-Forwarded-Forヘッダー等から取得したクライアントIPアドレス。

## G

### GeoMatch
地理的位置(国)によるマッチング。

## I

### IP Set
IPアドレスまたはIPアドレス範囲のコレクション。最大10,000エントリ。

### IPSetReferenceStatement
IP Setを参照するルールステートメント。

## J

### JSON Body
JSONフォーマットのリクエストボディ。WAFで検査可能。

## L

### Label
ルール間でコンテキストを共有するためのタグ。

### Lock Token
リソース更新時の楽観的ロックに使用されるトークン。

## M

### Managed Rule Group
再利用可能なルールのセット。AWS、Marketplace、またはカスタムで提供。

### Metric
CloudWatchで監視可能なメトリクス(AllowedRequests、BlockedRequests等)。

## O

### OWASP (Open Web Application Security Project)
Webアプリケーションセキュリティのオープンソースプロジェクト。

### Override Action
マネージドルールグループに対して適用するアクション。

## P

### Priority
ルールの評価順序を決定する整数値。0が最優先。

### Protection Pack
→ Web ACL参照(AWSが最近使い始めた用語)

## R

### Rate-Based Rule
5分間のウィンドウで一定数以上のリクエストをブロックするルール。

### Regex Pattern Set
正規表現パターンのコレクション。最大10パターン。

### Regional Scope
特定のAWSリージョンに配置されるWeb ACL。ALB、API Gateway等で使用。

### Rule
単一の検査条件とアクションの組み合わせ。

### Rule Group
複数のルールをまとめた再利用可能なコレクション。

## S

### Sampled Requests
最新3時間の最大500リクエストのサンプル。デバッグに使用。

### Scope
Web ACLの配置スコープ。REGIONALまたはCLOUDFRONT。

### Scope-Down Statement
レートベースルールやマネージドルールの対象を絞り込む条件。

### Shield
AWS のDDoS保護サービス。Standard(無料)とAdvanced(有料)。

### SQL Injection (SQLi)
データベースへのSQL文を注入する攻撃手法。

### Statement
ルールのマッチ条件を定義する部分。

## T

### Text Transformation
検査前にテキストを正規化する処理(URL_DECODE、LOWERCASE等)。

### Token Domain
CaptchaまたはChallengeトークンが有効なドメイン。

## V

### Visibility Config
ルールやWeb ACLのログ・メトリクス設定。

## W

### WAF (Web Application Firewall)
Webアプリケーション層での攻撃を防御するファイアウォール。

### WAFV2
AWS WAFの最新APIバージョン(2019年11月リリース)。

### Web ACL (Web Access Control List)
ルールをまとめたAWS WAFの中心的なリソース。

### WCU (Web ACL Capacity Units)
ルールの複雑さを表す容量単位。1つのWeb ACLは最大1,500 WCU。

## X

### X-Forwarded-For (XFF)
プロキシやロードバランサーがクライアントIPを伝えるHTTPヘッダー。

### XSS (Cross-Site Scripting)
悪意あるスクリプトをWebページに注入する攻撃手法。

## 略語一覧

| 略語 | 正式名称 |
|-----|---------|
| ACL | Access Control List |
| ACFP | Account Creation Fraud Prevention |
| ALB | Application Load Balancer |
| API | Application Programming Interface |
| ARN | Amazon Resource Name |
| ATP | Account Takeover Prevention |
| CRS | Core Rule Set |
| DDoS | Distributed Denial of Service |
| DNS | Domain Name System |
| IAM | Identity and Access Management |
| IP | Internet Protocol |
| JSON | JavaScript Object Notation |
| OWASP | Open Web Application Security Project |
| PCRE | Perl Compatible Regular Expressions |
| RFI | Remote File Inclusion |
| SDK | Software Development Kit |
| SQL | Structured Query Language |
| SQLi | SQL Injection |
| SSRF | Server-Side Request Forgery |
| URI | Uniform Resource Identifier |
| URL | Uniform Resource Locator |
| VPC | Virtual Private Cloud |
| WAF | Web Application Firewall |
| WCU | Web ACL Capacity Units |
| XFF | X-Forwarded-For |
| XSS | Cross-Site Scripting |
| XXE | XML External Entity |
