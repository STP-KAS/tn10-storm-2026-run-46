> **Experimental. We are just trying this.** [Disclaimer](../DISCLAIMER.md) · Kaspa Testnet-10 only. Written before any submit.

# Plan

Pre-run 45 put tic-tac-toe, covenant hops at 200, and one mint beside the heavy lane at 920. Eight families hopped. Four never started. The mint finished in quiet, on its cap, before the lane. Hops at 200 kept attempting once the lane was on and rarely landed. Five matches still confirmed 8 of 8 at a priority quote around 1,505 to 1,560. The lane's fee cap stopped new submits, and the end line said pending 56. This run does not repeat that package.

The question is the same competition, with the three gaps from that log closed in one window. Hops are priced at 2,000 sompi per gram, above the lane. The mint starts when the lane starts. Tic-tac-toe keeps playing after the lane and the families stop, so matches are logged while the priority quote is high and while it falls.

The guest binary still prices each carrier at the node's priority fee estimate. No recompile. Each match logs the quote.

## Setup, after this page is on origin, before the window

A read at 20:25:55Z, on the same desk node, after pre-run 45:

- The funding key usable value was 19,564.87 tKAS, with 96 coins at or above 15 tKAS. That is above the 18,000 line.
- Four family keys hold about 20.00 tKAS each, in four coins, largest about 5.07 to 5.15. None has a coin at or above 15 tKAS. Each is joined into one coin. The kit's genesis test is one coin of at least 15 tKAS. These four failed that test in pre-run 45 and were dropped.
- Eight family keys hold about 9.97 tKAS each and have no coin at or above 15 tKAS. Joining cannot make 15 out of 10. Each receives one coin of 20 tKAS from the second reserve after that reserve's small coins are joined. The funding key is not the source of these coins.
- The mint purse holds 22 coins at or above 15 tKAS and 798.55 tKAS in all. It is not topped up. The mint family's genesis key is one of the eight keys above, and it does get the 20 tKAS coin.
- The guest issuer held 3 coins and 240.00 tKAS. The operator held 4 coins and 680.88 tKAS. The guest reserve usable value was 1,702.26 tKAS, and its largest coin was 11.74. Before the window the issuer is brought to 4 coins. After the second reserve is joined, 1,000 tKAS moves onto the guest reserve in coins of 100 tKAS, so refills during the window have a source. The issuer stays at 2 to 4 coins.
- The second reserve usable value was 800.00 tKAS, which is the floor this series has kept, and the key held 8,076.89 tKAS across 2,841 coins. Coins under 10 tKAS on that key are joined into coins of 40 tKAS. The usable floor of 800 stays. From what the join frees, the plan moves 1,000 tKAS to the guest reserve, about 160 tKAS to the eight short family keys, and the rest that can move onto the funding key, up to a funding-key usable of 30,000. The heavy pile is not filled from this reserve.
- The heavy pile held 1,308 coins, 6,577.98 tKAS in all, usable 3,572.69, and 88 coins at or above 15 tKAS. Pre-run 45's lane spent 8,001.53 tKAS of fees in about six minutes from a larger pile. This pile does not cover that. The lane's fee cap stays 8,000 tKAS. If the pile or the cap stops the lane early, the guest phase after it still runs. We log which guard fired.

None of that is the question. It is so genesis is not four families short, and so the guest line has coins.

The window is not armed if, after that setup, any hopping family still has no coin at or above 15 tKAS, or the funding key usable value is under 18,000, or the issuer has fewer than 2 coins. A short pile does not block the arm. The lane cap is the guard.

## Window

One controller. One desk node. The node is not restarted.

| Phase | Clock | What is on |
|---|---|---|
| BASE | 3 min | Probe only |
| QUIET | 10 min | Twelve covenant families at 2,000 sompi per gram, schedule rate 1.2. Tic-tac-toe matches, one at a time, match cap 80. No mint. No lane |
| CONGEST | 6 min | The families and the guest stay. The mint starts: one at a time, rate 100, accept cap 24, gap 15 seconds. The heavy lane comes on: one hundred chains, no ready cap, rate 920, fee cap 8,000 tKAS, moved cap 10,000, pile floor 200. The pause at 90,000 mempool entries or 80 blocks of ready mass stays |
| EASE | 10 min | Lane off. Families off. Mint off. The guest stays on, so matches are logged while the priority quote falls |
| RETURN | 3 min | All off |

Launch paths are new: `launch::storm-2026-10-30-p46-f1` through `f12`, and `launch::storm-2026-10-30-p46-kcc1`. Pre-run 45's paths are not reused. The fee of 2,000 lives in this run's own fee table. The kit fee table is not edited.

The guest stops on its own stop file at RETURN, or at match 80. A match that fails the gate twice stops the guest line, and the rest of the window still counts. The mint stops at 24 accepts or at the end of CONGEST. The lane stops on its fee cap, its moved cap, its pile floor, or the end of CONGEST, whichever the log says.

Disk abort under 150 GB free. A read under 160 GB does not start the window.

The count is the desk node's. The table is filled from the probe, the hop log, the mint log, the guest match log, and the lane log. A findings map in this repo, written at the close, says what landed in each phase.

While the lane is on, it slows other users' low-fee transactions on our node.
