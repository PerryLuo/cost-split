# USD as the only supported currency

All Expenses are recorded in USD. Multi-currency support is explicitly out of scope for the initial version.

Adding multi-currency later would require schema changes (storing currency codes alongside amounts), display logic (formatting per locale), and potentially conversion rates for Balance calculations. Deferring this keeps the data model and Split logic simple while the core product is being built.

## Considered options

- **USD only** (chosen) — single currency field, no conversion logic needed
- **Multi-currency from the start** — more complete, but adds meaningful complexity before the core splitting logic is validated
