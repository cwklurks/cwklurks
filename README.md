16, building small-hardware ML and evals in BC.

- [calclm](https://github.com/cwklurks/calclm) — 3.7M ternary LLM running on a TI-84 Plus CE (48 MHz eZ80, ~150 KB RAM, 0.67 tok/s)
- merged evals & tooling PRs in [inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai/pulls?q=is:pr+is:merged+author:cwklurks) and [huggingface/datasets](https://github.com/huggingface/datasets/pulls?q=is:pr+is:merged+author:cwklurks)
- [grok-kernel-case-study](https://github.com/cwklurks/grok-kernel-case-study) — had Grok 4.7 try to speed up calclm's eZ80 kernel. 31 tries, 2 correct, best 0.68% faster. everything's logged.
