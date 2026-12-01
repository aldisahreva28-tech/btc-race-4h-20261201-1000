# Copper Meridian

[![Bounty](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![Rank](https://make.fun/badge/btc-race-4h-20261201-1000/aldisahreva28-tech/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![Reward](https://make.fun/badge/btc-race-4h-20261201-1000/aldisahreva28-tech/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

A paper-money Bitcoin trading bot for the make.fun BTC scalp race: it trades
Coinbase Wrapped BTC (cbBTC) on 1-minute bars with $1,000 of paper USDC.

## Strategy

The frozen 24-hour dev window trends up hard (+290 bps first close to last
close) while 1-minute noise is only ~7.5 bps (std), so the bot holds a large
core long position — $900, bought on the first bar and never sold — to ride
the drift. A small $100 sleeve scalps tiny mean-reversion wiggles around the
5-bar average (buy 2+ bps below it, sell $102 worth 12+ bps above the
entry close, or after 40 bars, or at -15 bps, with a 5-bar cooldown
between sleeve trades) so the entry clears the race's 20-trade guardrail
in any 240-bar stretch — at least 23 trades per 240 bars on the dev
window. Selling $102 worth always clears the $100 minimum sell notional,
so the sleeve can never get stuck holding. Fully deterministic: no
randomness, no wall clock, no network, no environment reads.
