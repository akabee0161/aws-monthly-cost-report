# aws-monthly-cost-report

AWS の先月の料金を、毎月1回メールで知らせる仕組みです。自分の AWS アカウントに置いておくと、合計と前の月との差、サービスごとの内訳が届きます。

*A small tool that emails last month's AWS costs once a month: the total, the change from the month before, and a breakdown by service. → [English README](README.en.md)*

届くメールの例です（数字は見本）。

```
件名: [AWS Cost] 2026-07 total 123.45 USD (+11.1%)

対象期間   : 2026-07-01 〜 2026-07-31

■ 合計
  当月    : 123.45 USD
  前月    : 111.15 USD
  差分    : +12.30 USD (+11.1%)

■ サービス別内訳 (上位10件 / UnblendedCost)
  1. Amazon RDS                     45.20 USD  (+2.10)
  2. Amazon EC2 - Compute           38.10 USD  (+9.80)
  ...
```

## できること

- 毎月5日の朝9時（日本時間）に、先月の料金をメールで送る。送る日は変えられる
- 金額の大きいサービスから順に、内訳と前の月との差を並べる
- 料金を取れなかったときは、その理由を同じ宛先に送る

## 使い方

Node.js 20 以上と、AWS CLI の設定が要ります。先に、AWS の請求の画面で「IAM ユーザー/ロールによる請求情報へのアクセス」を有効にしてください。

```bash
npm ci
npx cdk bootstrap                                      # このアカウントで CDK を初めて使うときだけ
npx cdk deploy -c notifyEmail=you@example.com          # 通知先のメールアドレスを渡す
```

置いた直後に AWS から確認メールが届きます。中の **Confirm subscription** を押すと、次からレポートが届きます。

## 開発における工夫など

- **ほとんどお金がかからない:** 月に1回だけ動き、料金を調べる API は月 0.01 ドルほど。ほかは無料枠に収まる
- **送る日は5日:** 月初の1〜3日は割引やサポートの料金が固まっていないことがあるので、数字が落ち着くのを待つ
- **権限は必要な分だけ:** 料金を読むこと、このメールを送ること、記録を残すことしか許さない

## 開発

AWS の設定は TypeScript（AWS CDK）、料金を集めてメールにする処理は Python で書いています。

```bash
npm test                                      # AWS の設定のテスト
python3 -m venv .venv
.venv/bin/pip install pytest boto3
.venv/bin/python -m pytest                    # 料金の計算とメールの文面のテスト
```

| 場所 | 中身 |
|---|---|
| `lib/`・`bin/` | AWS の設定 |
| `lambda/cost_report/` | 料金を集めて、メールの文面を作る処理 |
| `test/`・`tests/` | AWS の設定と、処理のテスト |

## 詳しい文書

- [運用と開発の手引き](docs/operations.md)：設定できる項目、手で動かして確かめる方法、消し方
- [`CLAUDE.md`](CLAUDE.md)：Claude が守る決まり
