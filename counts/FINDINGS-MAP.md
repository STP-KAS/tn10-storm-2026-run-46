> **Experimental. We are just trying this.** [Disclaimer](../DISCLAIMER.md) · Kaspa Testnet-10 only. tKAS has no value. Counts only. What we observed in this run.

# Findings map, pre-run 46

One desk node. The clock is the controller: BASE 20:52:00Z–20:55:00Z, QUIET 20:55:00Z–21:05:00Z, CONGEST 21:05:00Z–21:11:00Z, EASE 21:11:00Z–21:21:00Z, RETURN 21:21:00Z–21:24:00Z. Run end is 21:24:00Z. The desk node was not restarted. The minute cells are [chain/TEMPLATE.md](chain/TEMPLATE.md). This page is the other three lines, the lane, and where the two clocks disagree.

| Phase | What the logs say |
|---|---|
| BASE | Probe only. Fee estimate 100 / 100 / 100 on the cells. One sample, at 20:52:56Z, has ready count 7 and a size field of 0 |
| QUIET | Families 1–13 included. Twelve families hopped at 2,000. Submit-OK 5,956, rejects 2,366. The mint is off. Guest matches 1–18 confirmed 8 of 8 on the desk. Quotes are 100 and 1,459.46–1,482.16, plus one quote of 160.83 |
| CONGEST | Lane on at 21:05:02Z, 290 coins, 4,382 tKAS, rate 920, fee cap 8,000. Submit-OK 1,376, 0 rejects, fees 3,385.81 tKAS. Pile empty at 21:07:41Z. Two holds, about 21 s and about 19 s. While our class was present the template heavy count stayed 1. Hops submitted 3,330 OK and 1,556 rejects. Mint accepted 15. Guest matches 19–28 confirmed 8 of 8 |
| EASE | Stop at 21:11:00Z for the lane, the families and the mint. Guest matches 29–33 confirmed 8 of 8 at quote 100. The guest stopped at 21:14:05Z. Probe cells are fee 100 and our class 0 |
| RETURN | Guest already stopped. Probe cells are fee 100. Lane end line pending 0 |

## Genesis

Included: families 1 through 13. Thirteen. Dropped: none. The fee split line reads floor 1–12 at 2,000 and family 13 at 100, one builder, desk. The start line reads families 13, rate 1.2. The kit fee table was not edited. This run used its own copy of the family rates.

## Covenant hops

Submit rows 13,208. Submit-OK 9,286. Rejects 3,922. The reason field is already_spent on 1,697 and orphan on 2,225. On the rows that submitted OK, node rate is 2,000 to 2,000.32.

| Phase | Submit-OK | Rejects | already_spent | orphan |
|---|---:|---:|---:|---:|
| QUIET | 5,956 | 2,366 | 889 | 1,477 |
| CONGEST | 3,330 | 1,556 | 808 | 748 |
| EASE | 0 | 0 | 0 | 0 |
| RETURN | 0 | 0 | 0 | 0 |

The 20:55 minute is short because genesis finished at 20:55:09Z: 506 OK and 214 rejects, 720 attempts. Minutes 20:56 through 21:02 attempted 852 times, twelve families in each of those minutes. 21:03 attempted 844. 21:04 attempted 794. Landing in those full quiet minutes is 582 to 627 submit-OK. In congest the attempts were 810, 841, 829, 824, 810 and 772, and landing was 521, 526, 539, 592, 574 and 578. The first three of those minutes are while the lane was still submitting. The last three are after the pile emptied. No family ran away.

| Family | Submit-OK | Rejects |
|---|---:|---:|
| 1 | 812 | 313 |
| 2 | 794 | 330 |
| 3 | 793 | 331 |
| 4 | 786 | 334 |
| 5 | 784 | 332 |
| 6 | 778 | 333 |
| 7 | 768 | 339 |
| 8 | 768 | 335 |
| 9 | 767 | 328 |
| 10 | 753 | 325 |
| 11 | 745 | 312 |
| 12 | 738 | 310 |

