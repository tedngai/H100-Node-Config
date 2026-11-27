# DeepSeek-V4.1-Flash-1017: DFly2 and DSpark on H200

**2026-11-27.** This is a cross-node reference from the eight-H200 server.
The earlier H100 DeepSeek work was a
[feasibility check](PRODUCTION_RECIPE.md#2026-10-18-service-stop-approved).

The H200 pilot used the same DeepSeek-V4.1-Flash-1017 target checkpoint as
the deployed baseline, with TP8/EP8, 409,600 context, 16 maximum active
requests, HiCache and block size six. It used
[AngelSlim's DFly2-B6 drafter](https://huggingface.co/AngelSlim/DS-V4.1-Flash-DFly2-B6)
and the serving implementation from
[SGLang PR #53538](https://github.com/sgl-project/sglang/pull/53538)
at `82308b9d9e1685aa9404272cc499c4c195610913`.

| Short coding workload | DFly2 pilot, Nov 27 | Live DSpark, Nov 27 | DSpark phase 2b, Oct 19 |
| --- | ---: | ---: | ---: |
| One request | 240.7 tok/s | 184.0 tok/s | 181.1 tok/s |
| Four concurrent | 621.1 tok/s | 393.6 tok/s | 414.0 tok/s |
| Sixteen concurrent | 1,749.3 tok/s | — | 643.4 tok/s |

Rates are aggregate, measured at the client, with two rounds of short
greedy coding prompts and a 1,024-output-token cap. The DFly2 pilot observed
16 active requests, up to 15 transiently waiting, zero retractions and zero
request failures. The November DSpark reference used the older production
build; its c16 result comes separately from October. The same-image DSpark
control was stopped during startup to make way for the requested DFly2
promotion. The comparison does not isolate the algorithm from engine changes.

| DFly2 correctness and long-context check | Result |
| --- | --- |
| Chat, separated reasoning, and tool-call round trip | Passed |
| Sampled two-turn coding task with SQLite output fixture | Passed, 14.11 s |
| Four independent ~64K prompts | All recalled; warmed forced-output replay 769.6 aggregate tok/s with 63,744 tokens cached per request |
| One cold ~400K prompt | All three codes recalled; 399,973 new input tokens, zero cache hits, 13.85 s TTFT |

First startup took 19 min 17 s with a cold compilation cache. The local pilot
does not establish sustained traffic behavior, host-cache restoration, or
broad coding quality. The operator selected this DFly2 configuration for the
H200 production endpoint.

- [November measurements](../evidence/dsv41-h200-dfly2-dspark-reference-20261127.json)
- [October DSpark decode results on H200](https://github.com/tedngai/H200-Node-Config/blob/baedb5a8a4fb07423fa1860bf6ad5b23ac1a23f4/docs/DECODE_PROFILE.md)
- [October DSpark raw result summary](https://github.com/tedngai/H200-Node-Config/blob/baedb5a8a4fb07423fa1860bf6ad5b23ac1a23f4/evidence/phase2b-summary-20261019T020600Z.json)
