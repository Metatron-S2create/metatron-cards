# Metatron

**The gateway to new finance.** Metatron is the operating system for digital assets, inside the AI you already use. You say what you need in plain words, you see the plan, you approve. Nothing moves without you.

[Website](https://metatron.systems) · [Set it up in your AI](https://launch.metatron.systems/connect) · [LinkedIn](https://www.linkedin.com/company/metatron-systems) · [X](https://x.com/MetatronLaunch)

## Add Metatron to your AI

**Claude, ChatGPT and other assistants:** add this address as a custom connector, then sign in with your Metatron ID. The [setup guide](https://launch.metatron.systems/connect) shows each step.

```
https://launch.metatron.systems/mcp
```

**Claude Code:** install the plugin, which brings the connector and one skill per application.

```
/plugin marketplace add Metatron-S2create/metatron-cards
/plugin install metatron@metatron
```

Then say what you need, for example:

- Launch a token called Harbor on Ethereum, 70% to the DEX paired with USDC, keep 30% locked for 12 months
- I want to tokenize a $5M office building for investors outside the US
- I want to take a payment for 99 dollars
- My company holds 10 BTC and $2M in USDC sitting idle

## Where each application stands

| Application | Stage |
|---|---|
| Metatron for Token Launch | Live |
| Metatron for Payments | Sandbox. Real payments open once your business is verified |
| Metatron for Tokenized Funds | Beta, no real issuance yet |
| Metatron for CFO | Early access; its treasury tools run as a sandbox |
| Metatron for Memberships | Early access |
| Metatron for Institutions | Early access |

The [plugin guide](plugins/metatron/README.md) lists every skill and the detail of each stage.

## How we keep it safe

- Every action waits for your approval.
- Metatron never asks for, holds or sees a private key or seed phrase, and never holds your funds.
- Contracts come from fixed, tested templates. AI chooses settings and never writes contract code.
- You can rehearse on a test network before anything is permanent.

Metatron at metatron.systems has no connection to other companies, wallets or tokens called Metatron. Nothing here is financial, legal or tax advice, or an offer of securities.

Questions: ops@metatron.systems

---

# For developers: the chat cards

One renderer for the Metatron cards in Claude chats. The skills of the Metatron plugin (metatron, metatron-feedback, metatron-launch-visual, metatron-rwa-visual, metatron-rwa-index-visual, metatron-index-visual, metatron-treasury-private-visual, metatron-treasury-public-visual, metatron-treasury-wallet-visual, metatron-buy-visual, metatron-payments-visual, metatron-academy-visual, metatron-launchpad-kit) send data only, so a card renders in seconds and looks the same in every session, in light and dark mode.

```html
<h2 class="sr-only">Launch editor for Harbor Guild</h2>
<div id="mt"></div>
<script src="https://cdn.jsdelivr.net/gh/Metatron-S2create/metatron-cards@9a48a3241fee6662aea72a698b19d0781020740c/cards.min.js"></script>
<script>window.MetatronCards?MetatronCards.render('launch.editor',{"name":"Harbor Guild","supply":1000000000,"kept":35}):document.getElementById('mt').textContent='The card could not load.'</script>
```

Cards: rwa.start, rwa.structure, rwa.asset, rwa.seat, rwa.details, rwa.documents, rwa.year, rwa.ready, index.start, index.design, index.market, index.year, index.home, index.value, ix.start, ix.build, ix.market, ix.home, launch.path, launch.editor, launch.token, launch.checkout, launch.status, launch.sign, launch.utila, launch.live, launch.market, launch.needs, treasury.start, treasury.options, treasury.plan, treasury.preview, treasury.approve, treasury.home, treasury.statement, treasury.golive, treasury.governance, treasury.connect, wallet.connect, wallet.home, wallet.earn, wallet.borrow, wallet.deals, wallet.sign, wallet.status, wallet.alerts, buy.start, buy.checkout, buy.status, pay.start, pay.link, pay.payment, pay.refund, pay.home, pay.connect, pay.plan, pay.test, pay.golive, pay.key, academy.picker, academy.learn, academy.home, academy.lesson, academy.intake, academy.project, academy.whatif, academy.brief, kit.desk, kit.week, kit.drafts, kit.post, kit.replies, kit.team, os.home, os.feedback.

ix.build is the index builder in a chat: every asset with its live price and a weight slider, the total held at 100%, and the basket redrawn over past prices as the weights move. It works on the data the tool returned and calls nothing by itself.

os.home is the front door: one tile per rail with its honest status from os_overview, a box to say anything in plain words, and the other rails with their status. os.feedback sends a design partner's note to the Metatron team through os_feedback.

- `lang: "he"` draws every fixed label in Hebrew, right to left. `t: {...}` overrides any label.
- Buttons that need the assistant call `sendPrompt` with a plain English sentence the skill maps to one tool.
- Controls pin their colors with `!important`, because the chat styles buttons and inputs on its own.
- Partners are never named; the data the tools return carries no firm names.

The skills pin a commit, so a card never changes under a live chat. To release a change, push it, then point the skills at the new commit.
