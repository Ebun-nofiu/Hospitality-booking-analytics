# Hospitality Booking & Revenue Performance Analysis
**Tools:** Python (pandas, NumPy, Matplotlib) · Jupyter Notebook · Power BI (Power Query, DAX)

This project analyses 119,390 historical hotel booking records across two properties, a City Hotel and a Resort Hotel, to understand booking performance, cancellation patterns, customer behaviour, distribution channels and estimated booking value. I cleaned and analysed the data in Python, then built a three-page Power BI dashboard that answers management's questions without anyone needing to open the notebook.

**Project at a glance**
- 119,390 original booking records
- 118,562 records after cleaning
- 3-page interactive Power BI dashboard
- 16 DAX measures

## Business problem
The hotel group operates two properties and receives reservations through direct bookings, travel agents and online travel agencies. Booking records are available, but management lacks a consolidated view of how the properties perform.

The project addresses five questions:
1. Booking performance - How are bookings distributed across the two properties, and how does demand change over time?
2. Cancellation patterns - What proportion of bookings do not result in a completed stay, and which booking characteristics are associated with higher cancellation/no-show rates?
3. Revenue performance - How does estimated booking value vary across hotels, months and customer segments?
4. Distribution channels - Which channels contribute the most bookings and estimated booking value?
5. Customer behaviour - How do customer types, lead times and other reservation characteristics relate to booking outcomes?

