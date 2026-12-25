# CPM, CPC & CTR Calculator

Does CPM arithmetic (find CPM, campaign cost or impressions from the other two) and compares two ad platforms side by side by CPM, CTR, CPC, conversion rate and CPA.

Web version, no sign-up: https://staspirogov.pro/tools/cpm-calculator/

This repository holds the same formulas as the web page, as one TypeScript function with no runtime dependencies. It reads nothing and sends nothing: you pass numbers in, you get numbers back.

## Use it

Requires Node.js 20 or newer.

```
git clone https://github.com/stanislav-2026/cpm-calculator.git
cd cpm-calculator
npm ci
npm test
```

`npm test` builds the code and runs 7 worked examples from `test/cases.json`.

```js
import { calculate } from './dist/index.js';

const result = calculate({
  "currency": "USD",
  "mode": "cpm",
  "cost": 500,
  "impressions": 100000
});
console.log(result);
```

Output (unrounded, shortened to the main fields):

```json
{
  "ok": true,
  "formula_version": "1.0.0",
  "currency": "USD",
  "metrics": {
    "cpm": 5
  },
  "warnings": []
}
```

The full result also carries `warning_details` with a plain explanation of each warning and `assumptions`, the list of what the numbers take for granted. Bad input does not throw: you get `{ ok: false, error: { code, field, message } }`.

## Inputs

Percent fields end in `_pct` and use a 0 to 100 scale: 3 means 3%. Money is a plain number in one currency, with no currency sign. An empty field and a zero are different things: leave a field out if you do not know the value.

**Mode `cpm`**

| Field | Type | Required | What it is |
|---|---|---|---|
| `currency` | string | no, default USD | ISO 4217 code for every money field, for example USD. All money values use one currency; nothing is converted. |
| `mode` | `cpm` | yes | What to calculate: cpm, cost, impressions or compare. |
| `cost` | number | yes | Total campaign cost. Money in major units, without a currency sign. |
| `impressions` | integer | yes | Number of impressions. Whole number. |

**Mode `cost`**

| Field | Type | Required | What it is |
|---|---|---|---|
| `currency` | string | no, default USD | ISO 4217 code for every money field, for example USD. All money values use one currency; nothing is converted. |
| `mode` | `cost` | yes | What to calculate: cpm, cost, impressions or compare. |
| `cpm` | number | yes | Price of 1,000 impressions. Money in major units, without a currency sign. |
| `impressions` | integer | yes | Number of impressions. Whole number. |

**Mode `impressions`**

| Field | Type | Required | What it is |
|---|---|---|---|
| `currency` | string | no, default USD | ISO 4217 code for every money field, for example USD. All money values use one currency; nothing is converted. |
| `mode` | `impressions` | yes | What to calculate: cpm, cost, impressions or compare. |
| `cost` | number | yes | Total campaign cost. Money in major units, without a currency sign. |
| `cpm` | number | yes | Price of 1,000 impressions. Money in major units, without a currency sign. |

**Mode `compare`**

| Field | Type | Required | What it is |
|---|---|---|---|
| `currency` | string | no, default USD | ISO 4217 code for every money field, for example USD. All money values use one currency; nothing is converted. |
| `mode` | `compare` | yes | What to calculate: cpm, cost, impressions or compare. |
| `a.cost` | number | yes | Ad spend on platform A. Money in major units, without a currency sign. |
| `a.impressions` | integer | yes | Impressions on platform A. Whole number. |
| `a.clicks` | integer | yes | Clicks on platform A. Whole number. |
| `a.conversions` | integer | yes | Conversions on platform A. Use the same conversion type on both platforms. Whole number. |
| `b.cost` | number | yes | Ad spend on platform B. Money in major units, without a currency sign. |
| `b.impressions` | integer | yes | Impressions on platform B. Whole number. |
| `b.clicks` | integer | yes | Clicks on platform B. Whole number. |
| `b.conversions` | integer | yes | Conversions on platform B. Use the same conversion type on both platforms. Whole number. |

`inputSchema()` returns the same table as JSON Schema.

## Results

| Metric | Unit |
|---|---|
| `cpm` | currency per 1,000 impressions |
| `cost` | currency |
| `impressions` | impressions |
| `ctr_pct` | percent of impressions |
| `cpc` | currency per click |
| `cvr_pct` | percent of clicks |
| `cpa` | currency per conversion |
| `lower_cpa` | a | b | tie | null |

A metric that cannot be calculated is `null` and comes with a warning code.

## Formulas

Percent inputs are already divided by 100 in the formulas below.

Four mutually exclusive modes, chosen with `mode`.

```
mode cpm          cpm         = 1000 × cost / impressions     (impressions = 0 is an error, ZERO_DENOMINATOR)
mode cost         cost        = cpm × impressions / 1000
mode impressions  impressions = 1000 × cost / cpm             (cpm = 0 is an error, ZERO_DENOMINATOR)
```

Mode `compare` takes totals for platforms `a` and `b` and returns for each:

```
cpm     = 1000 × cost / impressions
ctr_pct = 100 × clicks / impressions
cpc     = cost / clicks
cvr_pct = 100 × conversions / clicks
cpa     = cost / conversions
```

A ratio with a zero denominator is `null` (`INSUFFICIENT_DATA`). `lower_cpa` is `a`, `b`, `tie`, or `null` when either CPA is missing. More clicks than impressions is an error (`INVALID_COUNT`). More conversions than clicks is allowed and raises `CONVERSIONS_EXCEED_CLICKS`.

Nothing is rounded. Round for display in your own interface.

## Limits

CPM is the price of 1,000 impressions, not of 1,000 people reached. The platform comparison is descriptive: it is not a significance test, and both platforms must use the same conversion type, period and currency.

This is arithmetic on the numbers you provide. It is not financial, tax or legal advice and it does not promise business results.

## Versioning

`formula_version` in every result is `1.0.0`. It changes whenever the same input would give a different result.

## Author

Stanislav Pirogov, performance marketing specialist. https://staspirogov.pro/about/

## License

MIT. See [LICENSE](LICENSE).
