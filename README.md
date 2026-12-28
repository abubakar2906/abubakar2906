# Abubakar Yinusa

Software engineer at [Bachs](https://bachs.io). I build production AI agents, MCP servers and payment APIs, with evals that prove they work.

## What I've shipped

- **An agent platform in production.** I built the Python platform behind 6 AI agents at Bachs (support, risk review and the merchant dashboard). It has handled 10,600+ runs, with budgets and a kill switch checked before every model call.
- **A 93% cost cut.** One agent review went from 490,000 tokens to about 32,000. [Here's how](https://abubakar-yinusa.vercel.app/writing/the-490000-token-review/).
- **Bachs' public MCP server.** Merchants can query their payments data from ChatGPT, Claude, Cursor or VS Code. I rebuilt it around evals: 17 tools became 5, tokens per session fell 95%, and answered benchmark questions went from 7 of 15 to 15 of 15. [Docs](https://docs.bachs.io/build/ai/mcp).
- **The official Bachs SDKs (2.0.0)** for JavaScript and Python, with send-once writes that flag an unknown outcome instead of double-charging.

## Public work

- **[Intact](https://intact-bench.vercel.app)** is an open benchmark for AI agents that move money. Its payment tools fail like real ones, and agents are graded on the final ledger, not on what they say. 700 published trials, every transcript public. With no hint, 4 open models paid twice in 81 of 200 runs.
- **[Tend](https://asktend.io)** is a consumer AI assistant you text. I co-founded it and built it in 28 days. Money moves only on the user's own tap.
- **Open source:** merged PRs in [Radius](https://github.com/sandbox-technologies/radius) (YC F25), and a [Windows installer fix](https://github.com/different-ai/openwork/pull/8357) in [OpenWork](https://github.com/different-ai/openwork) (YC).
- **Earlier:** [hooklens](https://github.com/abubakar2906/hooklens), a webhook gateway for payment providers, and [Payment Playground](https://github.com/abubakar2906/payment-playground), a simulated payment flow with a double-entry ledger.

## Writing

- [One review cost 490,000 tokens. Now it costs about 32,000](https://abubakar-yinusa.vercel.app/writing/the-490000-token-review/)
- [What really happens after you click pay](https://abubakar-yinusa.vercel.app/writing/what-happens-after-you-click-pay/)
- [How to accept payments across Africa and settle in USD or NGN](https://bachs.io/blog/how-money-moves-through-bachs) (Bachs blog)
- [More writing](https://abubakar-yinusa.vercel.app/writing/)

## Stack

Python, TypeScript, FastAPI, Node.js, PostgreSQL, Redis, Cloudflare Workers. OpenAI and Anthropic APIs, MCP, agent evals.

## Contact

[abubakar-yinusa.vercel.app](https://abubakar-yinusa.vercel.app) · [LinkedIn](https://linkedin.com/in/abubakar-yinusa-3992472a6) · abubakaryinusa404@gmail.com
