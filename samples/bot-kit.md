# Bot build kit — how to turn a "yes" into a working AI helper in one evening

Free tools only. No card. Works with any AI chat tool that has a free plan (e.g. ChatGPT free, Gemini free, Claude free). If the client wants it on their website, the demo page (`site/bot-demo.html`) is the template: it runs offline and costs nothing to host on GitHub Pages or Netlify.

## Step 1 — Collect 6 facts from the owner (10-minute form or chat)
1. Business name and suburb.
2. Opening hours.
3. Top 5 questions customers ask (from their DMs/calls).
4. Prices they are happy to publish; which ones are "quote only".
5. What the bot must NEVER do (take payment, promise a booking, give legal/medical advice).
6. Where to send a lead: phone, email or WhatsApp.

## Step 2 — Fill the knowledge base

```
BUSINESS: <name>, <suburb>, <state>
WHAT WE DO: <one line>
HOURS: <days + times>
LOCATION / AREA: <address or service suburbs>
SERVICES / MENU: <list with prices or "quote only">
COMMON QUESTIONS AND TRUE ANSWERS:
- Q: <question>  A: <exact answer from owner>
- Q: ...
BOOKINGS: <how to book, or "bot collects details and passes to owner">
PAYMENT: <how customers pay in person; no payment links in chat>
CONTACT HANDOVER: <phone / email / hours>
TOPICS TO REFUSE: <e.g. refunds, complaints, medical, legal>

TONE: friendly, short, plain English, no emoji unless the owner uses them.
RULES:
- Only use the facts above. If unsure, say you will pass the question to the owner.
- Never invent a price, a booking time, or a guarantee.
- For emergencies (burst pipe, gas smell, fire), tell them to call emergency services or the owner's emergency number first.
- Keep every reply under 45 words.
- Always ask for name, suburb and best phone number when it is a lead.
```

## Step 3 — Test before you send
Ask 10 real questions (5 normal, 3 edge cases, 2 silly). Check that the bot:
- gives exact answers from the owner's facts,
- says "I'll pass this to the owner" when it does not know,
- never invents a price or a booking,
- asks for a name and number on real leads.

## Step 4 — Handover message to the owner
"Here is your helper: <link or file>. It answers <top 3 questions> and passes everything else to you. Test it with 3 questions you normally get. Tell me any answer you want changed and I'll update it today. If you want it on your website or Facebook replies, I'll set that up next."

## Step 5 — After the yes
- Deliver the working bot within 24 hours.
- Ask for payment after they confirm it works (PayID `strawhatithi@revolut.me` or bank transfer).
- Ask for one line they are happy for you to quote as a review.
- Offer the automation add-ons in `samples/automations.md` later.
