---
name: offer
description: >
  This skill should be used when the user runs "/offer" or says "I got an offer",
  "compare my offers", "should I take this offer", "help me negotiate", "counter this offer",
  "when is my offer deadline", "accept the offer", "decline the offer", or shares an offer letter.
metadata:
  version: "0.6.1"
---

# Offers: capture, compare, negotiate, decide

Read the `jobsearch-os-rules` skill first, load the user's settings, and follow "How to ask" in section 7.

The user makes every decision about an offer. Claude organizes the numbers, drafts, and reminds. Never accept, decline or counter on the user's behalf, and never send anything. Claude is not a lawyer or a financial advisor: say so once when giving negotiation or equity guidance, and suggest a professional for contract terms, non-competes, or tax questions on equity.

## 1. Capture the offer

1. Look in Gmail for the offer email and any attached offer letter, and in the tracker for the application row. Pull every figure you can find and ask the user to confirm them.
2. Ask only for what is missing, one item per message, in this order. Accept "unknown" and move on.
   1. Base salary
   2. Target bonus (percent or amount). *Choices*: No bonus, a percent, an amount.
   3. Equity: type and amount. *Choices*: None, Stock options, RSUs (restricted stock units), Other. Then ask for the number of shares or grant value, the vesting schedule (default four years with a one-year cliff), and for options the strike price.
   4. Sign-on bonus, and any clawback terms
   5. Title and level
   6. Location and remote policy
   7. Start date
   8. Decision deadline (date and time)
   9. Benefits worth noting: 401(k) match, health premiums, paid time off, learning budget, relocation. Accept "standard" or "unknown".
3. On the application row, set Status to Offer, set Status Date and Offer Date, and fill Offer Details with a one-line summary (base, bonus, equity per year, remote terms, deadline). Read it back. If those columns or statuses are missing, follow "Upgrading an older tracker" in `../setup/references/tracker-spec.md`.
4. Add the offer to the tracker's Offers tab (see `../setup/references/tracker-spec.md`). If the tab doesn't exist, follow "Upgrading an older tracker" in that file.
5. Save the offer letter, or a summary of the offer email, as a Google Doc in the company folder titled `Offer_[CompanyName]`.

## 2. Deadline

1. Create a calendar event titled `Offer deadline: [CompanyName]` at the deadline.
2. Create a 30-minute `Decide: [CompanyName] offer` block the day before the deadline, ending before 5pm in the user's time zone. Put the Offers tab link in both events.
3. If the deadline is within 48 hours, say so at the top of every reply in this conversation until the user decides.

## 3. Compare

Run this when there are two or more offers, or when the user wants to weigh one offer against staying in the search.

1. Ask, one at a time, what matters most. *Choices*, multi-select where the client allows: Total pay (Recommended), Role scope and growth, Remote flexibility, Company stability, Mission fit, Team and manager, Benefits. Then ask the user to rank their picks.
2. Build a comparison Google Doc titled `Offer-Comparison_[date]` in the year folder:
   - A side-by-side table: base, bonus at target, annualized equity value, sign-on, first-year total, ongoing annual total, title and level, location and remote, start date, deadline.
   - For equity, show the inputs and the method. For RSUs at a public company, use the grant value divided by the vesting years. For options or private-company equity, show the user's own estimate if they give one, otherwise mark it "not valued" and do not guess a price.
   - A short section per priority, in the user's ranked order, with the facts that bear on it.
   - Open questions to ask each employer before deciding.
3. Do not make the decision. If the user asks for a recommendation, give one clearly labeled as Claude's read of their stated priorities, with the strongest reason against it.

## 4. Negotiate

1. Ask what the user wants to change, one item per message. *Choices*: Base salary (Recommended), Sign-on bonus, Equity, Title or level, Start date, Remote terms, Something else.
2. Gather market context with web search: pay ranges for the role, level and location from employer-disclosed ranges and published salary data. Label every figure with its source and date. If you find nothing reliable, say so.
3. Draft:
   - Talking points: the ask, the reasons tied to the user's real experience and the market data, and a fallback if the first ask is declined.
   - A counter email or call script in the user's voice, following their writing rules.
   - Never mention a competing offer the user does not have, never invent a number, and never misstate the user's current or past pay.
4. Save the counter as a Gmail draft only if the user asks. Never send it.
5. After the employer responds, update the Offers tab with the new terms, keep the earlier terms in Notes, and refresh Offer Details on the application row.

## 5. Decide

When the user decides:
1. Update the Offers tab status (Accepted, Declined, Expired or Rescinded) and the application row: Accepted when accepted, Declined Offer when declined. For an expired or rescinded offer, ask the user which status to use. Set Status Date and read both back.
2. If the user asks, draft the acceptance or a gracious decline as a Gmail draft for them to review and send.
3. If they accepted, offer to draft a short note to each company still in process, withdrawing politely, and to set those rows to Withdrew once the user sends them. Offer to pause any scheduled scouts.
