# MT4 VPS: What It Costs, What Each Plan Actually Runs, and How to Get Your EA Live in an Hour

MetaTrader 4 only places orders while it is running, and it places them from wherever it is running. On the laptop in your living room, every tick and every order confirmation travels the full round trip to your broker's trade server — typically 20 to 200 ms on a home connection, more when your broadband has a bad minute or Windows decides 3 a.m. is a good time to update. Move the same terminal onto a server in the data centre where your broker's matching engine sits, and that trip drops to single-digit milliseconds, while your EA keeps trading through power cuts, router reboots and every hour you're asleep.

That's the whole pitch, and it's honest: an MT4 VPS is not a trading strategy. It removes delay and downtime that were under your control. What happens after your order reaches the broker — fills, requotes, slippage in a thin news-release book — is theirs, and no host can change it. Anyone who tells you a VPS makes your strategy profitable is selling something.

Quick disclosure: I earn a commission if you order through the links in this article. The prices you pay are the same as going direct — I've written this so that the renewal bill in a year doesn't surprise you.

If you've already decided and just want the machine:

👉 [FXVM's VPS plans — pick a size and deploy](https://fxvm.net/?aff=129142)

## FXVM's plans, priced as the site shows them today

FXVM has been in this business for 12+ years, claims 107,000+ customers, and holds a 4.9/5 rating across 4,280 Trustpilot reviews. All plans run Windows Server, include a 7-day money-back guarantee, and come with a $0.99 trial if you'd rather test the box than trust a review score. The site is currently advertising 30% off for life on all VPS plans, so the prices below are the discounted figures shown on the pages, with the regular price next to them.

| Plan | Monthly price | Resources | Rated for | Order |
| --- | --- | --- | --- | --- |
| Virtual Desktop | $10.50 (reg. $15) | 2 vCPU · 3 GB RAM · 10 GB SSD | 1 terminal, one platform only. Locations: London, Amsterdam, Singapore, New York | [Order Virtual Desktop](https://fxvm.net/?aff=129142) |
| Lite VPS | $17.50 (reg. $25) | 2 vCPU · 1.5 GB RAM · 60 GB SSD | 1–2 terminals, any app. 16 locations incl. New York, London, Frankfurt, Singapore, Tokyo, Dubai, Sydney | [Order Lite VPS](https://fxvm.net/?aff=129142) |
| Basic VPS | $24.50 (reg. $35) | 2 vCPU · 2.5 GB RAM · 80 GB SSD | 3–4 terminals, any app | [Order Basic VPS](https://fxvm.net/?aff=129142) |
| Advanced VPS | $35.00 (reg. $50) | 2 vCPU · 4 GB RAM · 90 GB SSD | 4–6 terminals, any app | [Order Advanced VPS](https://fxvm.net/?aff=129142) |

There is also a higher-frequency tier on the site — a single 3.4 GHz+ core with 3 GB RAM and 110 GB SSD, available in New York, London and Tokyo — priced on the plan page itself, since it targets scalpers who care about clock speed more than core count.

Two things to read before you click:

- **The Virtual Desktop is restricted to one trading platform.** It's the cheapest way to run a single MT4 with an EA, but you can't stack a second broker terminal on it. Lite and up have no such restriction.
- **Note the RAM on Lite (1.5 GB) is lower than the Virtual Desktop (3 GB).** Lite trades RAM for storage and full location choice. One terminal with a couple of charts and one EA fits in 1.5 GB; a terminal dragging fifty charts does not. Check your own usage in Task Manager before sizing down.

For everyone else, the decision is almost entirely about how many terminals you keep open, not how clever your strategy is. Rule of thumb: Windows takes about 2 GB before any terminal opens, and each MT4 terminal with charts and an EA loaded wants roughly 300 MB to 1 GB depending on chart count and indicators. One account with one or two EAs: Virtual Desktop or Lite. Two to four accounts, or a trade copier: Basic. Signal provider or multi-account desk: Advanced, or FXVM's dedicated servers above that.

One sizing warning people learn the hard way: the MT4 Strategy Tester runs a backtest on a single thread. Extra vCPUs don't make one test faster — they let you run several tests or terminals side by side. If you're optimising heavily, MetaTrader 5 uses every core and is the better tool; MT4 and MT5 run happily on the same VPS, and you count them together when picking a size.

## From order to a running EA

The whole thing takes 15–30 minutes the first time.

1. **Order and wait for the email.** It contains your server IP, username and password. Keep it.
2. **Connect with Remote Desktop.** Windows has the client built in ("Remote Desktop Connection"); Mac and phones have free Microsoft RDP apps. Paste in the IP and credentials.
3. **Download MT4 from your broker, not from MetaQuotes.** MetaQuotes no longer hands out MT4 from its own site, and the broker-branded installer is the one carrying your broker's server list. Open the broker's website in the server's browser, download, install, log in with your trading account and password, and pick the server name from your broker's welcome email. The VPS's time zone doesn't matter here — MT4 shows your broker's server time regardless.
4. **Attach the EA.** Drag it from Navigator onto the chart, tick "Allow DLL imports" if it needs it, confirm the smiley face, and make sure the AutoTrading button on the toolbar is green.
5. **Minimise — don't sign out.** Closing the Remote Desktop window is fine; the terminal keeps running. Signing out can close it. Wait five minutes, log back in, and check the Experts tab for errors. Put an MT4 shortcut in the Startup folder (Win+R, type `shell:startup`) so it relaunches itself after any reboot or Windows update — a silent 3 a.m. restart is the most common way an EA quietly stops trading until Monday.

Running several accounts? Install one copy of the terminal per account, each into its own folder (the installer's first screen lets you change it, e.g. `C:\MT4-Account2`), so each keeps its own charts, settings and logs.

## What FXVM does well, and where to read the fine print

The uptime claim needs one honest translation. The headline says 100% uptime guarantee with an asterisk; the actual commitment is that if your service isn't up at least 99.99% of the time, FXVM compensates you under its SLA. That's a real, enforceable promise, and it's the practical difference from running MT4 on your own PC — but it's a compensation SLA, not a magic number.

Location choice matters more than anything else on the spec sheet. Lite and up cover sixteen data centres — New York, Washington DC, Chicago, Miami, London, Manchester, Amsterdam, Frankfurt, Zurich, Paris-side coverage via Amsterdam, Singapore, Tokyo, Mumbai, Hong Kong, Dubai and Seoul — so pick the one closest to your broker's trade server, not closest to you. FXVM claims under-5-millisecond execution from its locations; the broker's own documentation or login window usually tells you where its server sits, and if it doesn't, ask them before you choose a region.

The 7-day money-back window is shorter than several competitors offer. It's enough to test your EA, ping your broker and confirm the latency, but not enough for a long evaluation — factor that in, and use the $0.99 trial if you want a low-stakes look first. On renewal pricing, FXVM's current promotion is advertised as 30% off for life, which is unusual; most discount-heavy hosts quietly reset you to the full price at renewal. That said, review history on Myfxbook includes some complaints about FXVM's pricing being higher than it used to be — the majority of recent reviews are strong on reliability and support response times, but it's worth knowing both exist.

## When a different host is the better answer

I'd rather tell you this than have you find out after a renewal bill:

- **If you pay in crypto and want no account or ID check**, BitVPS sells Windows VPS plans from $15/month in the New York area and France, accepts Bitcoin, Monero, USDT and cards, and includes no Windows licence — you activate with your own key, and prepaid servers are not refundable once provisioned.
- **If you want the absolute cheapest entry with high-availability infrastructure**, MassiveGRID runs MT4 VPS from $2.87/month on a Proxmox HA cluster with a 100% uptime SLA, Windows included, and a 15-day refund — hard to beat on price per gigabyte of RAM.
- **If you want published, broker-by-broker latency proof rather than a marketing number**, MarginVPS publishes measured round-trips — 1.00 ms to IC Markets in New York, 1.00 ms to FBS and AvaTrade in London, from $16.67/month with a 14-day refund.
- **If a long refund window matters most**, BearHost gives 30 days from $9.49/month with Windows Server included and the same price on renewal.

None of those carry my commission, so take them at face value: if one of those constraints is your top priority, that host is the right answer.

## Frequently asked

**Do brokers still support MT4?** Yes — it remains the most widely supported retail platform, largely because it runs the largest library of legacy Expert Advisors ever built for one terminal. MT5 is the successor and uses cores better for backtesting, but nothing suggests MT4 support is disappearing soon.

**Is an MT5 VPS different?** No. Both are Windows programs that run on the same VPS, side by side, each installed in its own folder. Count all terminals together when sizing.

**Why not my broker's free VPS?** Free VPS offers usually come with conditions — a minimum deposit or a minimum monthly trading volume — and are often a small shared instance in one fixed location, sometimes limited to one account. The moment your volume dips, you can lose the server mid-strategy. A paid plan costs a few dollars a month and doesn't evaporate.

**Can I trade from a Mac or phone?** Yes. The terminal runs on the server, so a Mac user gets the full Windows MT4 over Remote Desktop, and the MT4 mobile app lets you watch the account while the EAs on the server do the work.

## The short version

One terminal, one EA, lowest possible cost: FXVM's Virtual Desktop at $10.50/month. Two to four accounts or a copier: Basic at $24.50. A desk running four to six terminals: Advanced at $35. All include Windows Server, a 7-day refund, a $0.99 trial, and — if the discount holds as advertised — that price at renewal too.

👉 [Compare FXVM's plans and deploy your MT4 VPS](https://fxvm.net/?aff=129142)

Set it up once, minimise the window, and let the EA trade the hours you're not watching.
