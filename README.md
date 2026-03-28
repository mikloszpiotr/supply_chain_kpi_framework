# From Business Question to BI: A Supply Chain KPI Framework

> A structured framework connecting FMCG supply chain business questions to measurable KPIs — and from KPIs to Power BI implementation logic.

---

## Why This Exists

Most BI resources teach either the business concept or the technical implementation — rarely both, and almost never in a way that shows the connection between them.

This framework is built around a simple belief: **a KPI only has value if it drives a decision**. Every measure here starts with a business question, explains what's at stake, identifies the decision it enables, and then shows how to implement it in DAX.

The context throughout is FMCG supply chain — where promotional volatility, retailer compliance requirements, and working capital pressure make the right metrics genuinely consequential.

---

## Framework Structure

Each KPI follows the same four-layer structure:

| Layer | Question answered |
|---|---|
| **Business Question** | What are we actually trying to understand? |
| **Why It Matters** | What's the cost of not measuring this well? |
| **Decision It Drives** | What action or trade-off does this metric enable? |
| **DAX Implementation Logic** | How do we calculate it correctly in Power BI? |

---

## The 10 KPIs

---

### 1. Inventory Days on Hand (DOH)

**Business Question**
Are we holding too much stock — or risking a stockout?

**Why It Matters**
In FMCG, inventory is cash. Excess stock means working capital tied up in warehouses, exposure to short shelf life and write-offs, and pressure on logistics costs. Too little stock means lost sales, retailer penalties, and damaged service reputation. DOH makes this tension visible and manageable.

**Decision It Drives**
Replenishment policy and safety stock calibration. When DOH spikes above target, buyers and planners can investigate root cause — is it a forecast miss, a promotional leftover, or a supplier lead time issue? When DOH drops below threshold, it triggers expediting decisions before a stockout occurs.

**DAX Implementation Logic**
DOH = Average Inventory Value ÷ Average Daily Cost of Goods Sold

Calculate average inventory as a snapshot (beginning + ending ÷ 2) or as a rolling average across a defined period. COGS should be annualised and divided by the number of days in the period. Use `CALCULATE` with `DATESINPERIOD` to scope both values to the correct time window. Segment by SKU, category, or warehouse to make the metric actionable rather than a single enterprise number.

---

### 2. On-Time In-Full (OTIF)

**Business Question**
Are we delivering what we promised, when we promised it?

**Why It Matters**
OTIF is the primary lens retailers and key accounts use to score supplier performance. In FMCG, major retailers (especially in grocery) attach financial penalties to OTIF failures — making this metric directly tied to revenue and margin. It also reflects the health of the entire supply chain end-to-end: forecasting, production, logistics, and order management all show up in this number.

**Decision It Drives**
Root cause prioritisation for service failures. Is OTIF declining because of late deliveries (a logistics or lead time problem), short shipments (a production or inventory problem), or order confirmation failures (a commercial or systems problem)? Splitting OTIF into its two components — On Time and In Full — makes the corrective action clear.

**DAX Implementation Logic**
OTIF % = Orders Delivered On Time AND In Full ÷ Total Orders

Requires a clear business definition of "on time" (ship date vs. delivery date; exact date vs. within window) and "in full" (100% of ordered quantity, or a tolerance threshold like ≥98%). Use `DIVIDE` to handle zero-denominator scenarios cleanly. Build a flag column at order line level in the data model, then aggregate with `CALCULATE` and `COUNTROWS` filtered to OTIF = TRUE.

---

### 3. Forecast Accuracy (WMAPE)

**Business Question**
How well are we predicting what the market will buy?

**Why It Matters**
In FMCG, promotional activity, seasonality, and new product launches make demand volatile and difficult to predict. Poor forecast accuracy is the root cause of most supply chain inefficiency — it creates either excess inventory or stockouts, both of which are costly. WMAPE (Weighted Mean Absolute Percentage Error) is preferred over simple MAPE because it weights errors by volume, preventing small-volume SKUs from distorting the overall picture.

**Decision It Drives**
S&OP process improvement and forecast input prioritisation. When accuracy is low for a category, planners can investigate whether the error is systematic (consistently high or low) or random — and adjust the forecasting approach accordingly. It also informs safety stock policy: lower accuracy requires more buffer inventory.

**DAX Implementation Logic**
WMAPE = SUM(|Forecast − Actual|) ÷ SUM(Actual)

Calculate absolute error at SKU-period level before aggregating. Avoid averaging percentage errors across SKUs — this is the most common mistake. Use `SUMX` to iterate over a table of SKU-period combinations, compute absolute error per row, then divide the total by total actual volume. Apply `CALCULATE` with time intelligence functions (`DATEADD`, `SAMEPERIODLASTYEAR`) to compare accuracy across planning cycles.

