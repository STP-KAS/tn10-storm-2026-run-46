> **Experimental. We are just trying this.** [Disclaimer](../../DISCLAIMER.md) · Kaspa Testnet-10 only. tKAS has no value. Counts only.

# Template, pre-run 46

The desk probe, every 20 s, on our own desk node. A minute with three samples takes the middle sample in time order. That is the cell. A minute with two samples is not given a middle. A minute with one sample is that sample, and it is not a middle. Template storage mass is the mass the template's transactions carry. "Under 400k" is how many of those samples had template storage mass under 400,000. The lane log is a different clock: its pending count is the lane's own in-flight count on that minute line. "Our heavy" is the probe's class for ids this lane had already written, at fee rate 920.

The probe starts at 20:50:53Z. BASE on the clock is 20:52–20:55Z. QUIET is 20:55–21:05Z: twelve families at 2,000 sompi per gram, the guest on, the mint off, the lane off. CONGEST is 21:05–21:11Z: the lane on, one hundred chains, no ready cap, rate 920, fee cap 8,000 tKAS, and the mint on. The lane's pause tripped at 21:05:53Z and cleared at 21:06:14Z, then tripped at 21:06:55Z and cleared at 21:07:14Z. The pile emptied at 21:07:41Z. The fee cap did not trip. EASE on the clock is 21:11–21:21Z. RETURN is 21:21–21:24Z. Run end is 21:24:00Z. The phase map for the guest, the hops and the mint is [../FINDINGS-MAP.md](../FINDINGS-MAP.md).

| Minute (UTC) | Step | Samples | Mempool | Ready count | Ready mass, blocks of 500k | Template txs | Template storage mass | Samples under 400k | Fee estimate priority / normal / low | Our heavy in mempool | Lane pending | Lane submit-OK |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|---:|
| 2026-11-14T20:50 | start | 1 | 0 | 0 | 0 | 0 | 0 | 1 of 1 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T20:51 | pre | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T20:52 | BASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T20:53 | BASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T20:54 | BASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T20:55 | QUIET | 2 | 0 | 0 | 0 | 0 | 0 | 2 of 2 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T20:56 | QUIET | 3 | 12 | 12 | 1.02 | 11 | 468,196 | 1 of 3 | 1,461.04 / 196.69 / 115.38 | 0 | 0 | 0 |
| 2026-11-14T20:57 | QUIET | 3 | 1 | 1 | 0.08 | 1 | 42,213 | 1 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T20:58 | QUIET | 3 | 11 | 11 | 0.93 | 11 | 463,705 | 1 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T20:59 | QUIET | 3 | 1 | 10 | 1.16 | 9 | 335,989 | 1 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T21:00 | QUIET | 3 | 1 | 1 | 0.08 | 1 | 40,720 | 1 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T21:01 | QUIET | 3 | 9 | 9 | 0.76 | 9 | 378,302 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T21:02 | QUIET | 3 | 1 | 1 | 0.08 | 1 | 39,900 | 2 of 3 | 1,479.25 / 196.72 / 115.38 | 0 | 0 | 0 |
| 2026-11-14T21:03 | QUIET | 3 | 12 | 12 | 1.05 | 11 | 479,043 | 0 of 3 | 1,480.59 / 196.72 / 115.38 | 0 | 0 | 0 |
| 2026-11-14T21:04 | QUIET | 3 | 12 | 12 | 1.05 | 11 | 479,354 | 0 of 3 | 1,483.26 / 196.73 / 115.38 | 0 | 0 | 0 |
| 2026-11-14T21:05 | CONGEST | 3 | 1,458 | 1,458 | 74.15 | 2 | 266,752 | 1 of 3 | 1,388.36 / 196.55 / 115.37 | 93 | 29 | 573 |
| 2026-11-14T21:06 | CONGEST | 3 | 1,118 | 1,168 | 68.89 | 6 | 483,375 | 0 of 3 | 1,698.29 / 198.86 / 115.40 | 91 | 51 | 470 |
| 2026-11-14T21:07 | CONGEST | 3 | 927 | 932 | 69.48 | 7 | 484,230 | 1 of 3 | 1,904.42 / 222.84 / 115.42 | 99 | 0 | 333 |
| 2026-11-14T21:08 | CONGEST | 3 | 0 | 11 | 0.94 | 11 | 472,267 | 0 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T21:09 | CONGEST | 3 | 12 | 12 | 1.03 | 11 | 471,231 | 2 of 3 | 1,575.36 / 196.87 / 115.39 | 0 | 0 | 0 |
| 2026-11-14T21:10 | CONGEST | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | — | — |
| 2026-11-14T21:11 | EASE | 2 | 0 | 0 | 0 | 0 | 0 | 2 of 2 | 100 / 100 / 100 | 0 | — | — |
| 2026-11-14T21:12 | EASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | — | — |
| 2026-11-14T21:13 | EASE | 3 | 8 | 8 | 0.17 | 8 | 56 | 3 of 3 | 100 / 100 / 100 | 0 | — | — |
| 2026-11-14T21:14 | EASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | — | — |
| 2026-11-14T21:15 | EASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | — | — |
| 2026-11-14T21:16 | EASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | — | — |
| 2026-11-14T21:17 | EASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | — | — |
| 2026-11-14T21:18 | EASE | 3 | 1 | 1 | 0.24 | 1 | 121,044 | 3 of 3 | 100 / 100 / 100 | 0 | — | — |
| 2026-11-14T21:19 | EASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | — | — |
| 2026-11-14T21:20 | EASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | — | — |
| 2026-11-14T21:21 | RETURN | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | — | — |
| 2026-11-14T21:22 | RETURN | 3 | 2 | 2 | 0.15 | 2 | 70,736 | 3 of 3 | 100 / 100 / 100 | 0 | — | — |
| 2026-11-14T21:23 | RETURN | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | — | — |

