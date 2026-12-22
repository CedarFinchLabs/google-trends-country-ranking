# Rank Google Trends topics across countries

Compare searches across markets and build a shortlist for a morning editorial meeting. A topic that ranks in two countries comes before a single-country spike.

[Open TrendBatch on Apify](https://apify.com/obliging_marshland/trend-batch) · [n8n workflow](workflow.json) · [Example input](input.json)

**[Tutorial · How to compare Google Trends across countries with Python](TUTORIAL.md)**

## Try it offline

Download and extract this repository. Open a terminal in its folder and run the following command with Python 3.9 or newer. No packages, credentials or network connection are required.

```sh
python3 example.py
```

Open `report.csv` in your spreadsheet app. Each run replaces this file. The bundled sample is fictional and its links are placeholders.

| topic | markets | countries | bestPosition |
| --- | --- | --- | --- |
| Solar eclipse | 2 | GB, US | 3 |
| Cup final | 1 | GB | 1 |

## Run with your data

1. Edit **countries, mode, watchlist** in `input.json`. Use two-letter codes. Keep mode set to `all` for the full picture. Case and outer whitespace are ignored. Translations are separate. Check the Actor output for skipped markets.
2. Check [current pricing](https://apify.com/obliging_marshland/trend-batch/pricing). Cedar Finch operates TrendBatch. Live requests use your own Apify credits. Only send data you have permission to process.
3. Set `APIFY_TOKEN` through your local environment or secret manager. Keep it out of files and command history. Run once with the following command.

```sh
python3 example.py --live
```

If the request times out, check your Apify runs before retrying. An empty result produces a CSV with column headers only.

## Use n8n instead

Import [workflow.json](workflow.json) from file. Edit **Choose target countries** in n8n separately from the Python input. In the HTTP Request node select a Header Auth credential with name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`. Replace the placeholder inside the credential only.

Run manually and download the CSV from the final node. No schedule is enabled. No community nodes are required. Keep live outputs private.

MIT licensed integration examples · Cedar Finch
