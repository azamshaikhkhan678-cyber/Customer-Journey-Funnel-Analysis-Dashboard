# Customer Journey & Funnel Analysis Dashboard

## Project objective
Build a Power BI dashboard to understand how users move from website visits to signups and purchases, identify funnel drop-offs, and monitor revenue.

## Dataset
The sample dataset is in `data/customer_funnel_dataset.xlsx` and `data/customer_funnel_data.csv`.

| Stage | Users | Revenue |
|---|---:|---:|
| Website Visit | 10,000 | ₹0 |
| Signup | 3,000 | ₹0 |
| Purchase | 600 | ₹3,00,000 |

## Main KPIs
- Visit-to-signup conversion: 30%
- Signup-to-purchase conversion: 20%
- Overall visit-to-purchase conversion: 6%
- Visit-to-signup drop-off: 70%
- Signup-to-purchase drop-off: 80%
- Revenue per purchase: ₹500
- Total revenue: ₹3,00,000

## Power BI build steps
1. Open Power BI Desktop.
2. Select **Home → Excel workbook** and import `data/customer_funnel_dataset.xlsx`.
3. Select the `Funnel Data` sheet and load it.
4. Create the DAX measures in `powerbi/DAX_Measures.dax` (copy each measure into **Modeling → New measure**).
5. Add a funnel visual with `Stage` as Category and `Users` as Values. Sort by `Stage_Order` ascending.
6. Add KPI cards for Website Visits, Signups, Purchases, Overall Purchase Conversion %, Total Revenue and Revenue per Purchase.
7. Add a clustered bar chart for users by stage and a table with stage, users, conversion and drop-off.
8. Format the page with a dark-blue title strip, light background, clear labels and consistent spacing.
9. Save the finished Power BI report as `powerbi/Customer_Journey_Funnel_Analysis.pbix`.

## Key insight from this sample
The largest proportional drop-off is from signup to purchase (80%). The overall visit-to-purchase conversion is 6%. A business could investigate checkout friction, payment failures, unclear pricing, and follow-up communication. These are hypotheses to test, not proven causes in this sample.

## Important note
The PNG in `docs/dashboard_layout_reference.png` is a visual layout reference, not a screenshot exported from Power BI. The `.pbix` file must be created and saved in Power BI Desktop after following the build steps.
