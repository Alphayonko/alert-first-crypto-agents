# Chapter 1: What Is an Alert Agent?

## The short version

An **alert agent** is a small program that repeatedly checks something, decides whether it matters, and tells you if it does. It does not act on your behalf. It only informs you.

## What makes something an "agent"?

An agent follows a simple loop:

1. **Observe**: look at some data (for example, the latest price of a coin).
2. **Decide**: compare it against a rule you wrote (for example, "has the price dropped below a level I chose?").
3. **Act**: do something as a result.

In this project, the "act" step is always the same and always safe: **send you a message**. The agent never buys, sells, or moves funds.

## A real-world comparison

Think of a smoke detector. It watches the air (observe), checks for smoke (decide), and sounds an alarm (act). It does not call the fire brigade or spray water by itself. You remain in charge. An alert agent works the same way.

## Alert agent vs. trading bot

| | Alert agent | Trading bot |
|---|---|---|
| Watches market data | Yes | Yes |
| Applies rules | Yes | Yes |
| Places orders | **No** | Yes |
| Needs account permissions | **No** (public data only) | Yes |
| Worst-case mistake | A wrong or missing notification | Real money lost |

## Why start with alerts?

- **Low risk.** A bug costs you a bad notification, not your savings.
- **You learn the rules first.** If an alert fires at the wrong times, you find out before any money is involved.
- **You stay in control.** You decide what to do with each alert.

## Key terms

- **API**: a way for programs to request data from a service, such as an exchange.
- **Public data**: information anyone can read without logging in, such as prices.
- **Condition**: a rule your agent checks, such as "price is below X."
- **Notification**: the message your agent sends you.

## My notes

*(Write 3 to 5 sentences here in your own words: what did you already know about bots before this, and what surprised you or is still unclear?)*

## Next chapter

Chapter 2: Setting up Python and your first script.
