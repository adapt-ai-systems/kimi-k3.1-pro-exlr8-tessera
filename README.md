# Kimi K3.1 Pro Recipes for Tessera

Experimental Tessera recipe for Kimi-K3.1-Pro EXLR8 k1p5 across 6x NVIDIA DGX Spark (TP=6 over RoCE) with DSpark drafter.

**Track:** Experimental / Lab | **Catalog:** [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/) | **Engine:** [Tessera](https://github.com/kindlingai/tessera)

Each recipe pins its Hugging Face weights to an exact 40-character commit SHA and declares its verified KV cache and memory budget.

## Measured Speed

| Hardware | Variant | 1 Session (Code / Struct) | Multi-Session | Prefill (32K) | Context | Peak Memory |
|---|---|---:|---:|---:|---:|---:|
| 6x DGX Spark | [k1p5](dgx-spark-6x/) | - | - | - | 128K | 110.8 GiB |

Speeds are tokens/sec measured on Adapt AI Systems hardware. A hyphen (`-`) means not measured yet.

## Run a Recipe

Install Tessera first:

```bash
curl -LsSf https://tessera.kindlingai.dev/install | sh
```

### 6x DGX Spark: Kimi K3.1 Pro k1p5

Experimental EXLR8 k1p5 across 6x DGX Spark (TP=6, MXFP8 dense, INT4 head), 458K INT4 KV, 128K ctx, DSpark drafter.

```bash
# On each of the 6 DGX Spark nodes (start worker ranks first, rank 0 last):
tesserax --recipe git+https://github.com/adapt-ai-systems/kimi-k3.1-pro-exlr8-tessera#88d23230b9e6ad48ead90201aadbf6d3af3a96b7 serve --rank <0..5> --ranks 6 --peers "$PEERS" --verbs "$VERBS"
```

Tested 2026-12-09 (`tesserax` >= 0.6.7). Full breakdown: [dgx-spark-6x/README.md](dgx-spark-6x/README.md)

## Connect Any OpenAI-Compatible Client

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "kimi-k3.1-pro", "messages": [{"role": "user", "content": "Hello!"}]}'
```

## Evaluation & Quality Receipts

| Variant | Quality v2 | Tool Eval | RealMark | BusinessMark | 128K Needle |
|---|---:|---:|---:|---:|---|
| 6x DGX Spark (k1p5) | - | - | - | - | - |

## Links

- All Adapt AI Systems recipes and numbers: [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/)
- Tessera inference engine: [github.com/kindlingai/tessera](https://github.com/kindlingai/tessera)
- Open EXLR8 weights: [huggingface.co/kindlingai](https://huggingface.co/kindlingai)

## License

Recipe files and documentation are Apache-2.0 (see [LICENSE](LICENSE)). Model weights follow the upstream license (See Hugging Face model card).