---

### 4. Supplier On-Time Delivery Rate

**Business Question**
Are our suppliers delivering when they commit to?

**Why It Matters**
Supplier delivery reliability is a leading indicator of your own OTIF performance downstream. In FMCG, where promotional windows are fixed and shelf replenishment cycles are tight, a late inbound shipment cascades quickly into a service failure at the retailer. Tracking this metric by supplier enables fact-based conversations in supplier reviews rather than relying on anecdote.

**Decision It Drives**
Supplier segmentation, contract compliance management, and sourcing decisions. Consistently underperforming suppliers can be flagged for corrective action plans, higher safety stock buffers, or ultimately de-listing. Top performers can be rewarded with preferred supplier status or volume consolidation.

**DAX Implementation Logic**
Supplier OTD % = Purchase Orders Received On or Before Confirmed Date ÷ Total Purchase Orders Received

Define "on time" relative to the supplier's confirmed delivery date, not the original requested date — this prevents suppliers from gaming the metric by pushing out confirmation dates. Use a date comparison column in the PO fact table (`Actual Receipt Date <= Confirmed Date`), then aggregate with `CALCULATE` filtered to on-time = TRUE. Segment by supplier, category, and sourcing region for meaningful benchmarking.

---

### 5. Slow-Moving & Obsolete Inventory % (SLOB)

**Business Question**
How much of our inventory are we at risk of never selling?

**Why It Matters**
SLOB is a direct threat to margin. In FMCG, products have finite shelf lives and promotional relevance — a SKU left over from last season's campaign, a discontinued line, or an overstocked promotional bundle can quickly become a write-off. Monitoring SLOB proactively allows commercial and supply teams to take action (promotions, transfers, price reductions) before the inventory becomes worthless.

**Decision It Drives**
Clearance pricing decisions, promotional planning, and portfolio rationalisation. Finance and commercial teams use SLOB as an input to write-off provisions. Supply chain teams use it to adjust replenishment and prevent further stock build on at-risk SKUs.

**DAX Implementation Logic**
SLOB % = Value of Inventory with No Movement in [X] Days ÷ Total Inventory Value

"No movement" is typically defined as no sales or transfers within 90 or 180 days — agree the threshold with finance. Use `CALCULATE` with `DATESINPERIOD` to identify SKUs with zero sales activity in the lookback window, then sum their inventory value and divide by total. Segment by product category, warehouse location, and age band (90–180 days, 180+ days) to prioritise action.

---

### 6. Purchase Price Variance (PPV)

**Business Question**
Are we buying at the price we planned?

**Why It Matters**
PPV measures the gap between what procurement budgeted to pay and what was actually paid. In FMCG, commodity price volatility (packaging materials, raw ingredients, energy) makes this metric critical to margin management. Positive variance (paying more than planned) directly erodes gross margin; negative variance (paying less) is a saving that should be tracked and reinvested deliberately.

**Decision It Drives**
Procurement strategy and budget reforecasting. When PPV is consistently negative (overspend), category managers investigate whether it's a market price movement, a contract compliance failure, or a specification change. It also informs whether to hedge commodity exposure, renegotiate contracts, or accelerate supplier switching.

**DAX Implementation Logic**
PPV = (Standard Price − Actual Price) × Quantity Purchased

Requires both a standard/budgeted price and an actual invoice price in the data model — often joined via a material or item master. Use `SUMX` to calculate variance at PO line level before aggregating. Split into favourable (actual < standard) and adverse (actual > standard) components using `IF` logic. Segment by commodity category, supplier, and procurement team for accountability.

---

### 7. Order Cycle Time

**Business Question**
How long does it take from order placement to delivery?

**Why It Matters**
Order Cycle Time (OCT) is a core measure of fulfilment efficiency. In FMCG, retailers and e-commerce customers increasingly expect short, reliable lead times. Long or variable OCT creates uncertainty in buyers' ordering behaviour — leading to larger, less frequent orders, which in turn makes demand harder to forecast. Reducing OCT is a competitive differentiator, not just an operational improvement.

**Decision It Drives**
Process improvement prioritisation across the order-to-delivery chain. By decomposing OCT into its components (order processing time, pick and pack time, transit time), teams can identify where delays concentrate — whether in warehouse operations, carrier performance, or internal order management — and target investment accordingly.

**DAX Implementation Logic**
Order Cycle Time = Delivery Date − Order Placement Date (in days)

Calculate at order or order line level, then aggregate as average, median, or percentile (P90 is often more useful than average for understanding reliability). Use `DATEDIFF` with DAY interval. Segment by customer, channel (retail vs. foodservice vs. e-commerce), carrier, and ship-from location. Track trend over time with `DATEADD` or rolling average patterns using `AVERAGEX` and `DATESINPERIOD`.

