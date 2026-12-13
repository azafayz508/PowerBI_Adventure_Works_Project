# 🚲 AdventureWorks Sales Dashboard | Power BI

An interactive 4-page Power BI report for **AdventureWorks Cycles**, a fictional bike manufacturer. It tracks KPIs, compares regions, analyses products and finds the most valuable customers.

🛠️ Tools

**Power BI Desktop** · **Power Query** · **DAX** · **Azure Maps**

## 🔄 Workflow

1️⃣ **Data prep**: cleaned and shaped raw CSV files in Power Query
2️⃣ **Data model**: built a star schema with 2 fact tables and 6 lookup tables
3️⃣ **DAX**: wrote 40+ measures (KPIs, time intelligence, targets, what-if)
4️⃣ **Dashboard**: designed 4 interactive report pages

---

📊 Report Pages

1. Executive Dashboard
KPI cards, revenue trend, orders by category, Top 10 products and month-over-month changes.

<img width="1320" height="740" alt="image" src="https://github.com/user-attachments/assets/3e0161fb-549b-48f6-9eeb-f5643e590beb" />


2. 🌍 Map
Sales by country, with buttons to filter by Europe, North America and Pacific.

<img width="1318" height="742" alt="image" src="https://github.com/user-attachments/assets/749d6b37-4731-48ea-8e6a-46354c267ae1" />


3. 📦 Product Detail
Drillthrough page with targets vs actuals, a price what-if slider, anomaly detection and an auto-generated summary.

<img width="1317" height="742" alt="image" src="https://github.com/user-attachments/assets/0f255488-2c06-4674-b832-d328c17deec6" />


4. 👥 Customer Detail
Customer trends, orders by income and occupation, and the Top 100 customers.

<img width="1317" height="741" alt="image" src="https://github.com/user-attachments/assets/3cbe0820-b70a-4f01-81aa-717c6ee05510" />



🗂️ Data Model

Star schema: `Sales Data` and `Returns Data` fact tables, connected to the Calendar, Customer, Territory and Product lookup tables.

<img width="1568" height="712" alt="image" src="https://github.com/user-attachments/assets/10903396-c113-4726-88ab-46347c1df998" />


🧮 DAX Measures

| Type | Examples |
|---|---|
| 📌 Core KPIs | Total Revenue, Total Profit, Total Orders, Return Rate |
| 📅 Time intelligence | YTD Revenue, 10-day Rolling Revenue, Previous Month Revenue |
| 🎯 Targets | Revenue Target, Order Target, Profit Target Gap |
| 🔮 What-if | Adjusted Price, Adjusted Revenue, Adjusted Profit |

<img width="412" height="482" alt="image" src="https://github.com/user-attachments/assets/b3dd99b3-8134-4bc1-82cf-5ef55f272d01" />
<img width="286" height="847" alt="image" src="https://github.com/user-attachments/assets/d96c7de8-f348-4673-8167-0a9792d93f46" />
<img width="412" height="597" alt="image" src="https://github.com/user-attachments/assets/d0268d73-98e3-47df-9f9b-a61419f85003" />
<img width="525" height="165" alt="image" src="https://github.com/user-attachments/assets/1645aade-ac30-44f0-b3cb-d4b844afacd0" />


💡 Key Insights (Jan 2020 – Jun 2022)

- 💰 **$24.9M revenue**, **$10.5M profit**, **25.2K orders**, **2.2% return rate**
- 📈 Monthly revenue grew from about **$0.5M to $1.83M**, with a big jump in mid-2021
- 🛒 **Accessories** appear in the most orders (17.0K)
- ↩️ **Sport-100 Helmets** have the highest return rates in the Top 10 (up to 3.3%)
- 🌎 **United States** and **Australia** are the biggest markets
- 👥 **17.4K customers**, averaging **$1.43K revenue per customer**

---

▶️ How to Open

1. Download `AdventureWorks_Report.pbix`
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Use the left sidebar to switch pages

---

👤 **Azamat Fayziev** · [LinkedIn](https://www.linkedin.com/in/azamat-fayziev-5197881b6)
