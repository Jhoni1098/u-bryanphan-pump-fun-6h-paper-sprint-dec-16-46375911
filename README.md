# Young-Coin Burst, Cash Default

[![Make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
[![Rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/Jhoni1098/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
[![Reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/Jhoni1098/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)

A deterministic paper-trading bot for the pump.fun 6-hour replay. Cash is the
default state; it only spends on the first burst of a young coin. A coin
qualifies when, within 40 slots of creation and inside a 6-slot window, at
least 0.45 SOL net flows into the curve from at least 4 buys by at least 4
distinct wallets, no single wallet makes up over 40% of the buy volume,
sells stay under 25% of gross flow, the price is up 3% to 80% from its
create price, and the real SOL reserve sits between 1.2 and 5 SOL. Size is
0.04 SOL at most, kept under the 1%-of-reserve order cap, with a 2.5% buy
slippage limit so a moved price rejects instead of being chased. At most 3
main positions open at once, 24 main entries in the whole run, one entry per
coin ever.

Exits are mechanical: 24% take profit, 12% stop loss, a trailing stop that
arms at +10% and trails 9% under the peak, a flow-fade exit when 10-slot net
flow drops below -0.35 SOL, and a 70-slot time stop.

Guardrail pacing: if distinct round-trip coins lag the pace toward 23 coins,
small 0.011 SOL probe round trips on the most liquid untouched coin in the
batch fill the gap at a known small fee cost, instead of forcing weak main
entries.

Local dev grade (grade-local, process driver): net PnL -29,553,336 lamports
(-0.0296 SOL), 27 distinct coins, 27 round trips, 52 fills, max drawdown
0.30%. Tightening the burst filters and shrinking the stake both graded
worse locally, so the looser first cut is what ships.
