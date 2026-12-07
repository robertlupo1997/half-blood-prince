# G5 re-grade of the density-revised prompt (2026-12-06)

- Command: `python eval/eval_harness.py --provider claude-cli --model opus --judge-provider codex-cli --json-out docs/evidence/2026-12-06-g5-rerun/eval-result.json`
- Machine: the owner's Windows PC (native Windows 11, Python 3.12, codex-cli 0.167.0, Claude Code 2.1.337). Code at the commit in `commit.txt`, plus the codex-cli stdin fix committed next to this file.
- `"self_judged": false`.

| Metric | 2026-10-23 | 2026-12-06 | Threshold |
|---|---:|---:|---:|
| Voice consistency | 3.80 | 4.00 | 3.5 |
| Relevance | 5.00 | 4.80 | 4.0 |
| Insight depth | 4.00 | 3.60 | 3.5 |
| Variety | 3.40 | 3.20 | 3.0 |
| Density | 3.40 | 4.00 | 3.5 |
| Overall | 3.92 (B) | 3.92 (B) | |

Note counts per case: 5, 5, 4, 5, 4. Every metric average passes. The harness exits 1 because two cases (cooking, rhetoric) score 3.0 on insight depth against 3.5. The 2026-10-23 values are computed from `../2026-10-23-g5/eval-result.json`. Insight depth fell from 4.00 to 3.60 while density rose: fewer notes, and two cases now fall short on insight.

**A first run on 2026-12-06 was void, and it is not committed.** Every score was 1/5, and the judge wrote that the marginalia were missing. Cause: on Windows `codex` is an npm `.CMD` shim, and cmd.exe cut the prompt argument at its first newline, so Codex saw only line 1. A direct test confirmed it: with the same two-line prompt, argv gave line 1 only, and stdin gave both lines. The fix sends the prompt on stdin and reads and writes UTF-8. A second Windows fault garbled non-ASCII text ("CO₂" became "COâ‚‚"); the claude-cli provider now decodes UTF-8 too. The table in `run.log` shows `�` for cut-off cells and quotes: that is the console encoding of the table only, and `eval-result.json` is correct UTF-8.
