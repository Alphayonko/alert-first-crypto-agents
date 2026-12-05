 # Alert-First Crypto Agents

A beginner-friendly, safety-first guide to building **read-only crypto alert agents** in Python, before ever touching automated trading.

> **Status:** Early work in progress. Chapters are added over time and marked as done only when they are written and tested.

## Why this project exists

Many tutorials for crypto "trading bots" jump straight to code that places real orders. For a beginner, that is the riskiest place to start: a small bug or a misunderstood strategy can lose real money quickly.

This guide takes a different path. It teaches how to build an **alert agent**: a program that watches market data and *notifies you*, but never trades. You learn how agents work, how to read exchange data, and how to test ideas, with no money at risk.

## Who this is for

- Complete beginners to Python or trading automation
- Students curious about AI agents and blockchain markets
- Anyone who wants to understand a bot before trusting it with funds

No prior coding experience is assumed.

## What you will learn

1. What an "agent" is, in plain language
2. How to read public market data from an exchange API
3. How to define simple, explainable alert conditions
4. How to send yourself a notification
5. How to test and review alerts honestly before considering anything more
6. Why automated execution is a separate, much riskier step

## Project structure (planned)

```
alert-first-crypto-agents/
├── README.md        This file
├── docs/            Written guides, one chapter per file
├── examples/        Small, runnable Python examples
└── LICENSE          MIT License
```

## Roadmap

- [ ] Chapter 1: What is an alert agent?
- [ ] Chapter 2: Setting up Python and your first script
- [ ] Chapter 3: Reading public price data
- [ ] Chapter 4: Writing your first alert condition
- [ ] Chapter 5: Sending notifications
- [ ] Chapter 6: Testing and reviewing alerts
- [ ] Chapter 7: Why execution is different (risks and safeguards)

## Safety principles

- Alert-only code. No examples place orders.
- No API keys with trading or withdrawal permissions, ever.
- Keep secrets out of the repository.
- Nothing here is financial advice.

## Disclaimer

This is an educational project. It is not financial advice, and nothing in it guarantees profit. Crypto markets are volatile and you can lose money.

## About the author

I'm a university physics student learning to code in Python and Git. I'm building this project in public as a way to learn properly and to share what I find with other beginners.

## Contributing

Suggestions and corrections are welcome. Open an **Issue** to point out a mistake or propose a topic.

## License

MIT License. See `LICENSE`.

