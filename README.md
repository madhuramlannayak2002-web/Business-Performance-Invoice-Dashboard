# Business Performance Dashboard: End-to-End Invoice Processing & Analytics

An interactive Microsoft Excel dashboard designed to track, analyze, and optimize end-to-end Accounts Payable (AP) workflows, invoice cycle times, regional volume, payment methods, and monthly spend trends.

![Dashboard Preview](dashboard_preview.png)

## Project Overview
This project transforms raw invoice processing data into an executive-ready analytical dashboard. Built with dynamic slicers, PivotTables, and automated KPIs, it enables finance and operations teams to identify bottlenecks, monitor user productivity, and evaluate payment efficiency across regions.

## Key KPIs Tracked (Overall Snapshot)
| Metric | Value |
| :--- | :--- |
| **Total Invoices** | 500 |
| **Total Invoice Amount** | ₹1,268,036 |
| **Avg End-to-End Cycle Time** | 10.06 Days |
| **Avg Created → Posted Time** | 2.96 Days |
| **Exception Rate** | 49% |
| **Electronic Payment Adoption** | 30% |

## Dashboard Features & Visuals
* **Interactive Slicers:** Filter the entire dashboard dynamically by **Region** (East, North, South, West), **User** (Amit, Priya, Rahul, Sneha, Vikram), and **Month** (Jan–Dec).
* **Invoice Processing Cycle Time:** Stage-by-stage breakdown showing average duration from *Received → Created* (0.98 days), *Created → Posted* (2.88 days), and *Posted → Paid* (6.07 days).
* **User Productivity:** Monthly stacked column chart tracking invoices processed per team member.
* **Regional & Monthly Distribution:** Horizontal bar and column charts highlighting volume by region (*North:* 142, *East:* 141, *West:* 118, *South:* 99) and monthly peaks (*October:* 51, *March:* 49).
* **Financial Trends:** Monthly Spend Trend and **Days Payable Outstanding (DPO)** line charts (ranging from 36 days in May to 51 days in October).
* **Payment & Status Breakdown:** Donut and pie charts comparing **ACH vs. Check** payments (149 ACH / 52% vs. 139 Check / 48% of 288 total payments) and **Posted vs. Workflow in Progress** invoices (288 Posted / 58% vs. 212 in Progress / 42%).

## Key Business Insights
* **Approval & Payment Bottleneck:** The *Posted → Paid* stage takes an average of **6.07 days**, accounting for over 60% of the total end-to-end cycle time.
* **Spend Peaks:** Monthly spending peaked in **October (₹138K)** and **March (₹127K)**, correlating with higher invoice volumes.
* **Process Efficiency Opportunity:** With a **49% exception rate** and **42% of invoices still in workflow**, standardizing invoice validation and increasing electronic payment adoption can significantly reduce manual processing delays.

## Tools & Skills Used
* **Microsoft Excel:** PivotTables, PivotCharts, Slicers, KPI Cards, Data Cleaning, Conditional Formatting, and Dashboard Design.
* **Domain:** Accounts Payable (AP) Analytics, Operations Management, Financial Reporting.

