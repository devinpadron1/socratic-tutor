# Inference 01: Model Memory Sizing

```
Topic: Model memory sizing               overall: █████░░░░░ 47%
-----------------------------------------------------------------
1 bytes per param          [██████░░░░]  3/5
2 weight memory            [██████░░░░]  3/5
3 unit shortcuts           [██████░░░░]  3/5
4 overhead / KV cache      [████░░░░░░]  2/5  <- next focus
5 device budget            [██████░░░░]  3/5
6 working backwards        [░░░░░░░░░░]  0/5  (untested)
-----------------------------------------------------------------
```

## State

- **Topic:** Mental math for LLM memory sizing (weights, KV cache, activations, runtime, device budget)
- **Learner device:** M1 Pro, 16 GB unified (~10.7 GB GPU budget at default 2/3)
- **Last updated:** 2026-12-07 (migrated from Inference Engine Explained thread)

### Covered
- Bits-to-bytes conversion; weights = params × bytes
- macOS unified memory GPU limit (~2/3 on ≤36 GB, ~75% above)
- Rule of thumb: total ≈ weights × 1.2 at ~4k context, single user
- KV cache scales linearly with context length and concurrent users, and is usually reserved up front for max context (`n_ctx`)
- Real "4-bit" quantized files average ~4.5 bits/param (scales + higher-precision layers)
- Four memory pieces: weights + KV cache + activations + runtime (~0.5 GB fixed)

### Misconceptions / Gaps
- Initially forgot overhead when checking whether 35 GB weights fit in 36 GB
- Overhead stayed at 2/5: still needed prompting to include activations and runtime, and described activations as "some space" without estimating a number
- Unit slip: wrote "4.5 GB per parameter" instead of "4.5 GB total"

### Next
1. Re-test building a full 4-piece total (weights + KV cache + activations + runtime) unprompted with concrete numbers
2. Start subskill 6 (**working backwards**, e.g., largest model at 4-bit on a 16 GB Mac)
3. Spaced review of subskills 1–3 and 5
