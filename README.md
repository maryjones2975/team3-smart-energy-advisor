# Smart City Energy Usage Monitoring and Advisor

## Project Description
An AI-powered energy monitoring system that analyzes electricity consumption data from buildings, identifies unusual usage patterns, and provides energy-saving recommendations. It helps facility managers monitor energy consumption and improve energy efficiency.

## Problem Statement
Buildings often consume more electricity than necessary because energy usage is not continuously monitored. Unusual consumption patterns may go unnoticed, resulting in energy wastage and increased electricity costs.

## Proposed Solution
Our system collects sample electricity meter readings and analyzes energy consumption patterns. The AI module identifies unusual readings, predicts short-term energy usage, and provides suggestions to reduce electricity consumption.

## Technology Stack
- Python
- Django REST Framework
- React
- JavaScript
- Pandas
- Scikit-learn
- PostgreSQL

## Main Features
1. Electricity consumption monitoring
2. Daily and weekly energy usage reports
3. AI-based anomaly detection
4. Short-term energy consumption forecasting
5. Energy-saving recommendations
6. Building-wise energy dashboard

## System Architecture
1. React frontend displays energy consumption information.
2. Django REST API receives and manages meter readings.
3. Pandas processes and organizes energy data.
4. Scikit-learn analyzes unusual consumption patterns and generates forecasts.
5. PostgreSQL stores meter readings, alerts, and building information.
6. Dashboard displays consumption charts, alerts, and recommendations.

## AI Functionality
The AI module analyzes historical electricity readings to identify unusual consumption and estimate future usage. It provides recommendations to facility managers, who review the alerts and decide what actions to take.

## Future Enhancements
- Smart meter API integration
- Real-time electricity monitoring
- Building-wise energy comparison
- Solar energy monitoring
- Automated energy usage reports
