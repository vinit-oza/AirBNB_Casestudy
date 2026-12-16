# Airbnb's Slow AI Bet
*Why Airbnb fixed customer service before building a travel agent, and what that patience bought by 2026*

A product case study by Vinitkumar Prajapati, December 2026.

**Files:** [AI case study (PDF)](Vinitkumar_Prajapati_Airbnb_AI_Case_Study.pdf) · [Slide deck (PowerPoint)](Vinitkumar_Prajapati_Airbnb_Case_Study_Deck.pptx)

Independent analysis of public information. Not affiliated with or endorsed by Airbnb.

## A note before you read

I picked Airbnb because it did the opposite of what most companies did with AI. When ChatGPT arrived, the obvious move for a travel company was a chatbot that plans your trip. Airbnb waited. It spent two years on customer service, rebuilt how its own engineers work, turned down a fast deal with OpenAI, and only then announced its own travel agent. I wanted to know whether that patience was a strategy or a delay, and what it cost.

Every number here comes from a public source and carries its date. Most figures come from Airbnb's own quarterly results, which are audited for revenue and profit but not for product claims such as "issues resolved by AI". I say so where it matters. The section called "My proposal" is my own thinking, not Airbnb's plan, and every target in it is mine.

Vinit

## Airbnb at the end of 2026

Airbnb was founded in San Francisco in 2008 and lets people book homes, and now services, experiences and some hotels, from individual hosts. It earns a fee on each booking. Its hard problem has always been trust between strangers: a guest has to believe the listing is real, and a host has to believe the guest will look after the home.

By the end of 2025 Airbnb was a large, profitable and slow-growing company. Full-year revenue was $12.2 billion, up 10%, on 533 million nights and seats booked, up 8%.[7] Net income was $2.5 billion, slightly down on 2024.[7]

2026 looked different. Revenue growth stayed high all year: 18% in the first quarter, 17% in the second and 19% in the third, which Airbnb called its fastest revenue growth in more than three years.[8][10][11] In the same year the company said it had rebuilt itself as an "AI-native company", that its AI assistant now solved about 40% of all support issues without a person, and that it would launch its own AI travel agent in the first half of 2027.[10][11]

| Measure | Figure | As of | Source |
|---|---|---|---|
| Revenue, July to September 2026 | $4.9B, up 19% | Q3 2026 | [11] |
| Gross booking value | $27.7B, up 21% | Q3 2026 | [11] |
| Nights and seats booked | Up 16% | Q3 2026 | [11] |
| Net income | $1.9B | Q3 2026 | [11] |
| Adjusted EBITDA margin | 52% | Q3 2026 | [11] |
| First-time bookers | Up 13%, highest growth since early 2022 | Q3 2026 | [11] |
| Support issues solved without a person | About 40% of all issues | Q3 2026 | [11] |
| Support cost per booking | Down more than 17% | Q3 2026 | [11] |
| Full-year 2025 revenue | $12.2B, up 10% | FY2025 | [7] |

## The problem: AI could take the front door

Airbnb's position depends on being where a trip starts. People open the app or the website, search, compare and book. In late 2022 a new kind of front door appeared. If a general assistant like ChatGPT can plan a trip, it can also decide which site gets the booking. Airbnb could become one supplier among many behind someone else's chat window, paying for traffic it used to get for free.

There was a second, quieter problem inside the company. Airbnb had spent 2023 and 2024 growing slowly by its own standards, and customer service was one of its biggest costs. Every cancelled stay, broken key box or refund dispute needed a person, often in the middle of the night and in the guest's language.

Brian Chesky's answer was to treat AI as two separate jobs. First, use it inside the company to make service and engineering faster and cheaper, where mistakes are private and the payback is easy to measure. Only then, build a guest-facing agent good enough to keep people on Airbnb instead of a general assistant.

## Five turning points

| When | What Airbnb did | Why it mattered |
|---|---|---|
| Nov 2023 | Bought GamePlanner.AI, led by Siri co-founder Adam Cheyer | Bought a team to build an AI concierge, not a feature |
| Apr to Aug 2025 | Launched an AI customer service agent in the US, built on 13 models | Started where accuracy could be measured and money saved |
| Oct 2025 | Said ChatGPT apps were not ready for Airbnb; leaned on Alibaba's Qwen | Chose control and cost over fast distribution |
| Jan to Aug 2026 | New CTO; 60% of code co-written with AI; "AI-native" rebuild | Turned AI into shipping speed |
| Nov 2026 | Announced its own AI travel agent for the first half of 2027 | Moved to own the front door on its own terms |

