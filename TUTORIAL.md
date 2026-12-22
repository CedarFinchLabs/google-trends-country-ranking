# How to compare Google Trends across countries with Python

Which story should lead a newsletter that goes to readers in two countries? In our example, “Cup final” ranks first in Great Britain. “Solar eclipse” ranks sixth in the US and third in Great Britain. If the goal is to reach both markets, the second story has the stronger signal.

Here’s a way to make that decision reproducible using a CSV export and the Python standard library.

## Run the offline example

You'll need Python 3.9 or newer. [Download the example ZIP](https://github.com/CedarFinchLabs/google-trends-country-ranking/archive/refs/heads/main.zip), extract it and open a terminal in the folder containing [example.py](https://github.com/CedarFinchLabs/google-trends-country-ranking/blob/main/example.py).

```sh
python3 example.py
```

This reads the fictional data in `sample.json` and writes `report.csv`. No API key, account or package installation is needed. Each run replaces that CSV.

## Count distinct countries before looking at rank

Use the market count as the first sorting key and the best local position as the tiebreaker. A smaller position is better. If a feed contains the same search twice, counting rows would give it an extra vote. A set of country codes prevents that.

The example below adds a duplicate on purpose. The final assertion checks that it cannot turn a two-country topic into a three-country one.

Save this as `check.py` next to `example.py` and run `python3 check.py`.

```python
from example import load, report

rows = load(False)
ranked = report(rows + [rows[0]])
for r in ranked:
    print(r["topic"], r["countries"], r["bestPosition"])
assert ranked[0]["markets"] == 2
```

### Expected output

```text
Solar eclipse GB, US 3
Cup final GB 1
```

## Read the result as an editor

The first line reports the best position in either country. It does not say the topic ranked third in both. For a regional newsletter, you might reverse the sorting priorities or use the position in one target market.

The grouping rule trims outer spaces and lowercases text. That merges “Solar eclipse” and “solar eclipse”. It deliberately leaves translations separate. If you need multilingual coverage, keep a small table of reviewed aliases and apply it before grouping.

## Try a live TrendBatch export

Set `countries` in `input.json` to `["US", "GB"]` and leave `mode` set to `all`. Check for skipped countries in the run output before treating a topic as local. A missing feed can make a genuinely shared story look regional. The screenshot below shows an earlier three-market result from a larger scan.

![One search in three markets with local traffic estimates and feed positions](preview.png)

[Cedar Finch](https://github.com/CedarFinchLabs/google-trends-country-ranking) maintains [TrendBatch on Apify](https://apify.com/obliging_marshland/trend-batch). The offline exercises are free. The optional live request uses your own Apify credits. Check [current pricing](https://apify.com/obliging_marshland/trend-batch/pricing) before running it.

Set `APIFY_TOKEN` in your environment using a secret manager, then run `python3 example.py --live`. Keep your token out of source files. The [n8n workflow](https://github.com/CedarFinchLabs/google-trends-country-ranking/blob/main/workflow.json) offers another route with its own inputs and credential. The offline checks above use the fixture even after a live export.

*Written with AI assistance. The offline Python examples were tested against the linked sample data.*
