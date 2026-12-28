# PentAiGen

**A team of AI agents for your money.**

Most people manage their money across separate apps for banking, investing, tax and budgeting. None of those apps talk to each other. PentAiGen is a concept for one place where specialised agents share the same picture of your finances and advise you together.

[**Watch the demo**](https://www.youtube.com/watch?v=ojxOviKnjP4) · [**Open the site**](https://magudeshhmw.github.io/PentAiGen/)

<a href="https://magudeshhmw.github.io/PentAiGen/"><img src="docs/site.png" width="100%" alt="The PentAiGen site"></a>

> **Status: prototype.** The demo video shows a working agent, built with Google's Agent Development Kit, answering questions about tax, credit score and duplicate transactions. This repo holds the project site. The full team of agents below is the design it is growing into.

## Meet the agents

| Agent | What it does | Ask it |
| :-- | :-- | :-- |
| **Wealth Strategist** | Builds long-term plans around your goals | "How much will I have at retirement if I save ₹15,000 a month?" |
| **Tax Optimizer** | Looks for tax savings in your income and spending | "Suggest tax-saving investments for my income bracket." |
| **Portfolio Manager** | Watches your holdings against the market | "Which of my investments are behind their benchmark?" |
| **Simulation Engine** | Shows the effect of a big decision before you make it | "What if I buy a ₹50 lakh home?" |
| **Behavioral Coach** | Nudges you towards better habits, without judging | "Why did my spending jump this month?" |
| **AutoPilot Executor** | Carries out rules you set in advance | "If my SIP fund drops 5%, invest ₹2,000 more." |

## How it fits together

```mermaid
flowchart LR
    You([You]) --> C{{Coordinator}}
    C --> W[Wealth]
    C --> T[Tax]
    C --> P[Portfolio]
    C --> S[Simulation]
    C --> B[Coach]
    C --> A[AutoPilot]
    W & T & P & S & B & A <--> D[(Shared financial data<br/>through MCP)]
```

The shared data is the point. The agent planning your investments can also see your credit card debt, so its advice takes both into account.

**Built with:** Gemini, Google Agent Development Kit (ADK) and the Fi MCP server for financial data.

## Run the site

It's a single page with nothing to install.

```bash
git clone https://github.com/magudeshhmw/PentAiGen.git
cd PentAiGen
```

Then open `index.html` in your browser.

---

PentAiGen is a prototype and does not give financial advice. Built by [Magudeshwaran H](https://magudeshhmw.github.io).