### 1. Buy a team, not a feature (November 2023)

On 14 November 2023 Airbnb bought GamePlanner.AI, a small, secretive company co-founded by Adam Cheyer, who had co-founded Siri, and Siamak Hodjat.[1] TechCrunch reported a price of just under $200 million.[2] Airbnb said the team would work on its AI projects, and Chesky had already described his goal as an app that knows you and acts like a travel concierge.[1]

The product lesson is in what Airbnb did not do next. It did not rush a trip-planning chatbot into the app. It bought people with experience of building a voice assistant at scale, and gave them time.

### 2. Start where mistakes are measurable (April to August 2025)

Airbnb's first large AI product was not for planning trips. It was a customer service agent, launched in English in the US in 2025. By August 2025 Chesky said it had cut the share of US guests who needed to contact a human agent by 15%.[4] It was built on 13 different models and trained on tens of thousands of real support conversations.[4]

Chesky explained the order plainly. Customer service was harder than travel planning, he said, because a support agent cannot be allowed to make things up.[4] In my reading this was the smartest choice in the whole story. Support has a clear success measure, a clear cost saving and a fallback to a person when the AI fails. Trip planning has none of those.

The agent grew from there. In November 2025 Airbnb said it could now cancel bookings or change dates inside the chat and was expanding to Spanish in Mexico.[5] By early 2026 it handled English, French and Spanish in the US, Canada and Mexico and solved about a third of issues without a person.[7] By the third quarter of 2026 it worked in more than 50 languages and solved about 40% of all support issues alone.[11]

### 3. Say no to the fastest channel (October 2025)

In October 2025 OpenAI opened apps inside ChatGPT, and travel rivals Booking.com and Expedia joined from the start.[14] Airbnb did not. Chesky said the tools were not "quite ready" for an Airbnb integration.[6] He also said Airbnb was "relying a lot on Alibaba's Qwen model", which he called "very good" and "also fast and cheap".[6]

This is a real product trade-off. Being inside ChatGPT would have brought Airbnb in front of a huge new audience. It would also have taught users to start their Airbnb search somewhere Airbnb does not control. Using open models kept the cost of each AI conversation low and the data inside Airbnb.

### 4. Rebuild the company around AI (January to August 2026)

In January 2026 Airbnb hired Ahmad Al-Dahle, who had worked at Apple and Meta, as chief technology officer.[7] In May it said nearly 60% of the code its engineers produced was now co-written with AI.[8][9] In August it said it had "rebuilt Airbnb from the ground up to be an AI-native company", that the time from idea to shipped feature had fallen by up to 60%, and that features shipped were up nearly 80%.[10]

This is the part of the story that shows up in revenue. In the third quarter of 2026 Airbnb shipped more than 50 products, about 70% more than a year earlier, including AI search, AI filters, listing summaries, side-by-side wishlist comparisons, and pricing and earnings tools for hosts.[11] Revenue growth reached 19% the same quarter.[11]

### 5. Build the agent, but not as a chat window (November 2026)

With its results on 5 November 2026, Airbnb said it was building its own AI travel agent and would start rolling it out to guests in the first half of 2027.[11] Chesky said a traditional chat window is "the wrong interface" for travel.[13] Instead the agent will use a library of hundreds of travel-specific screen components, such as maps, photo grids, comparisons and calendars, and will stay with the guest after booking for changes, payments and support.[13]

On the earnings call Chesky set a high bar for himself. A specialised agent, he said, has to be clearly better than a general one, "like 2, 3, 5x better", or people will not switch.[12] He also confirmed Airbnb is "developing sponsored listings" to be built "in the context of the AI agents".[13]

## 2025: the slow year that set it up

The patience had a cost, and 2025 is where it showed. Revenue grew 10% for the full year and nights and seats grew 8%.[7] Net income dipped from $2.6 billion to $2.5 billion.[7] In the third quarter of 2025, when ChatGPT was adding travel apps, Airbnb's revenue grew 10% and its own AI work was mostly invisible to guests.[5]

Airbnb was also spending on things that had nothing to do with AI. In May 2025 it relaunched the app with Services in 260 cities and Experiences in 650 cities.[3] Those launches cost money before they earned any, and they made the app more complex just as Airbnb was trying to make search simpler.

