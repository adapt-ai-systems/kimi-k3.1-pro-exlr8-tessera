# Kimi K3.1 Pro k1p5 on 6x DGX Spark

Experimental EXLR8 k1p5 across 6x DGX Spark (TP=6, MXFP8 dense, INT4 head), 458K INT4 KV, 128K ctx, DSpark drafter.

## Run it

Requires `tesserax` 0.6.7 or newer.

```bash
# On each of the 6 DGX Spark nodes (start worker ranks first, rank 0 last):
tesserax --recipe git+https://github.com/adapt-ai-systems/kimi-k3.1-pro-exlr8-tessera#88d23230b9e6ad48ead90201aadbf6d3af3a96b7 serve --rank <0..5> --ranks 6 --peers "$PEERS" --verbs "$VERBS"
```

Or from a local clone of this repository:

```bash
tesserax --recipe ./dgx-spark-6x serve --rank <0..5> --ranks 6 --peers "$PEERS" --verbs "$VERBS"
```

## Configuration

- **Weights:** `kindlingai/Kimi-K3.1-Pro-exlr8-k1p5@84b2e312cd722750104c1730ec89d468ef56760b`
- **Manifest:** `k1p5`
- **Context / Slots:** 128K max context, 4 slots
- **KV Cache:** 458,752 tokens (INT4)
- **Peak Memory:** 110.82 GiB peak / 123.72 GiB total (12.90 GiB min free)

## Measured Results

Tested 2026-12-09 with `tesserax` 0.6.7 on 6x DGX Spark.

| Metric | Result |
|---|---|
| Speed benchmarks | Not measured yet (config and memory gate verified) |

Catalog: [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/)
