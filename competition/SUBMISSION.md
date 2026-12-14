# Submission

## Track

- Track: ft-mistral
- Model: mistralai/Ministral-3-8B-Instruct-2512-BF16
- Best-use tracks: modal, openrouter
- Team lead: @YashSax
- Branch of the public fork that holds the final code: work

## What changed and why

Blockdreamer post-trains Ministral 3 8B to turn a text request into a Minecraft build of up to 128×128×128 blocks. The
model writes a short plan and a Python program; the program runs in a sandbox and the blocks and entities it
places are the build. Everything is in the `blockdreamer/` folder; Halo itself is unchanged. Training has three stages,
all run with Halo on Modal: SFT on programs written by a teacher model, SFT on the best of four judged samples per
request, and offline GRPO with positive advantages only. The rewards come from a vision model that scores pictures
of the four builds of a request side by side without knowing which is which. The result is an 8B open model that
builds live in the game through a Fabric mod.

## Result

Share of 160 held-out xlarge build requests whose program runs and places blocks: 29.38 percent for the base model,
86.67 percent for ours. One H100, 3 repeats (seeds 0, 1 and 2), one reply per request, temperature 1.0, min_p 0.05,
at most 8192 new tokens, thinking off. The base model is given the full function reference as its system prompt,
the student its short training system line. Programs run on the 128-block grid with a 6 second limit.

- seed 0: 29.38 -> 86.88
- seed 1: 31.88 -> 87.5
- seed 2: 26.88 -> 85.62

## How to reproduce

```bash
cd blockdreamer && python -m training.eval_builds --model YashSax/blockdreamer-ministral-8b
```

One GPU. Measured on an H100, where it takes 42 minutes (76 for the base model, whose prompt is longer). It needs no
API key and installs nothing beyond the Halo image.

## What it builds on

Nothing from other participants. Third-party models and tools are listed in the writeup.

## Limits

The headline number says whether a build comes out, not how good it looks. Build quality is measured by a judged
eval that needs an OpenRouter key: blind against our own SFT model, the final model scores +6.3 points on a 0 to
100 scale (mean of seeds 2, 3 and 4). The teacher model still scores about 18 points higher than ours in the same
kind of comparison. All training and eval requests are for the largest build size.

## Acknowledgment

- Rules read and accepted by: @YashSax, 2026-12-13
- Rules read and accepted by: @tnguyen2002, 2026-12-13
