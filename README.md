# Spanish Index Texas Produce Trucking Fleets CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Spanish US Trucking Fleet v2 Directory** (313,453 total rows across Spanish localized US trucking fleet and motor carrier lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Spanish Index Texas Produce Trucking Fleets"
```

## Sample Schema

Columns: `legal_name`, `dba_name`, `usdot`, `power_units`, `drivers`, `cargo_label`, `op_label`, `hazmat_label`, `city`, `state_name`, `last_update`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/es-trucking-fleet-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
