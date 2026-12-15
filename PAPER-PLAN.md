# claimledger v2: paper plan (started 2026-11-20)

Target: TMLR (rolling, double blind, no novelty requirement; reproducibility studies are in scope and can earn the
Reproducibility Certification). Working title: "Which memory benchmark numbers have a file behind them? Vendor
claims on LongMemEval and LoCoMo, recounted and re-run under one setup."

## Scope rule (Zaid, 2026-11-20): $0 only

Anything that needs paid API calls is skipped. Arm 1 is free. Arm 2 runs only with a local open judge (Ollama) and is
labelled as such. Arm 3 runs only stacks that work fully local (BM25, embed, MemPalace, mem0 OSS / Graphiti with a local
LLM if they install), never presented as reproductions of claims made with gpt-4o or gpt-5.

## Thesis

A memory vendor's headline number is a claim about one run of one stack under one answerer and judge. The paper asks
three questions per claim, cheapest first, and stops at the first one that cannot be answered:

1. **Artifact.** Is there a per-question file for the run behind the headline, and does it recount to the headline?
2. **Judge.** Holding the vendor's own generated answers fixed, how far does the score move under a second judge and
   under the LongMemEval paper's question-type prompts?
3. **Matched rerun.** Under one fixed answerer, judge, dataset hash and top-k, what do the open-source stacks score,
   next to plain BM25 and embedding baselines on the same questions?

The opinion that makes it not a leaderboard: a number with no file behind it is reported as "no artifact", not as a
score, and no claim is called reproduced or refuted when any setting differs (`compare` prints NOT COMPARED).

## Status of each claim (verified 2026-11-20 unless marked)

| Vendor | Headline | Arm 1 (artifact) | Arm 2 (judge) | Arm 3 (rerun) |
|---|---|---|---|---|
| MemPalace 3.11.0 | 96.6% R@5, LongMemEval-S | reproduces exactly, 483/500; BM25 476/500, McNemar p = 0.28 (done 2026-11-10) | n/a (retrieval only) | done |
| Mem0 Platform | LME 94.4 / 94.8, LoCoMo 92.5 / 91.8 (top 200 / 50) | **no file for any of the four.** Committed files (edcd6f1, gpt-5 answerer and judge) recount to 467/500, 452/500, 1410/1540, 1273/1540, the README's values before PR #8 (2026-05-13) raised them and changed only README.md | possible on the April files ($, answers are in the files) | platform: terms 2.3(i) restrict benchmarking, not run; OSS SDK: Apache 2.0, runnable |
| Zep Cloud | LoCoMo 94.7, LME 90.2 (gpt-5.4) | no file on the claims page; committed `benchmarks/locomo/experiments` are 5 configs x 10 runs with gpt-4o-mini, means 0.696 to 0.803, a different setting | only on committed LoCoMo runs | Cloud: terms 2.3(i) need written consent to publish; Graphiti (Apache 2.0) runnable |
| Zep paper 2025 | LME-S 71.2 (gpt-4o) | **no file**: getzep/zep-papers@4b7f26c has `zep_longmem_eval.ipynb` with no saved outputs and no results JSON (rechecked 2026-12-15: HEAD still 4b7f26cc76cc; the only result-like files are the LoCoMo grades and search results) | | Graphiti + local LLM only ($0 rule) |
| Zep blog 2025 | LoCoMo 75.14 +/- .17 | **adds up**: `zep_locomo_grades.json` (sha256 2ecb7010...) gives 1157/1540 = 75.13%; all four category values match exactly | | |
| Supermemory | "#1", 95% Recall@15 / 97% Recall@20 on LME | **no file**: no results in supermemoryai/memorybench or supermemory (gh tree + code search; rechecked 2026-12-15 at memorybench@5d50af45d888 and supermemory@573060dcb5f0, 0 result-like json/jsonl/csv paths); the report links only the GitHub org. Its compare page says "Neither has been reproduced under a matched setup" (supermemory.ai/compare/supermemory-vs-mem0, quote from a fetch agent, re-read before citing) | | retrieval claim fits Arm 3 at $0 if self-host runs |
| Letta | LoCoMo 74.0 (gpt-4o-mini, filesystem agent) | **no file**: blog links letta-leaderboard `locomo_benchmark.py` (code, gpt-4o-mini, judge via `grade_sample`), no outputs committed (rechecked 2026-12-15 at letta-leaderboard@802a79426327: `leaderboard/locomo/` holds the script, the agent prompt and the input `locomo10.json` only); blog names no judge | | not reproducible as stated |

## Prior work (from a search agent, 2026-11-20; open each before citing)

- Maximem, "The state of AI memory in 2026: claimed vs observed" (blog, 2026-05-27): re-ran Mem0 and Zep with gpt-5; a
  competitor, no per-question file diff. Partial overlap; must be cited.
