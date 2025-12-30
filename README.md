AI-generated output is considered a draft artifact until cryptographically accepted by a human.

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   AI OUTPUT     │────▶│  ACCEPTANCE      │────▶│    MERGED       │
│   (draft)       │     │  RECEIPT         │     │    (accepted)   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
        │                        │
        │    NO RECEIPT          │   VALID RECEIPT
        ▼                        ▼
   ┌─────────┐              ┌─────────┐
   │  FAIL   │              │  PASS   │
   └─────────┘              └─────────┘
```

## How It Works

- AI origin MUST be declared via `ai_generated: true` in commit metadata
- Merge FAILS without a valid Acceptance Receipt
- Receipt MUST be cryptographically signed and schema-valid

## Enable

```yaml
# .github/workflows/receipt-required.yml
name: Require Acceptance Receipt
on: [push, pull_request]
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: theonlypal/ai-actions-require-acceptance@v1
```

## Verify Locally

```bash
./cli/verify-receipt receipt.json
```

## Schema

See `schema/acceptance_receipt.json`