Accept rows in the hop log: 9,291, all with an accept time, all source coord, 9,291 distinct ids. By accept time: QUIET 5,955, CONGEST 3,336, EASE 0, RETURN 0. Of the 9,291 accept ids and the 9,286 submit-OK ids, 9,276 are in both logs. 15 accept ids, all congest, have no submit row. 10 submit-OK ids, all congest, have no accept row. Quiet has no accept-only id and no submit-only id, and quiet accepts are 5,955 against quiet submit-OK of 5,956, so one quiet submit-OK id has its accept time in congest. We do not explain the 15 or the 10. Both counts are the logs.

As arithmetic from these lines, twelve families at 1.2 per second is 864 attempts in a full minute. The log's full quiet minutes are 852, then 844, then 794. Quiet submit-OK of 5,450 across the nine minutes 20:56Z through 21:04Z is what the minute rows add to. That is context for this log. It is not a rate finding.

## KCC-20 mint

Family 13. Cap 24. Gap 15,000 ms. Rate 100. Coins on the line at the start: 54. Started 21:05:00Z, beside the lane.

| n | Accept (UTC) | Accept, ms |
|---|---|---:|
| 1 | 21:05:02Z | 2,668 |
| 2 | 21:06:08Z | 50,599 |
| 3 | 21:07:13Z | 50,149 |
| 4 | 21:07:53Z | 25,070 |
| 5 | 21:08:09Z | 507 |
| 6 | 21:08:25Z | 1,536 |
| 7 | 21:08:42Z | 1,533 |
| 8 | 21:08:57Z | 509 |
| 9 | 21:09:13Z | 506 |
| 10 | 21:09:29Z | 1,019 |
| 11 | 21:09:45Z | 1,020 |
| 12 | 21:10:01Z | 1,025 |
| 13 | 21:10:17Z | 1,015 |
| 14 | 21:10:33Z | 1,019 |
| 15 | 21:10:50Z | 1,533 |

End line: accepted 15, tries 15, rejects 0, timeouts 0, fees 0.6169 tKAS, why stop-file. The cap of 24 was not reached. The pile emptied at 21:07:41Z. Accepts 2 and 3 are about 50 s, and both finished while the lane was still submitting. Accept 4 is 25 s and its stamp is after the pile emptied. Accepts 5 through 15 are about 0.5 s to 1.5 s. Node rate on the accept lines is 100 to 100.30.

## Tic-tac-toe

Aimed 80. Played 33. Submit-OK 264. Ids logged 264. Accepted on the desk 264. Gate fails 0. First error empty. Reject texts none. Stopped 21:14:05Z. Every played match confirmed 8 of 8.

The carrier fee is the node's priority estimate, logged per match. The first refill line in the window reads operator 680.88 tKAS and issuer 4 coins, 340 tKAS, sent 0. The last refill line reads operator 608.21 tKAS and issuer 1 coin, 40 tKAS, sent 0, and that line is the stop. The 34 refill lines in the window sent 30 coins, and their fee fields sum to 36.77 tKAS. We do not add the refill fees to the lane fees.

