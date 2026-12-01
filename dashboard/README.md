# Excel dashboard

Run the notebook, open `customer_analysis.xlsx`, and change the period in `Dashboard!D5`. The five KPIs update for that 28-day period. The activity chart stays on all complete periods, and the repeat table shows horizon-specific eligible counts for the full extract.

The **28-day detail** and **Segments** sheets are filterable Excel tables with aggregate data only. The dashboard uses INDEX/MATCH, a native line chart, and conditional formatting; no BI service or PivotTables are required. If you want a PivotTable in desktop Excel, select the Segments table, choose **Insert → PivotTable**, put **Segment** in Rows and **Households** in Values (Sum), then use **Insert → PivotChart** for a segment-size comparison.
