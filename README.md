# Pricing Strategy Optimization for PizzaHub

## Overview
This project analyzes historical order-level data from PizzaHub, a food delivery business, to evaluate and optimize pricing strategies across regions. The focus is on understanding demand responses to targeted discounts and recommending profit-maximizing pricing policies.

---

## Business Problem
PizzaHub introduced:
- A 5% discount on food prices in Region 3
- A 5% discount on delivery fees in Region 4

The objective is to:
1. Estimate regional demand functions
2. Assess the effectiveness of the discount strategies
3. Recommend optimized pricing to maximize profits

---

## Dataset
**Source:** `GP3Data.csv`

Key variables:
- Order date
- Region
- Unit price
- Quantity ordered
- Delivery distance
- Delivery fees
- Discount indicator

---

## Cost Structure
- Fixed costs: $5,000 per year
- Variable costs:
  - $4 per pizza
  - $0.5 per mile for delivery

---

## Methodology
- Demand estimation by region
- Price and discount sensitivity analysis
- Profit function construction
- Scenario-based pricing optimization

The analysis was conducted using Python.

---

## Repository Structure

.
├── notebooks/ # Analysis notebook
├── data/ # Order-level dataset
├── docs/ # Final report (PDF)
├── requirements.txt
└── README.md



---

## Key Insights
- Discount effectiveness varies by region and cost component
- Food price discounts and delivery fee discounts have asymmetric demand effects
- Optimized pricing can improve profitability in targeted regions

---

## Notes
This project was completed as a group assignment. Assumptions and modeling choices are documented in the report.