20:50 has one sample, at 20:50:53Z. It is empty, fee estimate 100 / 100 / 100. It is not a middle.

20:51's cell is empty. The lane submitted 0.

20:52, 20:53 and 20:54 cells are empty, fee estimate 100 / 100 / 100. The sample at 20:52:56Z has a size field of 0, a ready count of 7, ready mass 0.03 blocks, 7 template transactions, storage mass 0, heavy count 0, fee estimate 100. The 101–149 band in that sample holds 7, and all 7 are ready. The cell hides it. That is the only BASE sample we took whose ready count is above 0.

20:55 has two samples, 20:55:19Z and 20:55:40Z. Both are empty, fee estimate 100 / 100 / 100, and the lane submitted 0. They agree, so the row is both of them. It is not a middle of three. Genesis finished at 20:55:09Z, before either sample.

The 20:56 cell is the first quiet fee bump: priority 1,461.04, mempool size 12, template storage mass 468,196, heavy count 0, our class 0. The lane is still off. The sample at 20:56:00Z is fee 100, template storage mass 82,978. The sample at 20:56:41Z is priority 1,461.54 and template storage mass 469,376. Two of the three samples are at or above 400,000, which is why the column says 1 of 3.

The 20:59 cell has a size field of 1 and a ready count of 10, template storage mass 335,989, heavy count 0, fee estimate 100. The sample at 20:59:04Z has a size field of 0, a ready count of 11, and template storage mass 461,146. We report the size field and the ready count as the probe wrote them.

21:03 and 21:04 have no sample under 400,000. Both cells are eleven template transactions, storage mass 479,043 and 479,354, heavy count 0, priority 1,480.59 and 1,483.26. The lane is still off. The sample at 21:03:09Z is priority 293.37, ready count 18, template storage mass 471,732. The sample at 21:03:50Z is priority 1,497.66. The cell hides the 293.37.

The 21:05 cell is the first full congest minute: mempool size 1,458, ready count 1,458, ready mass 74.15 blocks, two template transactions, storage mass 266,752, heavy count 1, our heavy class 93, all ready, priority fee 1,388.36. The sample before it, at 21:05:12Z, has mempool size 370, ready mass 51.32, six template transactions, storage mass 484,443, heavy count 1, our class 86, priority fee 1,759.86. The sample at 21:05:53Z is the pause: mempool size 2,607, ready count 2,607, ready mass 96.2 blocks, seven template transactions, storage mass 483,362, heavy count 1, our class 93, priority fee 1,826.08. The lane wrote its hold at that same second. The 573 submits belong to the minute. The lane line says pending 29 and held 1. The cell hides the two samples over 400,000. The 266,752 sample is the one under 400,000.

The 21:06 cell is not the pause and not the clear. The middle sample, at 21:06:34Z, has mempool size 1,118, ready count 1,168, ready mass 68.89, six template transactions, storage mass 483,375, heavy count 1, our class 91, priority fee 1,698.29. The sample at 21:06:13Z is the clear: mempool size 2, ready count 12, ready mass 1.04, eleven template transactions, storage mass 477,996, heavy count 0, our class 0, priority fee 1,524.40. The lane wrote its hold clear at 21:06:14Z. The sample at 21:06:54Z is the second pause: mempool size 2,275, ready count 2,290, ready mass 94.56, six template transactions, storage mass 482,062, heavy count 1, our class 100, priority fee 1,919.46. The lane wrote its hold at 21:06:55Z. None of the three samples is under 400,000. The 470 submits belong to the minute. The lane line says pending 51 and held 1.

