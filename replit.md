# Customer Financial Behavior Analysis Tool

## Overview
A Persian (Farsi) language web application for analyzing customer financial behavior based on bank statement data. This is a single-page HTML application that provides comprehensive financial analysis tools.

## Project Type
- **Frontend**: Static HTML/CSS/JavaScript application
- **Language**: Persian/Farsi interface
- **No Backend**: Pure client-side application

## Features
- 📁 Excel/CSV file upload for bank statements
- 🏷️ Smart transaction categorization
- 💚 Financial health scoring
- 📈 Time series analysis and trends
- 🔍 Anomaly detection
- 📊 Predictive analytics
- 💡 AI-powered insights

## Technical Stack
- HTML5
- Tailwind CSS (via CDN)
- Chart.js (via CDN)
- Vanilla JavaScript

## Structure
- `index.html` - Main application file (single-page app)

## Development
The application runs as a static website on port 5000 using Python's built-in HTTP server.

## Recent Changes
- 2025-10-02: Initial import from GitHub
- 2025-10-02: Renamed main file to index.html for web serving
- 2025-10-02: Enhanced with comprehensive professional analysis features:
  - ✅ Added XLSX library (SheetJS) for real Excel/CSV file parsing
  - ✅ Implemented monthly and weekly financial behavior analysis
  - ✅ Added top recipients analysis (who received most withdrawals)
  - ✅ Added top sources analysis (who sent most deposits)
  - ✅ Created 9 professional financial insights with automatic calculations
  - ✅ Fixed sample file download functionality
  - ✅ Enhanced UI with comprehensive analysis section
  - ✅ Added interactive charts for all analysis categories
- 2025-10-02: Fixed analyses and added Top Business Partners feature:
  - ✅ Fixed partner name extraction (removed POS prefixes, terminals, timestamps)
  - ✅ Fixed categorization to only count debits for spending categories
  - ✅ Added Top Business Partners analysis with frequency + volume scoring
  - ✅ Implemented marketing score system (60% frequency + 40% volume)
  - ✅ Added relationship levels: VIP (80-100), کلیدی (60-79), مهم (40-59), عادی (<40)
  - ✅ Created marketing recommendations for each partner type
  - ✅ Added horizontal bar chart showing marketing scores
  - ✅ Displays top 15 partners with detailed metrics and relationship analysis
