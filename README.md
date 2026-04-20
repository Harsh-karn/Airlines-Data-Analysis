# Airlines Data Analysis

![Website Status](https://img.shields.io/badge/Website-Live-brightgreen)
**Live Web Application:** [https://airlines-analysis.streamlit.app/](https://airlines-analysis.streamlit.app/)

## Project Overview
This project is an interactive data analysis application built with **Streamlit**. It connects to an SQLite database (`travel.sqlite`) containing comprehensive airline data, including aircraft details, boarding passes, bookings, flights, seat configurations, and ticket information. 

The primary objective of this analysis is to identify strategies for **profit maximization** in the airline industry. The industry faces several key obstacles:
1. **Stricter environmental regulations** which raise operating costs and restrict expansion.
2. **Higher flight taxes** which increase the overall cost of flying and subsequently reduce demand.
3. **Tight labor market** leading to increased labor costs and higher turnover rates.

## Key Features & Analyses
The application is structured into several analytical sections accessible via a sidebar:
- **Model Ranges:** Analyzes different airplane models and their corresponding travel ranges, including insights into planes with more than 120 seats.
- **Revenue Earned:** Tracks the number of tickets booked and total revenue earned over time, utilizing time-series visualizations.
- **Flight Prices:** Examines the fare distribution and class-wise average flight prices across different aircraft codes.
- **Booked Seats and Occupancy Rate:** Explores the correlation between booked seats and the overall occupancy rate of flights.
- **Profit Maximization:** Calculates and visualizes the potential increase in total annual turnover if aircraft occupancy rates are increased by 10%.

## Technologies Used
- **Frontend/UI:** Streamlit
- **Database:** SQLite
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Audio Generation:** gTTS (Google Text-to-Speech) for narrating analytical conclusions.

## Visualizations

<img width="700" alt="image" src="images/image_1.png">

<img width="700" alt="image" src="images/image_2.png">

<img width="700" alt="image" src="images/image_3.png">

<img width="700" alt="image" src="images/image_4.png">

<img width="700" alt="image" src="images/image_5.png">

<img width="700" alt="image" src="images/image_6.png">
