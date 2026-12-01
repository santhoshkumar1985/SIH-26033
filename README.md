# Smart India Hackathon Workshop
# Date: 24 - 11 - 2026
## Reference Number: 26019408
## Name: Santhosh kumar K

## Problem Title
SIH 26033: Multiple intermediaries reduce farmers earnings and increase consumer prices.

## Problem Creater's Organization
Ministry of Consumer Affairs, Food & Public Distribution

## Theme
Agriculture, FoodTech & Rural Development

## Problem Description
Expected Solution: Create a digital marketplace that:

• Connects farmers/FPOs directly with consumers and bulk buyers.
• Provides logistics support.
• Uses AI for demand forecasting and route optimization.

Benefits:

• Better prices for farmers.
• Lower prices for consumers.
• Reduced supply chain inefficiencies.

## Proposed Solution

We propose KisanLink, a digital marketplace that helps farmers and FPOs list produce and receive offers from nearby consumers, retailers, restaurants, institutions and wholesalers.

Farmers or FPOs can post available crops, quantity, harvest date, location, quality grade and asking price using a mobile app or assisted local service centre. Buyers can search listings, compare offers and place orders. The platform displays the expected farmer payout, buyer price and any logistics or service charges before an order is confirmed.

KisanLink groups nearby orders and coordinates collection, grading, packing and delivery through local logistics partners. Demand forecasting estimates upcoming demand using past orders, seasonal patterns, local market prices and buyer requests. Route optimization groups deliveries by location and vehicle capacity to reduce travel time and transport costs.

The platform supports regional languages, low-bandwidth use, SMS or WhatsApp notifications and assisted onboarding for users who do not regularly use smartphones. Its distinctive focus is to combine transparent offers, pooled logistics and demand planning in a single service, with FPOs able to aggregate produce and negotiate as a group..

## Technical Approach

Proposed technologies
- Mobile application: Android app using Flutter, with a lightweight web dashboard for buyers and FPO administrators.
- Backend: Python with FastAPI or Node.js with Express, supported by a REST API.
- Database: PostgreSQL with PostGIS for product, order and location data; Redis for caching and background tasks.
- Forecasting: Python-based time-series models using order history, seasonality and local market data. Forecasts will show confidence ranges and be reviewed against actual sales.
- Route optimization: OpenStreetMap-based routing with vehicle capacity and delivery-window constraints.
- Notifications and payments: SMS or WhatsApp notifications and a payment gateway or bank transfer integration, subject to applicable rules and partner availability.
- Security: Role-based access, encrypted connections, consent-based data collection and audit logs for orders and price changes.
Implementation process
1. Onboard supply and demand: Register farmers, FPOs, buyers and local logistics partners; verify users and locations.
2. List produce: Record crop, quantity, harvest window, location, grade and available certification information.
3. Discover and compare: Show eligible buyers nearby listings and provide comparable offers with a clear price and charge breakdown.
4. Confirm orders: Match orders to available produce and confirm quantities, payment terms and delivery windows.
5. Plan collection and delivery: Consolidate compatible orders, assign collection points and generate efficient routes.
6. Complete and record: Confirm weighing, dispatch and delivery; issue digital receipts and record payment status.
7. Improve planning: Use completed transactions and seasonal patterns to update demand forecasts and logistics plans.
Prototype demonstration: A working prototype can show farmer registration, produce listing, buyer search and bidding, order confirmation, a price breakdown, delivery assignment and a route map. Sample data can demonstrate demand forecasts without implying that the prototype is already connected to live markets or payment systems.

## Feasibility and Viability

The solution can be built with widely used mobile, mapping and cloud technologies. A pilot can begin in one district with a small number of FPOs, a few high-volume perishable crops and a limited group of retailers or institutional buyers. This keeps logistics, onboarding and support manageable while the team measures how well matching and delivery work.

Key challenges include inconsistent grading, fluctuating supply, low digital literacy, unreliable connectivity, delayed payments, spoilage and differing market rules across regions. The platform can address these through assisted onboarding, local-language interfaces, offline-tolerant listing, standard grading guidance, order tracking and clear payment records. Produce quality and delivery should be verified at collection and receipt.

Route and demand predictions should be introduced as decision-support tools. Early forecasts can use simple seasonal averages and be refined as reliable transaction data accumulates. Users should be able to review and adjust recommendations.

For viability, the pilot can explore a transparent transaction fee or logistics service fee, agreed in advance with participating users. It should track whether farmers receive a better net realization and whether buyers pay less after logistics and platform charges. Any expansion should depend on these measured results and on compliance with relevant state market rules, food-safety requirements and payment regulations.
## Impact and Benefits

- For farmers and FPOs: Access to more buyers, clearer offers, reduced dependence on fragmented buyer networks and the option to aggregate produce for larger orders.
- For consumers and bulk buyers: Better visibility into source, quantity, quality and price, with the potential for lower prices when reduced handling and logistics costs are passed through.
- For the supply chain: Better coordination of collection and delivery, fewer avoidable trips and improved planning around demand and harvest schedules.
- For the environment: More efficient routes and better matching of supply with orders may reduce fuel use and food waste.
- For rural communities: Digital records and assisted access can help local groups participate in online trade and logistics services.
The pilot should measure farmer net realization, buyer price, fulfilment rate, delivery cost per order, spoilage, repeat usage and payment time. These measures will show whether the expected benefits are occurring in practice.
## Research and References

- e-NAM: National Agriculture Market — Government platform for agricultural market access and electronic trading.
- e-NAM operational guidelines — Describes objectives including transparent trade, market integration and participation by farmers and FPOs.
- Small Farmers’ Agribusiness Consortium (SFAC) — Information on Farmer Producer Organisations and support under the FPO scheme.
- e-NAM farmer benefits — Describes features such as access to market prices, online bids and electronic payment

## Flowchart

<img width="1311" height="737" alt="image" src="https://github.com/user-attachments/assets/c7824ea4-7313-4ca8-81e9-cfece292c10b" />
