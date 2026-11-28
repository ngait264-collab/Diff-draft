# Faster line diff (local entry draft)

Prepared for [make.fun's diff bounty](https://make.fun/bounty/diff-speed-01-run-20261126). This draft keeps the format and driver of the makefun-diff 1.0.0 MIT baseline and replaces its edit search's per-node objects with packed integer backpointers. Upstream license and notices are included. No dependencies, secrets or transcripts.

Run with Node 22.18+ and the official kit's cases.json: set MAKEFUN_INPUT_DIR to its input directory and MAKEFUN_OUTPUT_DIR to an existing output directory, then run node main.ts. The default paths are /input and /output. Local tests: all four official practice answers and 3,000 seeded comparisons matched. Local timing is not the final tournament's score or proof of eligibility. This is a draft, not a signed or submitted archive.