The 21:07 cell is our class still present, and it is the highest template storage mass while our class was present: 484,230, seven template transactions, heavy count 1, our class 99, mempool size 927, ready count 932, ready mass 69.48, priority fee 1,904.42. The sample at 21:07:14Z is the second clear: mempool size 12, ready count 12, ready mass 1.04, eleven template transactions, storage mass 475,706, heavy count 0, our class 0, priority fee 1,553.02. The lane wrote its clear at that same second. The sample at 21:07:55Z is after the pile emptied at 21:07:41Z: mempool size 714, ready count 757, ready mass 15.35, 63 template transactions, storage mass 0, heavy count 0, our class 0, priority fee 343.89. The 333 submits belong to the minute. The lane line says pending 0, held 0, stopped pile-empty.

Across the six samples from 21:05:12Z through 21:07:34Z while our heavy class was present, template storage mass runs from 266,752 to 484,443. The template's heavy count is 1 in each. No sample in the run has a template heavy count above 1. Four of the six are over 400,000, and those four have 6 or 7 template transactions. The extra transactions are not a second heavy of this shape. The 484,443 sample, at 21:05:12Z, is heavy count 1 and six template transactions. Our heavy class in those six samples is 86 to 100 transactions, all ready, fee rate 920 on the class. The probe did see exactly 100, at 21:06:54Z. The same six samples hold 264 to 2,465 other transactions in the 101–149 fee band, and in each of them the band's ready count matches its count. Mempool size in those samples is 370 to 2,607. Ready mass runs from 51.32 to 96.2 blocks. The two samples over 80 are 96.2 at 21:05:53Z and 94.56 at 21:06:54Z. The priority fee estimate on those six samples is 1,388.36 to 1,919.46. In some samples the ready count is above the mempool size field: 1,168 and 1,118 at 21:06:34Z, 2,290 and 2,275 at 21:06:54Z, 932 and 927 at 21:07:34Z. We report both as the probe wrote them. Sixteen samples in the whole run have a ready count above the size field. We do not add a cause.

The 21:08 cell is a trap if it is read alone. It is still congest on the clock, and the lane has already stopped. The middle sample, at 21:08:36Z, has a size field of 0, a ready count of 11, ready mass 0.94, eleven template transactions, storage mass 472,267, heavy count 0, our class 0, fee estimate 100. The sample at 21:08:15Z has priority 1,589.06 and template storage mass 476,851. The sample at 21:08:56Z has priority 1,574.02 and template storage mass 473,320. None of the three is under 400,000. The lane line says pending 0 and submit-OK 0.

The 21:09 cell is priority 1,575.36, template storage mass 471,231, heavy count 0, our class 0. The samples at 21:09:17Z and 21:09:58Z are fee 100. The lane line says pending 0 and submit-OK 0. 21:10's cell is empty, fee 100. The lane has no minute line in 21:10.

21:11 has two samples, 21:11:19Z and 21:11:40Z. Both are empty, fee estimate 100 / 100 / 100. They agree, so the row is both of them. It is not a middle of three. The lane's end line is 21:11:00Z. There is no lane minute line for 21:11.

The 21:18 cell has template heavy count 1, storage mass 121,044, our class 0, fee estimate 100, mempool size 1. The other two samples of that minute are empty. This heavy transaction is not our lane. The lane had stopped at 21:07:41Z.

The lane's own minute lines say pending 29, 51 and 0, and submit-OK 573, 470 and 333. The 21:08 and 21:09 lines say pending 0 and submit-OK 0, stopped pile-empty. One hundred chains were available and the ready cap was off. Pending on these lines did not reach 100. The three submitting lines sum to 1,376. The end line is 1,376. There is no unflushed partial.

The lane's end line at 21:11:00Z: 1,376 submit-OK, 0 rejects, 0 lost, fees 3,385.81 tKAS, parked 51.60 tKAS, 290 coins taken, pending 0, stopped pile-empty. Node rate on the lane's own lines was 919.85–920. Storage mass on the calibration line is 266,666 for the SDK figure and for the node figure. The second lane submitted 0. The fee cap of 8,000 tKAS did not trip. The moved cap of 10,000 tKAS did not trip. The 21:07 line reads moved 3,437.41 tKAS, which is the fee plus the parked amount. The pile floor of 200 did not trip. The start line is 290 coins and 4,382 tKAS. The guard that stopped new submits is pile-empty, at 21:07:41Z.

BASE fee estimate stayed at 100 / 100 / 100 on the cells. The 20:52:56Z sample is the ready count of 7 above.

EASE on the probe cells is a fee estimate of 100 / 100 / 100 and our heavy class 0. RETURN is the same, except the 21:22 cell, which is mempool size 2, two template transactions, storage mass 70,736, heavy count 0, fee 100. The lane end line says pending 0. The probe samples after the stop do not show a lane pending count. We report both clocks.