- arXiv 2609.38021 (repeated judging, reader variation, negative controls on LongMemEval-S, one custom chain): overlaps Arm 2.
- arXiv 2609.22231 EvalMem (seven memory systems, LoCoMo + LME-S, EMNLP 2026 Findings): full text not read; could pre-empt
  Arm 3. **Read before spending money.**
- arXiv 2604.21284 (MemPalace critical analysis), Penfield Labs LoCoMo key audit, getzep/zep-papers#5, mem0#7641.
- Read 2026-11-20 (summarising fetch): EvalMem tests TiMem, O-Mem, EverMemOS, MemOS, MemBox, MemoryOS, GAM, none of the
  five vendors here, no vendor-headline comparison: no pre-emption. 2609.38021: same-answer re-judging moved 479 to 478,
  cross-judge agreement 493/500, own system only. Maximem: Mem0 observed 57.5% then 73.8% vs claimed 93.4%; tables are images.
- Category labels: on LoCoMo, Zep's README calls category 2 "Open Domain" and 3 "Temporal"; Mem0's files call 2 "temporal" and
  3 "open-domain". snap-research/locomo `evaluation.py` does not name 2-4 one-to-one, so per-category numbers across vendors
  are not comparable as labelled.
- No found work diffs vendor headlines against vendor per-question files. That is Arm 1 and the paper's lead.

## Related work paragraph (draft, 2026-12-13, from full-text reads; recheck quotes before submission)

Two recent works sit closest. EvalMem (Liu et al., arXiv 2609.22231 v2, 2 Nov 2026) diagnoses seven research memory systems (TiMem, O-Mem, EverMemOS, MemOS, MemBox, MemoryOS, GAM) on LoCoMo (1,986 questions incl. 446 negative), LongMemEval-S (500) and its own DynaMem-Bench, with gpt-4o-mini answers, gpt-5-mini judging and LLM "Examiners" that attribute errors to encoding, retrieval or generation. It runs every system itself under one configuration and never states or checks a vendor's published number, and none of the five commercial systems we audit is in it. Maximem's blog "The state of AI memory in 2026: claimed vs observed" (27 May 2026, updated 28 Oct 2026) re-runs hosted Mem0 on LongMemEval with gpt-5 and reports 57.5% and 73.8% observed against a published 93.4%, attributing the gap to dataset-specific prompt rules it reads from Mem0's committed prompt files; Maximem sells a competing memory product (Synap), its own per-question outputs are not published, and its Zep and SuperMemory numbers appear only as images. Neither work counts correct answers in a vendor's own committed per-question result files against that vendor's headline, which is our Arm 1; Maximem's prompt-file audit is the nearest overlap and is cited as such. Our Arm 2 (judge variation) overlaps EvalMem's backup-judge check (at most 0.6 pp shift) and arXiv 2609.38021 only in method, not in subject.

Overlap per arm: Arm 1 none (Maximem adjacent: prompt files, not outputs). Arm 2 method overlap with EvalMem and 2609.38021. Arm 3 no system overlap with EvalMem; Maximem re-runs Mem0/Zep/SuperMemory hosted, we run self-hosted OSS at $0.

## Order of work

1. DONE 2026-12-13: read EvalMem and Maximem in full; related-work paragraph above -> verify: overlap stated per arm.
2. DONE 2026-12-15: Arm 1 for Zep 2025 paper, Supermemory, Letta -> each row has a pinned commit and "no file" (gh api trees at HEAD).
3. Arm 2 on Mem0's April files: re-judge the committed generated answers with gpt-4o and the LongMemEval prompts, and with
   one open judge -> verify: per-question agreement table, kappa, and the score under each judge. Needs a key.
4. Arm 3: mem0 OSS, Graphiti, Supermemory self-host, MemPalace, BM25, embed on LongMemEval-S (pinned sha256), one answerer
   and judge, 3 repeats -> verify: claimledger reports with every setting, McNemar against BM25. Needs a key and budget;
   run one conversation first to measure real cost.
5. Write-up in the TMLR template, anonymized; supplement = this repo at a tag.

## Decisions that are Zaid's

- API budget and key (Arms 2 and 3). The $120 to $650 range in the opportunity note is not checked; the first smoke run
  measures it.
- Whether to write to Mem0 asking for the files behind the PR #8 numbers before submission. Asking is fair practice and
  makes Arm 1 stronger; Zaid writes it.
- Platform runs (Mem0, Zep Cloud): skip, or ask for written consent.
- Timing against exams, and when anything about a named vendor goes public (TMLR is double blind; a public repo under his
  name with these findings is a de-anonymization question to settle first).
