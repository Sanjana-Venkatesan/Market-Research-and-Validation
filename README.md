# Veg-Mart

Veg-Mart is a restaurant-to-mandi vegetable procurement platform concept, developed as a market research and validation project.

Fine-dining restaurants buy fresh vegetables every day from several mandi wholesalers. Finding suppliers, checking prices, placing bulk orders and coordinating delivery is spread across phone calls, WhatsApp messages and personal contacts. Veg-Mart digitalises this into one workflow where a restaurant can discover local wholesalers, compare price and quality side by side, place bulk orders and manage recurring purchases.

## Problem

- Supplier prices are hard to compare, so the cheapest option is easy to miss.
- Purchasing depends on existing relationships and habit, not on price and quality.
- Orders, quotes and changes are scattered across calls and chat threads, so the process is hard to track.

## Target customers

The wider market includes fine-dining restaurants, casual dining, cafés, dhabas, street food and small eateries, and cloud kitchens. Validation started with fine dining so the procurement process could be studied in depth.

## Stakeholders

| Group | Role |
| --- | --- |
| Restaurants | Buyers who choose suppliers and place orders |
| Mandi wholesalers | Sellers who receive and fulfil bulk orders |
| Mandi operators and APMC | Manage the mandi ecosystem and regulations |
| Farmers | Primary producers supplying the mandi |
| Delivery and transport providers | Move produce from wholesaler to restaurant |

## Market size

| Layer | Estimate |
| --- | --- |
| Indian commercial vegetable market | About ₹9.5 lakh crore (about US$100B), from roughly 220 million tonnes a year |
| Indian food services market | About ₹5.69 lakh crore, across 5 lakh or more restaurants |
| Restaurant vegetable and fruit procurement | About ₹40,000 crore a year (project sizing assumption) |

## Research approach

Validation was narrowed to a single path: **Hyderabad → Fine dining → Paradise → Gachibowli branch**.

1. **Primary research at Paradise, Gachibowli.** A structured questionnaire with the head chef, branch manager and cooks covered supplier selection, price comparison, ordering, delivery, quality checks, rejected produce, payments and recurring purchases.
2. **Cross-restaurant validation at Pista House, DLF.** Prices of commonly bought vegetables differed across suppliers and restaurant contexts, supporting the assumption that the same vegetable carries different quotes depending on the supplier.
3. **Dataset.** The restaurants did not allow procurement records to be taken away. The dataset combines information noted during the visits with synthetic data generated from the observed patterns. It contains 112 purchase line items covering 18 vegetables, 4 suppliers and 7 days. Figures derived from it illustrate the method and the shape of the problem and are not audited restaurant numbers.

## KPI framework and results

| KPI | Result |
| --- | --- |
| Weighted average purchase price | ₹47.15 per kg (highest: garlic ₹150.64, ginger ₹137.35) |
| Average supplier price variation | ₹8.05 per kg (highest: coriander ₹26.14) |
| Potential cost saving at lowest quotes | ₹1,571, which is 2.64% of spend |
| Supplier dependency | Sri Sai Traders 54.49%, Gudimalkapur Fresh Supply 22.27%, Venkateswara Vegetables 11.78%, Monda Market Agro Agencies 11.47% |
| Quality rejection rate | 0.89% (11.2 kg of about 1,262 kg); highest for carrot at 6.09% |
| Average quality rating | 4.26 out of 5 overall |
| Category demand share | Fruit veg 49.23%, root and bulb 39.73%, herb 5.80%, leafy 5.24% |
| Day-of-week spend | Sunday highest at 15.80%; Saturday and Sunday together 31.26% |
| Payment mode | UPI 50.57%, 7-day credit 39.67%, cash 9.76% |

## Key insights

1. Fruit veg and root and bulb vegetables make up 88.96% of spend.
2. One supplier holds 54.49% of spend across 60 of the 112 line items.
3. That supplier was the lowest quote in only 47% of the orders it won, which points to relationships and habit over price.
4. All 11.2 kg of rejected produce came from the 7 line items rated 2 out of 5.
5. Weekends carry a disproportionate share of weekly spend.
6. Credit terms are a significant part of how restaurants buy.
7. Some vegetables, coriander most of all, vary widely between supplier quotes.

## Proposed solution

> Digitalise by location, onboard local suppliers, and let restaurants compare price and quality in one screen to cut cost, cut dependency and cut rejection.

| Outcome | Feature | Evidence |
| --- | --- | --- |
| Cut cost | Location-based marketplace with visible supplier prices | ₹1,571 potential saving; coriander gap of ₹26.14/kg |
| Cut dependency | Multiple local suppliers onboarded by serviceability | 54.49% of spend with one supplier |
| Cut rejection | Price, rating and rejection history shown together, with low ratings as a warning | All rejected produce came from 2-out-of-5 lines |

## Product workflow

1. Select location and see suppliers that serve the area.
2. Add daily or recurring vegetable requirements and quantities.
3. Compare suppliers on price per kg, quality rating, rejection history, availability, payment terms and delivery information.
4. Select a supplier on price and quality instead of a default.
5. Place the complete bulk order digitally.
6. Save frequent items and manage recurring purchases.
7. After delivery, record received quantity, rejected quantity and a quality rating to improve future supplier recommendations.

## How problems map to features

| Validated problem | Evidence | Veg-Mart answer |
| --- | --- | --- |
| Prices are hard to compare | ₹8.05/kg average variation | Supplier prices on one screen |
| Potential savings are missed | ₹1,571 potential saving | Highlight the lowest available price |
| High supplier dependency | 54.49% of spend with one supplier | Onboard multiple local suppliers |
| Quality issues lead to rejection | 11.2 kg rejected, 0.89% | Show ratings and rejection history |
| Low rating indicates rejection risk | Rejected produce came from 2-out-of-5 lines | Use rating as a warning signal |
| Weekend spending is higher | 31.26% of spend on Saturday and Sunday | Pre-booking and demand planning |
| Credit is widely used | 39.67% of spend on 7-day credit | Payment terms and credit tracking |
| High price variation in some items | Coriander ₹26.14/kg | Highlight high-variation vegetables |

## Success metrics

Baselines come from the dataset. Targets should be set once real purchase records exist.

| Outcome | Metric | Baseline |
| --- | --- | --- |
| Cut cost | Spend above the lowest available quote, as a share of total | 2.64% |
| Cut dependency | Share of spend with the largest supplier | 54.49% |
| Cut rejection | Rejected quantity as a share of ordered quantity | 0.89% |

## Limitations and next steps

- Evidence comes from one branch, one chain and one cross-check visit.
- The dataset is partly synthetic, so KPIs are illustrative until real records are available.
- Wholesalers were not interviewed.
- Open question: savings were 2.64% in the dataset, so price alone may not be enough to drive adoption. Dependency risk, quality and time saved should be tested as drivers.
- Next steps: obtain real purchase records under an agreement, interview wholesalers, test the comparison screen with chefs, and define a revenue model and delivery approach.

## Website

This repository contains a single-page project website, `website.html`, presenting the project: an interactive supplier comparison mockup, the research, and a tabbed dashboard of the KPI charts. It is a static file with no build step; open it in a browser or host it on any static host such as GitHub Pages. Values shown in the product mockups are illustrative and are not taken from the dataset.