---

### 8. Warehouse Utilisation Rate

**Business Question**
Are we using our warehouse capacity efficiently?

**Why It Matters**
In FMCG, warehouse capacity is both a cost driver and a constraint on growth. Consistently low utilisation means you're paying for space you don't need. Consistently high utilisation (above ~85%) creates operational bottlenecks — pick accuracy drops, safety risk increases, and the ability to absorb promotional stock or seasonal surges is compromised. The goal is optimised utilisation within an operational comfort zone.

**Decision It Drives**
Capacity planning, third-party logistics (3PL) contract decisions, and network design. When utilisation trends consistently above threshold, supply chain leadership must decide whether to expand capacity, outsource overflow, or rationalise the SKU range. Below-threshold warehouses trigger consolidation or footprint reduction conversations with finance.

**DAX Implementation Logic**
Utilisation % = Occupied Capacity (pallets or m³) ÷ Total Available Capacity

Requires a daily or weekly capacity snapshot table alongside inventory position data. Use `DIVIDE` to handle zero-denominator scenarios. If capacity varies by zone (ambient, chilled, hazmat), calculate utilisation per zone rather than blending into a single number. Apply `MAX` or `AVERAGE` over `DATESINPERIOD` depending on whether peak or typical utilisation is the relevant management question.

---

### 9. Total Supply Chain Cost as % of Revenue

**Business Question**
What is our supply chain actually costing us, relative to the value we're generating?

**Why It Matters**
This is the CFO and Supply Chain Director's metric. It frames supply chain not as a cost centre but as a value ratio — connecting operational spend (warehousing, transportation, inventory carrying cost, procurement overhead) to the commercial outcome it supports. In FMCG, where gross margins are under constant pressure from retailer negotiations and input cost inflation, understanding this ratio is essential for strategic trade-off decisions.

**Decision It Drives**
Strategic investment prioritisation and outsourcing decisions. When total SC cost % rises, leadership must determine which cost component is driving the increase — and whether the right response is operational efficiency, network restructuring, or commercial repricing. It also provides the basis for comparing supply chain cost efficiency across business units, geographies, or product lines.

**DAX Implementation Logic**
SC Cost % = Total Supply Chain Cost ÷ Net Revenue

Total supply chain cost must be defined and agreed with finance — typically includes: transportation and freight, warehousing (own and 3PL), inventory carrying cost (usually 20–25% of average inventory value per annum), and supply chain headcount cost. Use `DIVIDE` and segment by cost component to build a waterfall view. Apply `SAMEPERIODLASTYEAR` or `DATEADD` for year-on-year trend analysis at board reporting level.

---

### 10. Perfect Order Rate

**Business Question**
How often do we get everything right — first time?

**Why It Matters**
Perfect Order Rate is a composite metric that captures the full customer experience in a single number. An order is "perfect" only if it is delivered on time, in full, damage-free, with correct documentation, and correctly invoiced. In FMCG, invoice disputes and damaged goods create significant administrative cost and can damage retailer relationships. This metric forces cross-functional accountability — logistics, warehouse, and finance all own a component.

**Decision It Drives**
Cross-functional improvement prioritisation and customer satisfaction management. By decomposing perfect order into its failure modes, supply chain, warehouse, and finance leaders can identify which element is most often breaking the chain — and direct corrective action accordingly. It is also a powerful metric for key account reviews, demonstrating commitment to service excellence beyond OTIF alone.

**DAX Implementation Logic**
Perfect Order Rate = Orders meeting ALL criteria ÷ Total Orders

Build a binary flag for each order across all required dimensions: on time (Y/N), in full (Y/N), no damage (Y/N), correct documentation (Y/N), no invoice dispute (Y/N). An order is "perfect" only if all flags = TRUE. Use `CALCULATE` with `COUNTROWS` filtered to all conditions simultaneously. The multiplicative decomposition (OT% × IF% × No Damage% × ...) can also be shown to illustrate how individual component rates compound into overall perfect order performance.

---

## How to Use This Framework

This repository is designed as a reference for supply chain and BI practitioners building decision-grade reporting in Power BI. Each KPI section can be used independently — select the metrics most relevant to your business context and adapt the DAX logic to your specific data model.

For questions, feedback, or collaboration, connect on [LinkedIn](https://www.linkedin.com/in/mikloszpiotr) or explore the broader portfolio at [mikloszpiotr.github.io](https://mikloszpiotr.github.io).

---

*Built by Piotr Mikłosz — Supply Chain Analytics & Solution Leader*