| Match | Confirm (UTC) | Submit-OK | Ids logged | Accepted on desk | Priority quote |
|---|---|---:|---:|---:|---:|
| 1 | 20:55:38Z | 8 | 8 | 8 | 1,459.46 |
| 2 | 20:56:12Z | 8 | 8 | 8 | 1,460.46 |
| 3 | 20:56:45Z | 8 | 8 | 8 | 100 |
| 4 | 20:57:18Z | 8 | 8 | 8 | 1,464.2 |
| 5 | 20:57:51Z | 8 | 8 | 8 | 1,464.56 |
| 6–8 | 20:58:24Z through 20:59:29Z | 8 | 8 | 8 | 100 |
| 9 | 21:00:02Z | 8 | 8 | 8 | 160.83 |
| 10 | 21:00:33Z | 8 | 8 | 8 | 100 |
| 11 | 21:01:06Z | 8 | 8 | 8 | 1,474.66 |
| 12 | 21:01:40Z | 8 | 8 | 8 | 1,477.02 |
| 13 | 21:02:13Z | 8 | 8 | 8 | 100 |
| 14 | 21:02:46Z | 8 | 8 | 8 | 1,479.25 |
| 15 | 21:03:19Z | 8 | 8 | 8 | 1,479.84 |
| 16 | 21:03:53Z | 8 | 8 | 8 | 100 |
| 17 | 21:04:26Z | 8 | 8 | 8 | 1,482.16 |
| 18 | 21:04:59Z | 8 | 8 | 8 | 100 |
| 19 | 21:05:33Z | 8 | 8 | 8 | 1,599.36 |
| 20 | 21:06:04Z | 8 | 8 | 8 | 1,593.43 |
| 21 | 21:06:37Z | 8 | 8 | 8 | 1,366.89 |
| 22 | 21:07:08Z | 8 | 8 | 8 | 1,686.62 |
| 23 | 21:07:41Z | 8 | 8 | 8 | 1,448.96 |
| 24 | 21:08:14Z | 8 | 8 | 8 | 1,578.42 |
| 25–26 | 21:08:47Z through 21:09:20Z | 8 | 8 | 8 | 100 |
| 27 | 21:09:53Z | 8 | 8 | 8 | 1,575.21 |
| 28 | 21:10:26Z | 8 | 8 | 8 | 100 |
| 29–33 | 21:11:01Z through 21:13:04Z | 8 | 8 | 8 | 100 |

Matches 1–18 are quiet. The lane starts at 21:05:02Z. Matches 19–28 are congest, and each confirmed 8 of 8. Seven of those quotes are 1,366.89 to 1,686.62. Matches 25, 26 and 28 logged 100. We do not smooth a 100 quote into the congest band. Matches 29–33 are ease, all at 100, all 8 of 8. Match 29's confirm is 21:11:01Z, one second after the ease stop. Issuer coins on the confirm lines are 4 through match 31, then 3 on match 32, then 2 on match 33. Those two matches still confirmed 8 of 8.

The refill after match 31, at 21:12:06Z, sent 0. The skip line says refuse fee, and the done line says issuer 3 coins and 240 tKAS. The refill after match 32, at 21:12:35Z, sent 0, refuse fee, issuer 2 coins and 140 tKAS. A skip at 21:13:04Z says refuse fee, issuer 1. The refill at 21:14:05Z exited 4, sent 0, issuer 1 coin and 40 tKAS, operator 4 coins and 608.21 tKAS. The guest line then says refill-stop at match 34, matches 33, submit-OK 264, accepted on the desk 264. No source-short line is in the refill log. The return stop for the guest was written at 21:21:00Z. The guest was already stopped.

## Lane, beside those lines

Start 21:05:02Z. Pause at 21:05:53Z on mempool size 2,607 and ready mass 96.2, clear at 21:06:14Z on mempool size 2. Pause at 21:06:55Z on mempool size 2,275 and ready mass 94.56, clear at 21:07:14Z on mempool size 12. Pile empty at 21:07:41Z. End at 21:11:00Z, pending 0. The template detail is the other page. While our class was present, template heavy count stayed 1. The fee cap of 8,000 tKAS did not trip.

## What we do not add up

Lane fees 3,385.81 tKAS. Mint fees 0.6169 tKAS. Refill fees on the 34 in-window lines sum to 36.77 tKAS. Before the window, the funding pass reads join fees 6.32 tKAS and pay fees 1.55 tKAS, and at 20:47:20Z the funding key reads 24,569.80 usable. One issuer top-up before the window reads 0.02 tKAS. That funding figure was not sampled again at the phase boundaries. These are separate lines. We do not publish a sum of them.

One node, one run. We do not read the one-heavy template as a correction of finding 33, or of finding 1. The 484,443 sample is six template transactions and heavy count 1. The heavy count of 1 at 21:18:28Z is our class 0.
