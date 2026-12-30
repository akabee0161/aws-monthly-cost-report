# aws-monthly-cost-report

A small tool that emails last month's AWS costs once a month. Put it in your AWS account, and you receive the total, the change from the month before, and a breakdown by service.

*[日本語の README](README.md)*

An example of the email (sample figures; the body is in Japanese):

```
Subject: [AWS Cost] 2026-07 total 123.45 USD (+11.1%)

対象期間   : 2026-07-01 〜 2026-07-31          (period)

■ 合計                                          (total)
  当月    : 123.45 USD                          (this month)
  前月    : 111.15 USD                          (previous month)
  差分    : +12.30 USD (+11.1%)                 (change)

■ サービス別内訳 (上位10件 / UnblendedCost)     (top 10 services)
  1. Amazon RDS                     45.20 USD  (+2.10)
  2. Amazon EC2 - Compute           38.10 USD  (+9.80)
  ...
```

## Features

- Sends last month's costs at 9:00 a.m. Japan time on the 5th of each month; the day can be changed
- Lists services from the most expensive, each with its change from the month before
- If the costs cannot be read, sends the reason to the same address

## Usage

You need Node.js 20 or later and a configured AWS CLI. First, turn on "IAM user and role access to billing information" in the AWS billing console.

```bash
npm ci
npx cdk bootstrap                                      # only the first time you use CDK in this account
npx cdk deploy -c notifyEmail=you@example.com          # the address that receives the report
```

AWS then sends a confirmation email. Press **Confirm subscription** in it to start receiving reports.

## How it's built

- **It costs almost nothing:** it runs once a month, the cost API is about 0.01 USD a month, and the rest fits in the free tier
- **Sent on the 5th:** discounts and support fees may not be settled in the first few days of a month, so it waits for the figures to settle
- **Only the permissions it needs:** it may read costs, send this email, and write its log, and nothing else

## Development

The AWS setup is written in TypeScript with the AWS CDK, and the part that collects the costs and writes the email is in Python.

```bash
npm test                                      # tests for the AWS setup
python3 -m venv .venv
.venv/bin/pip install pytest boto3
.venv/bin/python -m pytest                    # tests for the calculations and the email text
```

| Path | Contents |
|---|---|
| `lib/`, `bin/` | The AWS setup |
| `lambda/cost_report/` | Collects the costs and writes the email |
| `test/`, `tests/` | Tests for the setup and for the processing |

## Documentation (in Japanese)

- [Operations guide](docs/operations.md): options, running it by hand, and removing it
- [`CLAUDE.md`](CLAUDE.md): the rules Claude follows