The bigger risk was strategic. By saying no to ChatGPT apps, Airbnb bet that general assistants would not become the main way people book travel. If that bet had been wrong, the company would have been late to the most important new channel in years. So far it has held: Chesky said in November 2026 that bookings coming through outside AI apps were "a very nonmaterial number", and Booking Holdings has said AI chatbots send it well under 1% of its room nights.[12][14] But that is a statement about 2026, not about 2028.

## Airbnb, Booking.com and Expedia, side by side

The three companies faced the same threat and chose different answers. These are strategy facts, not like-for-like financials.

| | Airbnb | Booking.com | Expedia |
|---|---|---|---|
| Inside ChatGPT | Declined in Oct 2025[6] | App since Oct 2025[14] | App since Oct 2025[14] |
| Own AI agent | Rolling out H1 2027[11] | Funding AI travel start-ups Vayo and Lola[14] | Working inside ChatGPT and Google AI Mode[14] |
| Bookings from outside AI apps | "Very nonmaterial"[12] | Well under 1% of room nights[14] | Not found |
| Main AI payoff so far | Support cost per booking down more than 17%[11] | Not compared here | Not compared here |

In November 2026 OpenAI bought Odessia, a start-up whose AI could plan and book trips by text message, and its founder now leads travel at OpenAI.[14] My reading is that general assistants are getting serious about travel. Airbnb's defence is that more than 60% of its inventory is, in Chesky's words, exclusive to Airbnb.[13] A general assistant can only book what it can reach.

## What worked and what did not

Where AI helped. Customer service gave Airbnb a measurable win that grew every quarter, from 15% fewer human contacts in 2025 to about 40% of all issues solved alone in 2026, with support cost per booking down more than 17%.[4][11] Using AI to write code roughly doubled the pace of shipping, and the extra products line up with the return to 19% revenue growth. Open models kept the cost of each conversation low. And first-time bookers grew 13%, led by Gen Z, which suggests the new search and app work is bringing in new people.[11]

Where it is still unproven. The guest-facing agent does not exist yet, so the most important bet is still ahead. Sponsored listings inside an AI agent could weaken the trust that Airbnb's whole model depends on, because a guest cannot easily tell whether a recommendation is the best fit or a paid one. And the support numbers use different measures from quarter to quarter, which makes the trend harder to check than it looks.

## What I take from this as a PM

Start AI where success is easy to measure. Airbnb began with support, where every conversation ends as solved or not solved and every solved one saves money. That gave it real data and real savings before it bet on anything harder.

Saying no to a channel is a product decision. Turning down ChatGPT apps slowed Airbnb's AI story in 2025, but it kept guests starting their search on Airbnb. A PM has to weigh new reach against losing the first screen.

Speed inside the company counts. The biggest AI gain in this story was not a feature guests saw. It was engineers shipping 80% more, which turned into dozens of small improvements guests did notice.

The interface is part of the product. Chesky's view that chat is the wrong interface for travel is a useful reminder: people compare places with their eyes, on maps and photos, not by reading paragraphs.

## My proposal: a first-trip agent that earns trust

This section is my own proposal. It is not Airbnb's plan, and every target in it is mine.

The problem. First-time bookers grew 13% in the third quarter of 2026, led by Gen Z.[11] A first booking is where trust is lowest: the guest has never stayed with a stranger, does not know which reviews matter and is surprised by fees. At the same time, Airbnb plans to add sponsored listings to its agent.[13] If a first-time guest feels pushed towards a paid listing and the stay goes badly, Airbnb loses that person for years.

What I would build. A "first trip" mode in the new agent, shown only to people who have never completed a stay. It asks three short questions: who is travelling, the one thing that must be right (for example quiet, a kitchen or walking distance to a venue) and the full budget including fees. It then returns three listings, never more, each with a short "why this fits you" line built only from the listing's own reviews and details, and a plain "trust card": total price with every fee, cancellation terms in one sentence, how long the host has hosted and how fast they reply. Sponsored listings can appear, but never in the first slot for a first-time guest, and they are always labelled.

How I would test it. Run a four-week A/B test with first-time guests on mobile in one large market, such as the US, against the current search experience. Then hold back 5% of first-time guests for six months to see whether the effect lasts to a second booking.

