# PULSAR 16 Store

Community disk catalog for **PULSAR 16** — zero-cost, powered by GitHub + GitHub Actions.

## How It Works

1. Published disks live as JSON files inside `disks/*.pulsar.json`.
2. `catalog.json` holds the storefront index loaded automatically by PULSAR 16 via GitHub Raw / jsDelivr.
3. Clicking **Submit a Disk -> Submit via GitHub Issue** inside PULSAR 16 opens a pre-filled issue in this repository.
4. The GitHub Action (`.github/workflows/publish-disk.yml`) validates the JSON, commits `disks/<id>.pulsar.json`, updates `catalog.json`, and closes the issue automatically.

## One-Time GitHub Setup

- In **Settings -> Actions -> General -> Workflow permissions**, select **Read and write permissions** and click **Save**.