## Dataset
Hotel Booking Demand by Nuno António, Ana Almeida and Luís Nunes (2019)<br>
**Source:** [Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) · [Original paper](https://repositorio.iscte-iul.pt/bitstream/10071/16929/1/Hotelbookingdemanddatasets.pdf)<br>
**Records:** 119,390 original, 118,562 after cleaning<br>
**Columns:** 32 original, 51 after transformation<br>
**Coverage:** arrivals from July 2015 to August 2017<br>
**Properties:** City Hotel and Resort Hotel, both in Portugal<br>

The data includes reservation details, arrival dates, guest counts, booking channels, deposit types, room types, average daily rates (ADR) and reservation outcomes. See [data_dictionary](data_dictionary.md.pdf) for a description of every column.

Repository structure

hospitality-booking-analytics/<br>
├── data/<br>
│   ├── raw/hotel_bookings.csv<br>
│   └── cleaned/hotel_bookings_cleaned.csv<br>
├── notebooks/<br>
│   └── Hotel_booking_analysis.ipynb<br>
├── powerbi/<br>
│   └── Hospitality_Booking_Revenue_Analysis.pbix<br>
├── visuals/<br>
│   └── dashboard_screenshots/<br>
├── data_dictionary.md<br>
└── README.md<br>


## Methodology  
**1. Data quality assessment**<br>
Before changing anything, I checked every column for missing values, impossible values, outliers, duplicates, inconsistent categories and date problems, and recorded a decision for each issue. The main problems:<br>

- "company"(94% missing) and "agent"(14% missing) had substantial missingness. These values were treated as cases where no company or agent was recorded, with additional flags retained to identify missing information.
- 180 bookings had zero guests, 715 had zero nights, one had a negative ADR and one had an ADR of 5,400, more than 16 times the 99.9th percentile.
- China was recorded as both "CN" and "CHN", and the two hotels recorded "no meal" differently ("SC" and "Undefined").
- 31,994 additional exact-copy rows were identified in the original dataset.

  **2. Data cleaning and preparation**<br>
  Using pandas, I:
  - Removed 828 records based on documented quality rules (zero guests, zero nights, invalid ADR values and one booking with 10 children)
  - Filled missing values while keeping the records, and added flags for missing company and agent information
  - Standardised country and meal categories and corrected identified entry errors
  - Converted dates and built a single arrival date
  - Added analysis columns: total nights, total guests, estimated booking value (split into realised and cancelled), lead-time groups, stay-length groups and season
  - Validated the cleaned data with 11 checks, all passing
 
  **Duplicates were the key decision.** The 31,994 additional exact-copy rows were concentrated in Groups and Offline TA/TO bookings, and 93% of Non Refund bookings were exact copies. The absence of a booking ID made it impossible to establish whether these represented erroneous duplicates or legitimate room-level records. The pattern may be consistent with group or tour operator room blocks recorded at room level, so dropping them could remove one type of booking rather than random noise. I kept them in the main analysis and added a duplicate flag so every key figure can be checked both ways. After cleaning, 31,926 rows remain flagged.<br>

  **3. Exploratory data analysis**<br>
  I analysed booking volume and trends, seasonality, reservation outcomes, cancellations (by lead time, deposit type, channel, segment and guest behaviour), ADR, length of stay and estimated booking value by hotel, channel and customer type.<br>

  Three methodological choices affect the results:<br>
  - **Cancellation/no-show rate.** The "is_canceled" indicator covers both cancellations and no-shows, so rates based on it are reported as cancellation/no-show rates.<br>
  - **Seasonality is averaged per year of data.** July and August appear three times in the period and every other month twice, so raw monthly totals overstate summer demand.<br>
  - **ADR is room-night weighted.** It is calculated as total estimated booking value divided by total room nights, using completed stays only and excluding zero-rate stays, rather than as an average of individual booking ADRs.<br>

  **4. Power BI dashboard**<br>
  The cleaned data feeds a model with one fact table and a date table, plus 16 DAX measures. These include a room-night-weighted ADR, monthly averages that correct the July/August sampling imbalance, and cancellation/no-show measures that allow management to compare all bookings with results excluding Non Refund bookings. Every visual title states its finding.<br>

Executive Overview - KPIs, bookings over time, outcomes by hotel and what drives each hotel's value<br>
Revenue & Booking Trends - Seasonal demand, ADR, booking value by month, value associated with cancellations and length of stay<br>
Cancellations, Customers & Channels - Cancellation/no-show patterns by lead time, deposit type, customer type and guest behaviour, plus channel performance<br>
Slicers for hotel, year, deposit type and duplicate rows apply across all three pages.<br>

## Dashboard preview

### 1. Executive Overview
![Executive Overview](visuals/dashboard_screenshots/executive-overview.png)

### 2. Revenue & Booking Trends
![Revenue and Booking Trends](visuals/dashboard_screenshots/revenue-trends.png)

### 3. Cancellations, Customers & Channels
![Cancellations, Customers and Channels](visuals/dashboard_screenshots/cancellations-channels.png)

## Key findings
**1. Non Refund bookings account for a disproportionate share of cancellations**<br>
Overall, 37.3% of bookings didn't result in a completed stay (36.3% cancellations and 1.0% no-shows). The cancellation/no-show rate was 42.0% at the City Hotel and 28.0% at the Resort Hotel.

Non Refund bookings had a 99.4% cancellation/no-show rate. However, their booking patterns differ from those of typical individual reservations. Almost all are Groups or Offline TA/TO bookings, and most are exact-copy rows. This may be consistent with group or tour operator room blocks that were later released, although the dataset does not confirm this. **Excluding them, the overall cancellation/no-show rate is 28.5%.**<br>

**2. Lead time matters, but less than it first appears**<br>
The cancellation/no-show rate rises from 9.7% for bookings made within a week of arrival to 67.7% for bookings made more than a year ahead. Excluding Non Refund bookings, the over-365-day rate falls to 20.6%. Lead time should be read alongside deposit type and booking segment, not treated as an explanation on its own.<br>

**3. Guest characteristics are associated with booking outcomes**<br>
- Repeat guests have a 15.7% cancellation/no-show rate, compared with 37.9% for first-time guests.
- Bookings with no special requests have a 48.0% cancellation/no-show rate, compared with 22% or less for bookings with one or more.

**4. The two hotels earn their value differently**

The City Hotel accounts for 66.5% of bookings and 55.4% of estimated completed booking value, supported by its volume and higher ADR (108 vs 98). The Resort Hotel has a higher average value per completed booking (406 vs 314), alongside longer average stays of 4.2 nights compared with 2.9 at the City Hotel.

**5. Each hotel has a different season**

After averaging per year, City Hotel demand peaks in May and again in September and October, with July and August lower. Resort Hotel demand is steady, but its ADR more than triples from about 50 in January to 175 in August, overtaking the City Hotel in July and August. As a result, Resort value is concentrated in those two months.

**6. Direct bookings have lower cancellation/no-show rates than TA/TO bookings**

Travel agents and tour operators (TA/TO) account for about 82% of bookings and 80% of estimated completed booking value, but have a 41.2% cancellation/no-show rate, compared with 17.6% for direct bookings. Value per completed booking is almost the same in both channels (364 vs 363), making the difference in cancellation/no-show rates particularly noteworthy.

**7. Customer types contribute differently to booking value**

Transient customers generate 74.4% of estimated completed booking value and have the highest cancellation/no-show rate (41.0%). Transient-Party customers contribute 19.4% with a lower rate (25.5%). Contract customers have the highest value per completed booking (531) but account for only 5.7% of value.

**8. Estimated value associated with cancelled bookings**

Cancelled reservations represent approximately 16.7 million in estimated booking value, comprising 10.9 million for the City Hotel and 5.8 million for the Resort Hotel. This is an upper-bound estimate, not confirmed lost revenue, since some cancelled rooms may have been resold.

## Business recommendations
**1. Report cancellations with and without Non Refund bookings, and review group arrangements**

The headline 37.3% includes cancellations and no-shows across all booking types, including Non Refund reservations that may represent released group allocations. This may make the headline rate less representative of cancellation patterns among individual reservations. Management should track the two separately and review how group allocations are recorded, confirmed and released. Clearer confirmation deadlines and release procedures with tour operators would improve reservation planning.

**2. Target follow-up at the bookings most likely to cancel**

Bookings made months in advance, first-time guests and bookings with no special requests have higher cancellation/no-show rates. Reconfirmation messages or reservation follow-ups could be tested on these groups first and measured against a comparable group that doesn't receive them.

**3. Evaluate the direct channel with cost data before investing**

Direct bookings are worth as much per stay as TA/TO bookings and have less than half the cancellation/no-show rate. Before investing in direct booking incentives, the group should compare commission rates and customer acquisition costs by channel, since this dataset can't show which channel is most profitable.

**4. Plan pricing and promotions separately for each property**

The Resort Hotel earns most of its value in July and August, while ADR is considerably lower during the winter months. This suggests an opportunity to test longer-stay offers during the off-season. The City Hotel's dip in July and August is worth investigating against local events, competitor pricing and occupancy data.

**5. Improve the booking data**

Adding a booking ID, payment records and channel commission data would resolve the duplicate question, separate group allocations from individual bookings and make profitability analysis possible.

## Limitations and considerations

The findings should be interpreted within the limitations of the dataset and analysis:

• **Historical data:** The records cover July 2015 to August 2017 and should not be treated as a representation of current hotel market conditions.<br>
• **No booking identifier:** Exact duplicate records cannot be conclusively identified as erroneous. Retaining or excluding them materially affects some results. The overall cancellation/no-show rate changes from 37.3% to 27.7% when flagged duplicate rows are excluded.<br>
• **Estimated booking value:** Booking value is calculated as ADR multiplied by total nights. It is an estimate based on reservation records, not verified payment or cash received.<br>
• **Cancelled booking value:** The estimated value associated with cancelled reservations is not necessarily lost revenue, as some rooms may have been resold.<br>
• **No cost information:** The dataset does not contain operating expenses, commissions or acquisition costs. Profitability and net margins therefore cannot be calculated.<br>
• **Cancellation interpretation:** The cancellation indicator combines cancellations and no-shows. Associations identified in the analysis do not establish causation.<br>


## Project Files

- [Python Analysis Notebook](notebooks/Hotel_booking_analysis.ipynb)
- [Power BI Dashboard](powerbi/Hospitality_Booking_Revenue_Analysis.pbix)
- [Data Dictionary](data_dictionary.md.pdf)
- [Raw Dataset](data/raw/hotel_bookings.csv)
- [Cleaned Dataset](data/cleaned/hotel_bookings_cleaned.csv)

## Author
**Ebunoluwa Nofiu**, Data Analyst











