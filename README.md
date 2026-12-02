# Ask Liwa 🏜️💬

### Every visitor question is a business waiting to happen.

**Ask Liwa** is a free AI guide for visitors to Liwa and Al Dhafra. Ask it anything, from fresh dates to a late-night karak near the dune, and it points you to a **real local business**. When it *can't* answer, that question isn't wasted: it becomes part of a public **Opportunity Board**, showing the people of Al Dhafra exactly what visitors want and can't find yet.

Built for the **Tatweer Hackathon Edition 2, Track 2: Community** ("From visitors to opportunity").

> Status: in development (December 2026). Launching for the Liwa International Festival, 11 December 2026 to 2 January 2027.

---

## The story in 30 seconds

Picture this. It's 9 pm at Tal Moreeb. A family from Dubai has been camping for two days. They're out of firewood, they want fresh Liwa dates to take home, and their kids want breakfast somewhere that isn't the car.

Ten minutes away, there's a farm selling dates, a shop with firewood and a café that opens at 6 am.

**They'll never find each other.** The family drives home with their money still in their pocket, and the farm never knew they were there.

Multiply that by hundreds of thousands of visitors. That's the problem Ask Liwa solves.

---

## The problem

The Liwa International Festival attracted **more than 700,000 visitors over 23 days** last year ([TradeArabia](https://tradearabia.com/News/488185)). Yet the Tatweer challenge itself points out that most of the value of those visits leaves Al Dhafra when the visitors do.

- Some campers spend their whole trip at Tal Moreeb and never reach Liwa Village or the towns beyond ([Khaleej Times](https://khaleejtimes.com/uae/9c-sunrise-atop-uaes-tallest-dune-camping-sleepless-nights-drifting-draw-desert-lovers-to-liwa?amp=1)).
- The festival's official app covers event schedules, announcements and camping bookings ([TradeArabia](https://tradearabia.com/News/488185)), but **no tool points visitors to local businesses across the region.**
- **No one records what visitors look for but can't find.** That demand simply disappears.

The result: local farms, shops and family businesses miss customers, and young people in Al Dhafra have no data on which new businesses visitors would actually pay for.

---

## How Ask Liwa works

### For visitors: ask, find, go

1. **Scan a QR code** or open a link. No app, no sign-up.
2. **Ask in Arabic or English**, the way you'd ask a friend.
3. **Get real local answers** with location, phone number and opening hours.
4. **One tap** to call, message on WhatsApp or get directions.

```
You:        Where can I buy fresh dates near Mezaira'a?
Ask Liwa:   Here are 3 local farms and shops selling Liwa dates near you...
            📍 Directions   📞 Call   💬 WhatsApp
```

### For local businesses: be found

- Free listing in the Ask Liwa directory.
- A simple count of how many visitors were sent your way.
- No app, no fees, no technical skills needed.

### The Opportunity Board: the part nobody else has

Every question Ask Liwa **can't** answer is logged, grouped and ranked:

```
🔥 What visitors asked for this week and couldn't find:

  1. Camping gear rental near Tal Moreeb       47 requests
  2. Late-night food near the dune             39 requests
  3. Car wash after dune driving               28 requests
```

*(Example only. Real data will come from the live pilot.)*

That's not a complaint list. **That's a business plan, backed by real demand.** Any young person or family in Al Dhafra can look at the board and see exactly what to start.

---

## Who benefits

| Who | What they get |
| --- | --- |
| 🧳 **Visitors and campers** | Fast, honest answers about where to eat, shop, refuel and explore |
| 🏪 **Local businesses** (farms, shops, cafés, family sellers) | More customers, for free |
| 🚀 **Young people and families in Al Dhafra** | Proven demand for new businesses, before they spend a dirham |
| 🏛️ **Youth councils, the municipality and event organizers** | A seasonal report of what visitors need |

---

## Why it's different

| | What exists today | Ask Liwa |
| --- | --- | --- |
| Official festival app | Schedules, announcements, camping bookings | Points visitors to local businesses across Al Dhafra |
| Map apps | Navigation and the festival map | Answers real questions with checked local listings |
| Search engines | Generic results, often outdated | A checked local directory, in Arabic and English |
| Visitor demand | Disappears | Becomes a public Opportunity Board for local people |

---

## Built to be trusted

- **No made-up answers.** Ask Liwa answers only from a checked directory of real local businesses. If it doesn't know, it says so, and that question goes to the Opportunity Board.
- **Checked by people.** Business details come from public listings and are confirmed directly with businesses where possible.
- **Privacy first.** No sign-up, no personal data required. Questions are logged anonymously.

---

## What we measure

We will report real numbers from the pilot, including:

- Visitors using Ask Liwa
- Questions asked
- Visitors sent to local businesses (calls, WhatsApp messages, directions)
- Local businesses listed
- Top unmet visitor needs on the Opportunity Board
- Confirmations from businesses that customers came through Ask Liwa

---

## Sustainability

- **Almost free to run:** simple web hosting plus small AI usage costs.
- **Grows with every season:** the Liwa International Festival, the Liwa Date Festival and the whole winter camping season.
- **Paths to funding:** optional featured listings for local businesses, and a seasonal visitor-demand report for local organizations.
- **Open source:** any region or event in the UAE can reuse it.

---

## Roadmap

- [x] Problem research and Check-in 1
- [ ] Verified directory of 40 to 60 Al Dhafra businesses
- [ ] AI chat guide (MVP)
- [ ] Click and question logging
- [ ] Opportunity Board
- [ ] Launch for the Liwa International Festival
- [ ] Business confirmations and user feedback
- [ ] WhatsApp version and more regions

---

## Tech stack

- Mobile-first web chat (no download)
- AI model that answers only from our verified directory
- Google Sheets or a lightweight database for the directory and logs
- Free or low-cost hosting
- API keys kept on the server, never in this repository

*(To be updated as the build progresses.)*

---

## Repository structure

```
/src            Source code
/data           Business directory (public information only)
/proof          Anonymized usage data, screenshots, recordings and feedback
/partnership    Proof of partnership with local Al Dhafra entities
EXISTING_SOLUTIONS.md   What already exists and how we differ
AI_TOOLS.md             AI tools used and what for
SUSTAINABILITY.md       Costs, funding and long-term plan
```

---

## Team

- Christy — [role]
- Amal — [role]

---

## AI tools used

AI is part of the product (the chat guide) and was also used for research and planning. A full list is in `AI_TOOLS.md`, as required by the hackathon.

---

## License

MIT License. This project is open source, as required by the Tatweer Hackathon.

---

**Ask Liwa: because every question a visitor asks is an opportunity for Al Dhafra.**
