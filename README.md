# Funnel Analysis & Product Analytics Project

##  Overview
This project focuses on performing end-to-end **funnel analysis** to understand user behavior across key stages of an e-commerce journey: Browse → Add to Cart → Checkout → Purchase. The objective is to identify drop-off points, analyze user segments, and generate actionable business insights.

---

## Goals
- Analyze user progression through funnel stages
- Calculate **conversion rates** and **drop-off rates**
- Identify **high-friction stages**
- Perform **segmentation analysis** (channel, region, device, category)
- Build **interactive dashboards** for business stakeholders

---

## Tech Stack
- **Python** (pandas, numpy, matplotlib, seaborn)
- **Faker** (data simulation)
- **SQL (conceptual for querying)**
- **Power BI** (dashboarding)
- **Excel** (export & reporting)

---

## Dataset
- ~10,000 users
- ~21,000+ event records
- Funnel stages:
  - Browse
  - Add to Cart
  - Checkout
  - Purchase

### Features
- User ID, Session ID
- Event Timestamp
- Device (Mobile, Desktop, Tablet)
- Region (North, South, East, West)
- Marketing Channel (Organic, Ads, Email, Social)
- Product Category
- Revenue
- Session Duration


---

## Funnel Metrics

| Stage       | Conversion Rate | Drop-off Rate |
|------------|----------------|---------------|
| Browse     | 100%           | 0%            |
| Add to Cart| 70.59%         | 29.41%        |
| Checkout   | 49.92%         | 50.08%        |
| Purchase   | 10.80%         | 69.35%        |

---

## Key KPIs
- **Total Revenue:** $17,645.78  
- **Average Order Value:** $189.26  
- **Total Orders:** 180  
- **Overall Conversion Rate:** 10.80%  

---
## Key Insights
- Highest drop-off occurs at **purchase stage**
- Organic traffic performs better in conversion
- Mobile dominates traffic but needs UX optimization
- Cart abandonment is a major opportunity

---

## Suggestions based on analysis
- Optimize **checkout UX** to reduce drop-offs
- Implement **cart abandonment recovery strategies**
- Increase investment in **high-performing channels**
- Replicate high-performing regional strategies

---
