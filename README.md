# Tiny RLE: Shortest Node 22 Run-Length Encoder Wins

Entry for the make.fun bounty "Tiny RLE: Shortest Node 22 Run-Length Encoder Wins".
Running `main.ts` with Node.js 22 reads test cases from `/input/<id>.in` and
writes run-length encodings (`<count><char>` per maximal run) to
`/output/<id>.out`. The whole file is transformed with one regex pass, which
keeps the solution at 192 bytes. Verified locally: `AAABBC` encodes to
`3A2B1C`, a single character to `1A`, and a 10000-character run to
`10000A`; alternating input stays one `<count><char>` pair per character.

Bounty: https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e

![make.fun](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)
![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/The30Bigwig/makefun-tiny-rle-ts/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/The30Bigwig/makefun-tiny-rle-ts/reward.svg)

[Tiny RLE: Shortest Node 22 Run-Length Encoder Wins on make.fun](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
