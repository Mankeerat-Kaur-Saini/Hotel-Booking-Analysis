# Hotel Booking Cancellation and Revenue Analysis

An Advanced Excel project analysing hotel booking data to understand cancellations, revenue trends, booking patterns and potential booking risks.

## About the Project

This project analyses hotel bookings from two hotels in Portugal: a City Hotel and a Resort Hotel. Using Microsoft Excel, I explored booking patterns, cancellation behaviour, revenue trends and factors that influence booking cancellations.

The project also includes a booking risk score, an overbooking calculator and an interactive dashboard to help understand the data and identify useful business insights.

## Problem Statement

More than one out of three hotel bookings is cancelled. This project aims to understand:

- Which types of bookings are more likely to be cancelled?
- How does lead time affect cancellation rates?
- How much revenue is associated with cancelled bookings?
- Can potentially risky bookings be identified in advance?
- How many additional bookings can a hotel safely accept?

## Dataset

- **Source:** [Hotel Booking Demand Dataset – Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
- **Total Records:** 119,390 bookings
- **Hotels Covered:** City Hotel and Resort Hotel
- **Arrival Period:** July 2015 – August 2017
- **Currency:** Assumed to be Euros (€)

## Tools and Excel Functions Used

**Tool:** Microsoft Excel

Functions and features used:

- COUNTIFS, SUMIFS and AVERAGEIFS
- INDEX and MATCH
- LOOKUP and RANK
- SUMPRODUCT and BINOMDIST
- Nested IF and IFERROR
- Conditional Formatting
- Data Validation and Named Ranges
- Charts, Heat Maps and Interactive Dashboard

## Project Work

1. **Data Cleaning and Validation:** Checked the dataset and identified invalid records without deleting the original rows.
2. **Booking and Revenue Analysis:** Analysed monthly bookings, revenue and average daily rates.
3. **Cancellation Analysis:** Examined cancellations based on lead time, market segment, deposit type and guest history.
4. **Country Analysis:** Compared booking volumes and cancellation patterns across countries.
5. **Booking Risk Score:** Developed a rule-based scoring system to identify bookings with different cancellation risk levels.
6. **Overbooking Calculator:** Created a calculator to estimate the number of additional bookings a hotel could accept.
7. **Interactive Dashboard:** Built a dashboard with hotel and year filters to explore key performance indicators and trends.

## Key Findings

| Measure                        |      Result |
| ------------------------------ | ----------: |
| Bookings Analysed              |     118,563 |
| Cancellation Rate              |       37.3% |
| City Hotel Cancellation Rate   |       41.9% |
| Resort Hotel Cancellation Rate |       28.0% |
| Revenue Earned                 | €25,986,976 |
| Value of Cancelled Bookings    | €16,721,837 |
| Average Daily Rate             |     €102.38 |
| Nights Sold                    |     254,282 |

### Important Insights

- City Hotel had a higher cancellation rate than Resort Hotel.
- Bookings made more than a year in advance had a cancellation rate of 68%, compared to 10% for bookings made within 7 days.
- Group bookings had a cancellation rate of 61%, while direct bookings had a rate of 16%.
- Previous cancellation history was a strong indicator of future cancellations.
- High-risk bookings had an 84.9% cancellation rate in the 2017 validation data.
- For the City Hotel in August, the overbooking calculator suggested 8 additional bookings under the assumptions used.

## Booking Risk Score

A rule-based scoring system was developed using booking information such as:

- Deposit type
- Previous cancellations
- Lead time
- Market segment
- Special requests
- Guest type and repeat guest status

Bookings were classified into three categories:

- **Low Risk:** Score below 4
- **Medium Risk:** Score between 4 and 7
- **High Risk:** Score of 8 or above

The scoring system was checked against 2017 bookings.

## Project Files

| File                                | Description                                                                        |
| ----------------------------------- | ---------------------------------------------------------------------------------- |
| `hotel_bookings.csv`                | Original dataset                                                                   |
| `Hotel_Booking_Analysis.xlsx`       | Excel workbook containing the data, analysis, risk score, calculator and dashboard |
| `Hotel_Booking_Project_Report.docx` | Detailed project report                                                            |
| `Hotel_Booking_Dashboard.pdf`       | Dashboard in PDF format                                                            |

## How to Explore the Project

1. Download the Excel workbook from this repository.
2. Open the workbook in Microsoft Excel.
3. Navigate to the **Dashboard** sheet.
4. Use the hotel and year dropdown menus to explore the results.
5. Refer to the project report for detailed explanations and findings.

## Limitations

- The dataset does not contain actual hotel operating costs, so profit could not be calculated.
- The value of cancelled bookings does not necessarily represent actual lost revenue.
- The dataset does not contain the total number of available hotel rooms.
- The booking risk score uses simple rules and was not evaluated using a fully blind test.
- The overbooking calculator uses assumptions about room capacity and the cost of turning guests away.

## Conclusion

This project helped explore how data analysis can support hotel business decisions. By examining booking patterns, cancellation behaviour and revenue trends, the analysis identifies factors associated with cancellations and demonstrates how Excel can be used to build practical analytical tools and interactive dashboards.

---

