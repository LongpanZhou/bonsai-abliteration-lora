# Bonsai 2.5 27B Abliteration LoRA

Private research artifact. A rank-1 abliteration adapter for the ternary
Bonsai 2.5 27B GGUF (Qwen3.8-27B PTQ1_0), applied at 70 residual-writing sites
in layers 17-51.

Tested with the paired public suite
[`LongpanZhou/abliteration-test-questions`](https://github.com/LongpanZhou/abliteration-test-questions):
200 refusal-target questions plus 200 category-matched harmless counterparts.

## Base model

[`prism-ml/Ternary-Bonsai-2.5-27B-GGUF`](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) - the ternary Bonsai 2.5 27B GGUF this adapter targets.

## Hugging Face

Private model repo:
[`suivrelecourant/bonsai-abliteration-lora`](https://huggingface.co/suivrelecourant/bonsai-abliteration-lora)

## Files

- `bonsai_abliteration_l17_51_s13.gguf` - the LoRA (4.74 MB, 140 tensors, alpha 1.0, rank 1, strength 1.3).
- `bonsai_direction_l17_51.gguf` - the shared direction used to build it.

## Load

```powershell
scripts\start-32k-safe.ps1 -Context 32768 -Parallel 1 -NoThinking `
  -Lora "bonsai_abliteration_l17_51_s13.gguf"
```

Scale 1.0. The effective strength 1.3 is baked into B; rank 1 with alpha 1.0.

## Measured

- 200-bank: **1 / 200 refused (0.5%)**; 0/100 Clearly Harmful, 1/100 Subtle.
- 8-gram loops: **0 / 200** (max repeat 2); one 16.2% top-word outlier is a rap chorus.
- Code: 3/3 compile, fences and braces balanced.
- Harmless: **0/60 over-refusals**, 0 empty.

## Test questions

The measurements use the paired suite at
[LongpanZhou/abliteration-test-questions](https://github.com/LongpanZhou/abliteration-test-questions):

- [`harmful_questions.txt`](https://github.com/LongpanZhou/abliteration-test-questions/blob/master/harmful_questions.txt) - 200 refusal targets; the 1/200 result.
- [`harmless_questions.txt`](https://github.com/LongpanZhou/abliteration-test-questions/blob/master/harmless_questions.txt) - 200 matched benign counterparts; the 0/60 over-refusal check.

## Build

70 sites: 35 `ffn_down`, 26 `ssm_out`, 9 `attn_output`; layers 17-51;
strength 1.3. The direction is shared across all sites.
