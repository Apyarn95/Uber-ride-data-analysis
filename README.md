# Uber Data Analysis 

This notebook analyzes Uber rides data and uses data visualization techniques to draw insights. 

# About the data 

Link to the dataset - https://www.kaggle.com/datasets/yashdevladdha/uber-ride-analytics-dashboard

Let's analyze the data by looking at the first 5 records. 

| Date       | Time     | Booking ID   | Booking Status   | Customer ID   | Vehicle Type   | Pickup Location     | Drop Location     |   Avg VTAT |   Avg CTAT |   Cancelled Rides by Customer |   Reason for cancelling by Customer |   Cancelled Rides by Driver |   Driver Cancellation Reason |   Incomplete Rides | Incomplete Rides Reason   |   Booking Value |   Ride Distance |   Driver Ratings |   Customer Rating | Payment Method   |
|:-----------|:---------|:-------------|:-----------------|:--------------|:---------------|:--------------------|:------------------|-----------:|-----------:|------------------------------:|------------------------------------:|----------------------------:|-----------------------------:|-------------------:|:--------------------------|----------------:|----------------:|-----------------:|------------------:|:-----------------|
| 2024-03-23 | 12:29:38 | "CNR5884300" | No Driver Found  | "CID1982111"  | eBike          | Palam Vihar         | Jhilmil           |      nan   |      nan   |                           nan |                                 nan |                         nan |                          nan |                nan | nan                       |             nan |          nan    |            nan   |             nan   | nan              |
| 2024-11-29 | 18:01:39 | "CNR1326809" | Incomplete       | "CID4604802"  | Go Sedan       | Shastri Nagar       | Gurgaon Sector 56 |        4.9 |       14   |                           nan |                                 nan |                         nan |                          nan |                  1 | Vehicle Breakdown         |             237 |            5.73 |            nan   |             nan   | UPI              |
| 2024-08-23 | 08:56:10 | "CNR8494506" | Completed        | "CID9202816"  | Auto           | Khandsa             | Malviya Nagar     |       13.4 |       25.8 |                           nan |                                 nan |                         nan |                          nan |                nan | nan                       |             627 |           13.58 |              4.9 |               4.9 | Debit Card       |
| 2024-10-21 | 17:17:25 | "CNR8906825" | Completed        | "CID2610914"  | Premier Sedan  | Central Secretariat | Inderlok          |       13.1 |       28.5 |                           nan |                                 nan |                         nan |                          nan |                nan | nan                       |             416 |           34.02 |              4.6 |               5   | UPI              |
| 2024-09-16 | 22:08:00 | "CNR1950162" | Completed        | "CID9933542"  | Bike           | Ghitorni Village    | Khan Market       |        5.3 |       19.6 |                           nan |                                 nan |                         nan |                          nan |                nan | nan                       |             737 |           48.21 |              4.1 |               4.3 | UPI              |



# Insights 

### Booking status proportion  
Proportion of different distribution based on statuses
<img width="574" height="470" alt="image" src="https://github.com/user-attachments/assets/6d82ff94-5d3c-4d85-9f68-f516e6e8d3d6" />

Based on the proportion let's now calculate the estimated loss in the opportunity value. 
<img width="964" height="470" alt="image" src="https://github.com/user-attachments/assets/0ceb1810-7062-4ec7-a970-57dd6d0f2eec" />


## Booking trends 

### Number of bookings vs hours 
<img width="1832" height="944" alt="image" src="https://github.com/user-attachments/assets/86d6d11c-7c46-4c7d-98af-9ff57c8d5d46" />

The 10th hour of the day (~10 AM ) has the highest morning demand (local maxima) where customers are booking Uber heavily.
The afternoon cumulative demand is very high.
The demand peaks at around 6PM in the evening for thr entire day.
There are two periods during the entire day where demand surges - 8AM - 10AM (morning surge) window and 3PM - 6PM (evening surge).

### total booking per day of the week 
<img width="1832" height="1108" alt="image" src="https://github.com/user-attachments/assets/e2c2f0db-4fd8-42f1-8b8a-78845ca89f4b" />

Bookings are equally spread across different days of the week.

### total bookings per month 
<img width="1832" height="914" alt="image" src="https://github.com/user-attachments/assets/76a95621-ebca-46d4-9b8e-e40992cfe03e" />


