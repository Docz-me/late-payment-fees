# late-payment-fees

> Open dataset: statutory late-payment interest, fees and grace periods by jurisdiction.

A small, hand-verified JSON dataset of late-payment rules relevant to freelancers and B2B invoices. Maintained by [Docz.me](https://docz.me) — the all-in-one freelance toolkit.

If you build invoicing software, contract templates, or chase-up automation, this saves you the work of stitching together EU directives, government statutes, and bar-association notes.

## Data

[`data.json`](./data.json) — array of country records.

### Schema

```ts
type LatePaymentRule = {
  country: string;                    // kebab-case slug, e.g. "united-kingdom"
  statutoryInterestPct: number | null; // statutory annual interest rate (%) — null if contract-only
  maxPct: number | null;               // legal cap on annual interest (%) — null if uncapped
  flatFee: {                           // statutory recovery-cost fee, if any
    amount: number;
    currency: string;
    notes?: string;
  } | null;
  gracePeriodDays: number | null;      // statutory grace period before interest accrues
  basis: "statutory" | "contractual" | "mixed";
  notes: string;                       // freelancer-relevant context, dispute mechanisms, edge cases
  source_url: string;                  // primary government / statute source
  verified_date: string;               // ISO date when the entry was last verified
};
```

### Example

```json
{
  "country": "united-kingdom",
  "statutoryInterestPct": 8,
  "maxPct": null,
  "flatFee": {
    "amount": 40,
    "currency": "GBP",
    "notes": "Tiered: £40 (debt < £1k), £70 (£1k–10k), £100 (> £10k). Per Late Payment of Commercial Debts Act."
  },
  "gracePeriodDays": 30,
  "basis": "statutory",
  "notes": "Statutory rate is 8% above the Bank of England base rate. Flat recovery fee in addition to interest. Applies to B2B and B2G commercial debts.",
  "source_url": "https://www.gov.uk/late-commercial-payments-interest-debt-recovery",
  "verified_date": "2026-04-24"
}
```

## Usage

### Direct import (Node / Bun / Deno)

```js
import data from "https://raw.githubusercontent.com/Docz-me/late-payment-fees/main/data.json" assert { type: "json" };

const uk = data.find(c => c.country === "united-kingdom");
console.log(uk.statutoryInterestPct); // 8
```

### As an npm-free dependency

```bash
curl -O https://raw.githubusercontent.com/Docz-me/late-payment-fees/main/data.json
```

### CDN

```
https://cdn.jsdelivr.net/gh/Docz-me/late-payment-fees@main/data.json
```

## Scope

This dataset focuses on what a freelancer needs to know to claim interest and recovery costs on a late B2B invoice. It is **not** legal advice — for actual recovery action, consult a qualified solicitor or small-claims adviser in the relevant jurisdiction.

Out of scope:

- B2C consumer credit interest
- Industry-specific schemes (construction, public procurement) unless noted
- Tax-debt interest (different regime)
- Procedural rules for court action (only mentioned in `notes` where useful)

## Contributing

Spotted a stale rate or missing country? PRs welcome.

1. Fork and edit `data.json`.
2. Keep entries alphabetical by `country` slug.
3. Update `verified_date` to the ISO date you re-checked the official source.
4. Cite the primary statute or government page in `source_url` — not a third-party summary.
5. Open a PR with the country slug in the title (e.g. `Add: india`).

## Verification policy

Every entry should be re-verified at least every 12 months — statutory rates often track central-bank base rates and change quarterly or annually.

## License

[MIT](./LICENSE) — use freely, attribution appreciated but not required.

## Related

- [freelance-vat-rates](https://github.com/Docz-me/freelance-vat-rates) — VAT/GST/sales-tax rates by country.
- [awesome-freelance](https://github.com/Docz-me/awesome-freelance) — curated freelance tools and resources.
- [Docz.me](https://docz.me) — invoicing with auto-chase that applies this data.
