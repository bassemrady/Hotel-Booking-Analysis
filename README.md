# Hotel Booking Analysis

An interactive Excel dashboard by **Bassem Walid Rady** for exploring 119,390 bookings across city and resort hotels from 2015 to 2017.

![Hotel booking dashboard](screenshots/dashboard.png)

## What I did

1. **Data cleaning and preparation**. Prepared the booking records as an Excel table and standardized the fields used in the analysis.
2. **Excel formulas**. Used `IF` to label booking status and flag deposit-based payment risk, `IFS` to classify lead times and guest types, and `DATE` to combine arrival-year, month, and day fields. Calculated total stay nights and guest counts by adding the relevant fields. Estimated booking revenue by multiplying the average daily rate (ADR) by total stay nights.
3. **Dashboard**. Used PivotTables, charts, and slicers to summarize bookings and compare hotels, guest types, countries, and room types. The filters cover arrival year, hotel type, and customer type.

## What the dashboard shows

- **119,390** total booking records.
- **44,224** canceled bookings. The original dashboard labels this card “Cancellation Rate,” but its value is a count.
- **42,723,498** in estimated booking revenue shown in the workbook. This is based on ADR and stay length rather than verified receipts.

## Explore the project

- [View or download the Excel workbook](hotel_booking.xlsx). Open it in desktop Excel and select the **Dashboard** tab to use the slicers.
- [See the project screenshots](screenshots).
- [Visit my portfolio](https://bassemrady.github.io/).

The workbook uses demo data. Guest contact and payment fields are test values.
