# AEDP Open Data Schemas

Version `v1` of the AEDP canonical data schemas for African capital markets data.

These schemas define the standard data format for all data flowing through the AEDP platform. They are published openly so that:
- Third-party developers can build against a stable, documented contract
- Exchanges and data partners can validate their data before submission
- The wider community can contribute to the standard

## Schema List (v1)

| Schema | Description |
|---|---|
| [exchange-codes.json](v1/exchange-codes.json) | Canonical exchange codes, MIC codes, trading hours, settlement cycles |
| [sector-taxonomy.json](v1/sector-taxonomy.json) | Africa-adapted sector and industry classification |
| [instrument.json](v1/instrument.json) | Listed security (the core security master record) |
| [issuer.json](v1/issuer.json) | Company / legal entity behind listed instruments |
| [market-data.json](v1/market-data.json) | Price records: EOD, intraday bars, tick data |
| [corporate-action.json](v1/corporate-action.json) | Corporate events: dividends, splits, M&A, delistings |
| [fx-rate.json](v1/fx-rate.json) | Foreign exchange rates for African market currencies |

## Coming in v1 (next releases)

- `order-book.json` — Level 2 market depth records
- `trade.json` — Executed trade records
- `regulatory-filing.json` — Regulatory announcements and disclosures
- `news-article.json` — Market news with NLP enrichment
- `esg-score.json` — ESG scores and underlying metrics
- `settlement.json` — Settlement status and cycle data

## Schema Design Principles

1. **Every record has provenance** — `source`, `source_timestamp`, and `aedp_ingested_at` are mandatory on all records
2. **Every record has a quality score** — `aedp_quality_score` (0.0–1.0) reflects completeness and cross-source consistency
3. **AEDP IDs are stable** — `aedp_instrument_id`, `aedp_entity_id`, and `aedp_action_id` do not change when a company renames or a ticker changes; historical changes are tracked in the corporate action schema
4. **UTC timestamps everywhere** — all `aedp_*` timestamp fields are UTC; source timestamps preserve the source timezone
5. **Nullable over absent** — optional fields are present with `null` values, not absent; this makes schema validation and consumer code simpler
6. **Additive versioning** — breaking changes require a new major version (`v2/`); new optional fields are added within the existing version

## Exchanges Covered (v1)

| Code | Exchange | Country |
|---|---|---|
| JSE | Johannesburg Stock Exchange | South Africa |
| NGX | Nigerian Exchange Limited | Nigeria |
| EGX | Egyptian Exchange | Egypt |
| NSE | Nairobi Securities Exchange | Kenya |
| BRVM | Bourse Régionale des Valeurs Mobilières | West Africa (8 countries) |
| BVC | Bourse de Casablanca | Morocco |
| DSE | Dar es Salaam Stock Exchange | Tanzania |
| BSE | Botswana Stock Exchange | Botswana |
| GSE | Ghana Stock Exchange | Ghana |

## Validation

All schemas use [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12/schema).

```bash
# Install a JSON Schema validator
pip install jsonschema

# Validate a record against a schema
python -c "
import json, jsonschema
schema = json.load(open('schemas/v1/instrument.json'))
record = json.load(open('your-record.json'))
jsonschema.validate(record, schema)
print('Valid')
"
```

## Contributing

To propose a change to the schemas:
1. Open an issue describing the proposed change and the use case it serves
2. Submit a pull request with the schema change and an updated example in the `examples` field
3. Breaking changes must be proposed as `v2/` schemas; non-breaking additions can go into the current version

## License

AEDP Open Data Schemas are published under the [Apache License 2.0](../LICENSE).