| Metric | My target after two quarters | Why it matters |
|---|---|---|
| First-booking conversion from a search session | 10% higher than control (relative) | The main goal |
| Second booking within 12 months | No lower than control, aim higher | Shows the trust lasted |
| Support contacts per first booking | 15% lower than control | Clearer expectations, fewer problems |
| Cancellation rate on first bookings | No higher than control (guardrail) | Faster booking must not mean worse fit |
| Stay rating from first-time guests | No lower than control (guardrail) | Quality cannot drop |
| Share of first-trip bookings on a sponsored listing | Tracked weekly, with a cap if ratings fall (guardrail) | Protects trust as ads arrive |

I do not have Airbnb's internal baselines for any of these, so the targets are relative and would need checking against real data. The main risk is that three choices feel too few for some guests. That is why the full search is always one tap away, and why I would watch how many people open it.

## What I could not confirm

- The AI support numbers use different measures. Airbnb said "nearly 45 percent of issues that begin with our AI assistant" were solved without a person in the second quarter of 2026, and "about 40% of all support issues" in the third.[10][11] These are different groups, so the second is not a fall.
- The GamePlanner.AI price was reported by the press, not by Airbnb.[2]
- How many bookings come through outside AI apps. Airbnb has only said "very nonmaterial"; it has not given a number.[12]
- What the AI travel agent will cost to run, and how sponsored listings will be shown. Airbnb has not said.
- Which models Airbnb uses today. The Qwen quote is from October 2025 and may be out of date.[6]
- How much of the 2026 growth comes from AI and how much from services, hotels, pricing changes and the 2026 football World Cup in North America. Airbnb does not split it out.

## Sources

1. Airbnb Newsroom, "Airbnb has acquired GamePlanner.AI", 14 Nov 2023. news.airbnb.com/airbnb-has-acquired-gameplanner-ai/
2. TechCrunch, "Airbnb acquires secretive firm launched by Siri co-founder", 14 Nov 2023. techcrunch.com/2023/11/14/airbnb-acquires-secretive-firm-launched-by-siri-co-founder
3. Airbnb Newsroom, "Now you can Airbnb more than an Airbnb" (2025 Summer Release), 13 May 2025. news.airbnb.com/en-uk/2025-summer-release-now-you-can-airbnb-more-than-an-airbnb
4. TechCrunch, "AI agents aren't the new Google, says Airbnb CEO", 7 Aug 2025. techcrunch.com/2025/08/07/ai-agents-arent-the-new-google-says-airbnb-ceo
5. Airbnb Newsroom, "Airbnb Q3 2025 financial results", 6 Nov 2025. news.airbnb.com/airbnb-q3-2025-financial-results/
6. Fortune, "Brian Chesky says OpenAI's tools are not ready for an Airbnb integration" (with Bloomberg), 21 Oct 2025. fortune.com/2025/10/21/brian-chesky-openai-tools-not-ready/
7. Airbnb Newsroom, "Airbnb Q4 2025 financial results", 12 Feb 2026, and PhocusWire, Airbnb Q4 and full-year 2025 earnings, 12 Feb 2026. news.airbnb.com/airbnb-q4-2025-financial-results/ and www.phocuswire.com/airbnb-q4-full-year-2025-earnings
8. Airbnb Newsroom, "Airbnb Q1 2026 financial results", 7 May 2026. news.airbnb.com/airbnb-q1-2026-financial-results/
9. TechCrunch, "Airbnb says AI now writes 60% of its new code", 8 May 2026. techcrunch.com/2026/05/08/airbnb-says-ai-now-writes-60-of-its-new-code/
10. Airbnb Newsroom, "Airbnb Q2 2026 financial results", 6 Aug 2026. news.airbnb.com/airbnb-q2-2026-financial-results
11. Airbnb via PR Newswire, "Airbnb announces third quarter 2026 results", 5 Nov 2026. prnewswire.com/news-releases/airbnb-announces-third-quarter-2026-results-302917687.html
12. The Motley Fool, Airbnb Q3 2026 earnings call transcript, 6 Nov 2026. www.fool.com/earnings/call-transcripts/2026/11/06/airbnb-abnb-q3-2026-earnings-call-transcript/
13. Rental Scale-Up, "Airbnb Q3 2026: cancellations, pricing and paid visibility", Nov 2026. www.rentalscaleup.com/airbnb-q3-2026-earnings/
14. Rental Scale-Up, "OpenAI buys Odessia: will ChatGPT bypass Airbnb, Booking.com and Vrbo?", 20 Nov 2026. www.rentalscaleup.com/openai-odessia-airbnb-booking-expedia-ai/
