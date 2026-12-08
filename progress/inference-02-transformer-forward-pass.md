# Inference 02: Transformer Forward Pass

```
Topic: Transformer forward pass          overall: ██░░░░░░░░ 17%
-----------------------------------------------------------------
1 tokenization & embeddings [██████░░░░]  3/5
2 QKV & causal attention    [██░░░░░░░░]  1/5  <- current focus
3 MHA vs. GQA / MQA         [░░░░░░░░░░]  0/5
4 residuals, norms & MLP    [░░░░░░░░░░]  0/5
5 prefill vs. decode        [██░░░░░░░░]  1/5
6 logits & sampling         [░░░░░░░░░░]  0/5
7 MoE basics                [██░░░░░░░░]  1/5
-----------------------------------------------------------------
```

## State

- **Topic:** Transformer forward pass (for inference)
- **Last updated:** 2026-12-07

### Covered
- Decoder-only architecture (drops encoder; uses only decoder stack to read prompt and generate tokens)
- Tokenization → integer token IDs → row lookup in `wte` (`vocab_size × d_model`)
- Learned positional embeddings `wpe` (`max_ctx × d_model`), indexed by position `0..T-1` and added element-wise to `wte[ids]`
- Why addition beats concatenation (keeps `d_model` at 768 instead of doubling it and 4×-ing every `d_model × d_model` weight matrix; 768D has room for both)
- Why `wpe` can't extrapolate (array `IndexError` + no learned vector for unseen positions) → why Llama/modern models use RoPE inside attention instead

### Misconceptions / Gaps
- Said `KeyError` / OOM instead of `IndexError` on a fixed-size array (minor, clarified)
- Needs spaced review on subskill 1 to reach 4/5
- Unaware of individual Q/K/V roles and causal masking

### Next
1. Subskill 2: Q, K, V projections, dot-product similarity, causal mask, softmax, weighted sum of V
2. Spaced review of subskill 1 (tokenization/embeddings/RoPE)
