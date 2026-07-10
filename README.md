# 🧴 Supply Chain Dashboard – Skincare, Haircare & Cosmetics Distribution (Power BI)

## 1. Project Objective

This project looks at the supply chain of a small consumer-goods business that sells three types of products — **skincare, haircare, and cosmetics** — across five Indian cities (Kolkata, Delhi, Mumbai, Chennai, Bangalore). The aim is to understand which products and cities generate the most revenue, how efficient the shipping and manufacturing process is, and where quality or delivery problems might be hiding — and to present all of it in one easy-to-read dashboard.

---

## 2. About the Dataset

The dataset contains **100 product-level records**, where each row represents one product/SKU (Stock Keeping Unit) with details across four areas of the business:

**Sales & Product Info**
- Product type (skincare / haircare / cosmetics), SKU, Price, Number of products sold, Revenue generated, Customer demographics, Availability (stock on hand)

**Supplier & Manufacturing**
- Supplier name, Location (city), Production volumes, Manufacturing lead time, Manufacturing costs

**Logistics & Shipping**
- Order quantities, Shipping times, Shipping carriers, Shipping costs, Lead times, Transportation modes (Road / Rail / Air / Sea), Routes (Route A / B / C), Costs

**Quality**
- Inspection results (Pass / Fail / Pending), Defect rates

---

## 3. Tools & Skills Used

- **Power BI Desktop** – to build the interactive dashboard
- **Data visualization** – bar charts, pie/donut charts, a gauge chart, and KPI cards, chosen based on what best answers each business question
- **DAX measures** – used for calculated KPIs like average shipping cost, average lead time, and overall satisfaction score

---

## 4. What Was Done 

1. **Loaded the dataset into Power BI** 
2. **Built top-level KPI cards** to show the business at a glance: Total Revenue Generated, Total Product Sold, Total Stock (Availability), Average Shipping Cost, and Average Lead Time.
3. **Added a satisfaction gauge chart** comparing the actual customer satisfaction score against a target score, so it's immediately clear whether the business is meeting its own goal.
4. **Broke down sales and revenue by product type and by city**, to see not just how much was sold overall, but which specific products and locations are driving (or dragging down) performance.
5. **Analyzed the logistics side** — which transportation modes and delivery routes are used most, and how shipping times compare across product types.
6. **Analyzed quality data** — what proportion of each product type Passed, Failed, or is still Pending inspection, since this affects both cost and customer trust.
7. **Wrote up the findings** into a short report page

---

## 5. Key Insights

1. **Total revenue generated is about ₹5,77,605**, from **46,099 total units sold**.
2. **Skincare is the top-performing product category**, generating about **₹2,41,628** — roughly 42% of total revenue — and also has the highest number of units sold (20,731) of the three categories.
3. **Haircare and cosmetics contribute the remaining revenue** fairly evenly (haircare ≈ ₹1,74,455, cosmetics ≈ ₹1,61,521), though cosmetics is priced higher on average per unit.
4. **Mumbai generates the highest revenue** (≈ ₹1,37,755), closely followed by Kolkata (≈ ₹1,37,078) — but **Kolkata sells the highest number of units** (12,770), meaning Mumbai earns more per unit sold than Kolkata does.
5. **Delhi has the lowest revenue among the five cities** (≈ ₹81,028) despite selling a decent volume (9,715 units) — worth investigating whether pricing or product mix is different there.
6. **Road is the most-used transportation mode**, followed closely by Rail and Air, with Sea being the least used — meaning the business relies mainly on domestic/regional shipping rather than long-distance transport.
7. **Route A is the most-used delivery route**, used for about 43% of shipments, followed by Route B (37%) and Route C (20%).
8. **Quality inspection results show real room for improvement**: across all three product types, only around **20–27% of items actually "Passed" inspection**, while a large share are still "Pending" or "Failed" — haircare has the weakest Pass rate and the highest average defect rate of the three categories.
9. **Customer satisfaction is 2.28 out of a target of 3.00** — the business is currently falling short of its own service-quality goal.
10. **Average lead time is around 15–17 days** and average shipping cost per order is about ₹5.55, giving a baseline to track whether logistics are improving or worsening over time.

---

## 6. Recommendations

- **Double down on skincare** — since it's already the strongest category by both revenue and volume, it's worth checking if the same pricing/marketing approach can be applied to boost haircare and cosmetics too.
- **Look into why Delhi underperforms** on revenue compared to its sales volume — this could be a pricing issue, a product-mix issue (cheaper items sold there), or a local demand pattern worth understanding before investing more in that market.
- **Investigate the high inspection Fail/Pending rate**, especially for haircare — a Pass rate this low (under 30% for every category) is a bigger red flag than the revenue numbers, since it affects both cost (rework, returns) and customer trust.
- **Work on closing the satisfaction gap** (2.28 vs. target 3.00) — since lead times average over two weeks, faster or more reliable delivery could be one lever to help close this gap.
- **Keep monitoring shipping cost and lead time as a pair** — a low shipping cost is only a good sign if lead times aren't getting worse at the same time.