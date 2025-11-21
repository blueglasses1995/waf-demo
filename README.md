# AWS WAF 完全学習カリキュラム

## 概要
このリポジトリは、AWS WAF (Web Application Firewall) を体系的に学習するための包括的なカリキュラムです。技術的原理、公式仕様、設計思想、歴史的背景から実務的なハンズオンまで、AWS WAFのすべてを網羅しています。

## 📚 カリキュラム構成

### 1. 基礎編
- [AWS WAFの歴史と進化](./docs/01-history-and-evolution.md)
- [技術的原理と設計思想](./docs/02-technical-principles.md)
- [AWS WAFの仕組みとアーキテクチャ](./docs/03-how-it-works.md)

### 2. 機能詳細編
- [コア機能一覧](./docs/04-core-features.md)
- [Web ACL (Access Control List)](./docs/05-web-acl.md)
- [ルールとルールグループ](./docs/06-rules-and-rule-groups.md)
- [AWS Managed Rules](./docs/07-managed-rules.md)
- [カスタムルール作成](./docs/08-custom-rules.md)
- [レートベースルール](./docs/09-rate-based-rules.md)
- [Bot Control](./docs/10-bot-control.md)
- [IP Sets と Regex Pattern Sets](./docs/11-ip-sets-and-regex.md)
- [ログとモニタリング](./docs/12-logging-and-monitoring.md)

### 3. 実践編
- [保護対象リソース](./docs/13-protected-resources.md)
- [AWS WAF と他のAWSサービスの統合](./docs/14-aws-integration.md)
- [パフォーマンスとコスト最適化](./docs/15-optimization.md)
- [セキュリティベストプラクティス](./docs/16-best-practices.md)

### 4. ハンズオン編
- [ハンズオン1: 基本的なWeb ACLの作成](./hands-on/01-basic-web-acl/README.md)
- [ハンズオン2: SQLインジェクション対策](./hands-on/02-sql-injection-protection/README.md)
- [ハンズオン3: レート制限の実装](./hands-on/03-rate-limiting/README.md)
- [ハンズオン4: Bot Control導入](./hands-on/04-bot-control/README.md)
- [ハンズオン5: カスタムルールの高度な活用](./hands-on/05-advanced-custom-rules/README.md)
- [ハンズオン6: ログ分析とモニタリング](./hands-on/06-logging-monitoring/README.md)
- [ハンズオン7: 本番環境デプロイメント](./hands-on/07-production-deployment/README.md)

### 5. 参考資料
- [公式ドキュメントリンク集](./docs/17-official-resources.md)
- [用語集](./docs/18-glossary.md)
- [FAQ](./docs/19-faq.md)
- [トラブルシューティング](./docs/20-troubleshooting.md)

## 🎯 学習目標

このカリキュラムを完了することで、以下のスキルを習得できます：

1. **AWS WAFの基礎理解**
   - Web Application Firewallの役割と重要性
   - AWS WAFの歴史的背景と進化
   - 設計思想と技術的原理

2. **実装能力**
   - Web ACLの設計と構築
   - 各種ルールの作成とチューニング
   - AWS Managed Rulesの活用
   - カスタムルールの実装

3. **運用能力**
   - ログの分析とモニタリング
   - パフォーマンスチューニング
   - コスト最適化
   - トラブルシューティング

4. **実務適用力**
   - セキュリティベストプラクティスの適用
   - 本番環境への安全なデプロイ
   - 継続的な改善とメンテナンス

## 📖 学習の進め方

### 初学者向け（学習時間: 約40時間）
1. 基礎編を順番に読む（10時間）
2. 機能詳細編で各機能を理解する（15時間）
3. ハンズオン1-3を実施する（10時間）
4. 実践編でベストプラクティスを学ぶ（5時間）

### 中級者向け（学習時間: 約25時間）
1. 基礎編を流し読み（2時間）
2. 機能詳細編で不明な機能を重点的に学習（8時間）
3. ハンズオン4-6を実施する（12時間）
4. 実践編で実務的な知識を深める（3時間）

### 上級者向け（学習時間: 約15時間）
1. 機能詳細編で最新機能を確認（3時間）
2. ハンズオン5-7を実施する（10時間）
3. ベストプラクティスとトラブルシューティングを確認（2時間）

## 🛠️ 前提知識

このカリキュラムを効果的に学習するために、以下の知識があることが望ましいです：

- AWSの基本的な知識（VPC、EC2、ALB、CloudFrontなど）
- HTTPプロトコルの基礎知識
- Webアプリケーションのセキュリティ基礎（OWASP Top 10など）
- JSONフォーマットの理解
- 基本的な正規表現の知識

## 💻 ハンズオン実施に必要な環境

- AWSアカウント（Free Tierで多くのハンズオンが実施可能）
- AWS CLI（最新版）
- Terraformまたは CloudFormation の基礎知識（推奨）
- ターミナル環境（bash/zshなど）

## 📋 重要な注意事項

### バージョンについて
- このカリキュラムは **AWS WAF V2** を対象としています
- AWS WAF Classic は **2025年9月30日にサポート終了** となります
- 既存のClassic環境からV2への移行も本カリキュラムでカバーしています

### コストについて
- AWS WAFは従量課金制です
- ハンズオン実施時には料金が発生します
- 各ハンズオンには概算コストを記載しています
- 実施後は必ずリソースを削除してください

### セキュリティについて
- 本カリキュラムは学習目的で作成されています
- 本番環境への適用は十分な検証とテストを行ってください
- セキュリティ設定は各組織の要件に応じて調整してください

## 🔄 更新履歴

- 2025-11-21: カリキュラム初版作成
  - AWS WAF V2の最新機能を反映
  - 2025年の最新情報を含む

## 📞 サポート

質問や改善提案は、GitHubのIssueまたはPull Requestでお願いします。

## 📄 ライセンス

このカリキュラムはMITライセンスの下で公開されています。

---

**それでは、AWS WAFの学習を始めましょう！**
