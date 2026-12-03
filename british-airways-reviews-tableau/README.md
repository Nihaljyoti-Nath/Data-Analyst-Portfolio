# ✈️ British Airways Customer Reviews – Tableau Dashboard

![Built with Tableau](https://img.shields.io/badge/Built%20with-Tableau-E97627)
![Status Complete](https://img.shields.io/badge/Status-Complete-brightgreen)
![Domain Customer Experience Analytics](https://img.shields.io/badge/Domain-Customer%20Experience%20Analytics-1677B8)

An interactive **Tableau dashboard** designed to analyze British Airways customer reviews and evaluate passenger satisfaction across different service categories, aircraft, countries, and time periods.

The project transforms customer review data into an interactive business intelligence solution, allowing users to explore service performance, identify rating patterns, and compare customer experiences across different dimensions.

## 🎯 Business Problem

Understanding customer satisfaction is essential for airlines looking to improve service quality, strengthen customer loyalty, and remain competitive.

However, customer reviews contain multiple dimensions of feedback, making it difficult to identify performance trends and areas requiring attention without a structured analytical approach.

**The objective of this project is to analyze British Airways customer reviews and provide an interactive view of passenger satisfaction**, enabling stakeholders to explore:

- How customers rate different aspects of the airline experience.
- How service ratings vary across countries and continents.
- How customer satisfaction changes over time.
- How ratings differ across aircraft.
- How review volumes compare with average service ratings.

## 🎯 Project Objectives

- Analyze overall customer satisfaction and individual service ratings.
- Compare service performance across geographical locations.
- Identify monthly trends in customer ratings.
- Evaluate customer feedback across different aircraft.
- Explore differences in ratings based on traveler type and seat class.
- Build an interactive dashboard that makes customer review data accessible and easy to interpret.

## 🛠️ Tools & Technologies

- **Tableau:** Data visualization, dashboard development, and interactive analysis.
- **Calculated Fields:** Dynamic metric selection and custom calculations.
- **Parameters:** Allow users to switch between different rating metrics.
- **Filters & Actions:** Enable interactive exploration of customer reviews.
- **CSV:** Source data format.

## 📊 Dataset Overview

The project uses two CSV datasets:

**1. British Airways Reviews**

Contains individual customer reviews, with each row representing a review.

Key fields include:
- Author
- Review Date
- Place / Country
- Aircraft
- Traveler Type
- Seat Type
- Overall Rating
- Cabin Staff Service
- Entertainment
- Food & Beverages
- Ground Service
- Seat Comfort
- Value for Money

**2. Countries Mapping Dataset**

A geographical reference dataset containing country information and corresponding continents.

The two datasets are connected through a relationship between the `Place` field in the reviews dataset and the `Country` field in the mapping dataset, enabling geographical analysis at both country and continent levels.

## 📈 Dashboard Features & Analysis

The dashboard consists of multiple interconnected visualizations designed to provide a comprehensive overview of customer satisfaction.

### 1. Dynamic Customer Rating Metrics

A parameter-driven metric selector allows users to switch between seven different performance indicators:

- Overall Rating
- Cabin Staff Service
- Entertainment
- Food & Beverages
- Ground Service
- Seat Comfort
- Value for Money

A calculated field dynamically updates the selected metric across the dashboard.

### 2. Geographical Analysis – Average Rating by Country

An interactive geographical map displays average customer ratings across countries.

- Compare customer satisfaction across different countries.
- Identify geographical differences in service ratings.
- Explore review volumes alongside average ratings.
- Use country selections to filter the remaining dashboard.

### 3. Customer Satisfaction Trends – Monthly Analysis

A monthly line chart tracks changes in average customer ratings over time.

- Identify rating trends across different months.
- Explore changes in customer satisfaction.
- Select individual months to filter other visualizations.

### 4. Aircraft Performance Analysis

A comparative bar chart evaluates average customer ratings and review volumes across different aircraft.

- Compare service ratings between aircraft.
- Examine the number of reviews associated with each aircraft.
- Identify aircraft with higher or lower customer ratings.
- Group aircraft with fewer than 50 reviews into a single 'Various' category for better readability.

### 5. Customer Satisfaction Summary

A dedicated summary section presents seven key performance metrics:

- Average Overall Rating
- Average Cabin Staff Service
- Average Entertainment Rating
- Average Food & Beverages Rating
- Average Ground Service Rating
- Average Seat Comfort Rating
- Average Value for Money Rating

These metrics provide an at-a-glance overview of airline service performance.

## ⚡ Interactive Dashboard Capabilities

The dashboard incorporates multiple interactive elements to support deeper exploration:

- **Dynamic Metric Selection:** Switch between seven customer rating categories using a parameter.
- **Date Filter:** Explore reviews across different months.
- **Traveler Type Filter:** Compare Business, Couple, Family, and Solo travelers.
- **Seat Type Filter:** Explore feedback across different travel classes.
- **Aircraft Filter:** Analyze customer feedback for specific aircraft or grouped aircraft categories.
- **Continent Filter:** Compare customer satisfaction across geographical regions.
- **Interactive Map:** Select individual countries to filter the dashboard.
- **Interactive Visualizations:** Use the monthly trend chart and aircraft comparison chart as dynamic filters.

## 💡 Business Value

This dashboard provides a structured approach to understanding airline customer feedback.

It enables stakeholders to:

- Monitor customer satisfaction across multiple service dimensions.
- Identify geographical differences in passenger experiences.
- Evaluate aircraft-level customer feedback.
- Track changes in customer ratings over time.
- Compare average ratings with review volumes to provide additional context.

These insights can support data-driven decisions around service improvement, customer experience management, and operational priorities.

## 🔗 Tableau Public

[View the Interactive Dashboard](https://public.tableau.com/app/profile/nihaljyoti.nath/viz/british-airways-reviews/Dashboard1?publish=yes)

---

**Project Focus:** Data Visualization | Business Intelligence | Customer Satisfaction Analysis | Interactive Dashboard Development