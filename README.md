# I gave three AIs €100 to invest

Can an AI write a trading strategy that beats simply buying and holding? I let three of them try, with pretend money: Claude, ChatGPT, and Qwen4, a free AI that runs on my own PC.

> **Status, December 2026:** part 1 is finished. Part 2 runs live from 4 January 2027, with a first check-in after six months.

**This is a simulation.** No broker, no real money, and no investment advice.

## Part 1: ChatGPT won, but look closer

Each AI got the same message, the same practice prices (2000 to 2025) and three hours without internet. A computer then drew three markets they hadn't practised on: US finance, US telecoms and Europe. Every strategy started with €100 in each market in January 2020 and played until 30 October 2026.

| €100 became, on average | |
|---|---:|
| **ChatGPT** | **€204.56** |
| Buying and holding | €156.85 |
| Claude | €131.25 |
| Qwen4 | €122.48 |

ChatGPT's whole lead came from one event. It was out of all three markets for about 12 trading days during the crash of March 2020. Without that one sale it would have ended at €150.77, below buying and holding. And although the markets were new to the AIs, their practice prices included the same crash.

So one good result isn't proof of skill. That is why there is a part 2.

## Part 2: prices nobody knows yet

The strategies are locked, and from 4 January 2027 they trade on each new day's prices.

- **Two leagues.** In one, a strategy can hold as long as it likes. In the other, every trade closes by itself after 20 trading days.
- **Three amounts:** €100, €500 and €1,000. Every trade costs €1 to buy and €1 to sell, which hurts a small account much more.
- **Ten stock markets,** numbered and shuffled, so a strategy can't pick one by name.
- **Simple opponents:** holding all ten markets, holding only the US market, and 10,000 random traders.

There is no overall winner. Each league and amount has its own table.

## How it works

```mermaid
flowchart TD
    A[Same message and<br>practice prices] --> B[Each AI writes<br>its strategies alone]
    B --> C[Test on 2026 and<br>one chance to change]
    C --> D[Lock: a fingerprint<br>of every file]
    D --> E[Every day:<br>fetch new prices]
    E --> F[Replay from day one.<br>Must match every saved day]
    F --> G[Save balances and<br>the orders for the next close]
```

## How I keep it fair

- **No looking ahead.** A strategy sees prices only up to today. It decides after the market closes and trades at the next close.
- **No quiet changes.** Strategies, scoring code and saved days all have fingerprints. If one of them changes, the program stops.
- **Luck is measured.** A strategy passes only if it beats at least 95% of the random traders. With 18 accounts, about one could still pass by luck.
- **The contestants worked alone.** Claude helped me build this contest, but the Claude that competed was a separate session. Every contestant got its own new session and folder, without internet or memory of other chats. None of them could see how the contest was planned, or what the others were writing. The logs of all 12 runs show that nobody read anything outside their own folder. The few attempts to look elsewhere were blocked.
- **The code was checked separately.** Other ChatGPT sessions, which didn't compete, reviewed the scoring and the live program. They found real mistakes, which were fixed, but no sign that the code favours one contestant.
- **No AI decides who wins.** The builder, the reviewer and two of the contestants come from the same two AI families, so only fixed code does the scoring.

### Proof that the start was locked

This is the SHA-256 fingerprint of the start file, made on 27 December 2026. The start file holds the fingerprints of all strategies, the scoring code and the live code. When the files are published, anyone can check that they still match.

    847188544c6ca248093a27fa63bdef0486dd7e341ef59e60bb869e06394b8159

## Who did what

I came up with the contest, chose the opponents, the leagues and the amounts, and approved every rule and message. AI wrote the code: mostly Claude, with ChatGPT as reviewer. The strategies are the work of the three contestants, in their own separate sessions.

Built with Python and its standard library, on Windows.

## What this can't show

- The AIs may already know some past prices. Only part 2 uses prices they can't know.
- Six months is a progress report, not proof.
- A good result, past or live, doesn't show future profit.

## What's next

The code and the strategies are private while the contest runs. Live results will follow if the price provider allows it.

Part 1 used the free daily data of the [Kenneth R. French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html).
