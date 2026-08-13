# Indian Stock Market Platform - UI/UX Wireframes & Design Specifications

## 1. DESIGN SYSTEM

### 1.1 Color Palette

```
Primary Colors:
- Primary Blue: #1E40AF (Used for main actions, links)
- Secondary Blue: #3B82F6 (Hover states)
- Success Green: #10B981 (Gains, positive metrics)
- Danger Red: #EF4444 (Losses, negative metrics)
- Warning Amber: #F59E0B (Caution, pending actions)

Neutral Colors:
- Dark: #1F2937 (Text on light background)
- Gray-700: #374151
- Gray-500: #6B7280
- Gray-300: #D1D5DB
- Light: #F9FAFB (Backgrounds)
- White: #FFFFFF

Market Colors (for light/dark mode):
- Gain: Green (#10B981) / Light Green (#D1FAE5)
- Loss: Red (#EF4444) / Light Red (#FEE2E2)
- Neutral: Gray (#6B7280) / Gray (#9CA3AF)
```

### 1.2 Typography

```
Font Family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI"

Font Sizes & Weights:
- H1: 32px, Bold (800), Page titles
- H2: 24px, Bold (700), Section headers
- H3: 20px, Semi-bold (600), Sub-headers
- H4: 16px, Semi-bold (600), Card titles
- Body: 14px, Regular (400), Main content
- Small: 12px, Regular (400), Labels, captions
- Caption: 11px, Regular (400), Metadata

Line Heights:
- Headings: 1.2
- Body: 1.5
- Compact: 1.3
```

### 1.3 Spacing & Layout

```
Base Unit: 8px (all padding, margins are multiples)

Padding:
- XS: 8px (4 units)
- S: 12px (1.5 units)
- M: 16px (2 units)
- L: 24px (3 units)
- XL: 32px (4 units)
- 2XL: 48px (6 units)

Container Widths:
- Mobile: 100% (full width)
- Tablet: 768px max
- Desktop: 1200px max
- Wide: 1400px max

Grid:
- 12 columns
- Gutter: 16px
```

---

## 2. LAYOUT WIREFRAMES

### 2.1 Main App Layout

```
┌─────────────────────────────────────────────────────────────┐
│                         TOP BAR                              │
│  Logo | Search | User Profile | Theme Toggle | Notifications│
├──────────────┬──────────────────────────────────────────────┤
│              │                                               │
│   SIDEBAR    │            MAIN CONTENT AREA                 │
│   (250px)    │                                               │
│              │         (Scrollable)                          │
│  • Dashboard │                                               │
│  • Markets   │                                               │
│  • Screener  │                                               │
│  • Stocks    │                                               │
│  • Portfolio │                                               │
│  • Watchlist │                                               │
│  • Alerts    │                                               │
│  • Journal   │                                               │
│  • Research  │                                               │
│  • Settings  │                                               │
│              │                                               │
│  [Admin]     │                                               │
│              │                                               │
└──────────────┴──────────────────────────────────────────────┘

Responsive:
- Mobile: Hamburger menu (sidebar collapses)
- Tablet: Sidebar toggleable
- Desktop: Sidebar always visible
```

### 2.2 Dashboard Page

```
┌──────────────────────────────────────────────────────┐
│ Dashboard                                     [Today]│
├──────────────────────────────────────────────────────┤
│
│ MARKET OVERVIEW (4 columns)
│ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ │ Nifty 50 │ │ Sensex   │ │ Bank Nifty│ │ Nifty MC │
│ │ 23,450   │ │ 76,850   │ │ 47,200   │ │ 12,450   │
│ │ +0.85%   │ │ +1.20%   │ │ +0.45%   │ │ +1.05%   │
│ └──────────┘ └──────────┘ └──────────┘ └──────────┘
│
│ PORTFOLIO OVERVIEW (3 columns)
│ ┌────────────────────┐ ┌────────────────────┐ ┌────────────┐
│ │ Total Investment   │ │ Current Value      │ │ Today P&L  │
│ │ ₹10,00,000        │ │ ₹12,50,000        │ │ +₹5,000    │
│ │                    │ │                    │ │ +0.40%     │
│ └────────────────────┘ └────────────────────┘ └────────────┘
│
│ PORTFOLIO ALLOCATION (Left) | SECTOR ALLOCATION (Right)
│ ┌────────────────────────────┐  ┌─────────────────────────────┐
│ │                            │  │  IT: 35%                    │
│ │   Pie Chart                │  │  FINANCE: 25%               │
│ │  Large Cap: 60%            │  │  HEALTHCARE: 20%            │
│ │  Mid Cap: 30%              │  │  Others: 20%                │
│ │  Small Cap: 10%            │  │                             │
│ │                            │  │                             │
│ └────────────────────────────┘  └─────────────────────────────┘
│
│ WATCHLIST (5 columns)
│ ┌────────────────────────────────────────────────────────────┐
│ │ Stock  │ Price   │ Change  │ Change%  │ 52W High   │ Action│
│ ├────────────────────────────────────────────────────────────┤
│ │ TCS    │ ₹3,450  │ +45    │ +1.32%   │ ₹3,850     │ ...   │
│ │ INFY   │ ₹1,650  │ -25    │ -1.49%   │ ₹1,950     │ ...   │
│ │ RELIANCE│₹2,340  │ +65    │ +2.85%   │ ₹2,550     │ ...   │
│ └────────────────────────────────────────────────────────────┘
│
│ TRIGGERED ALERTS
│ ┌────────────────────────────────────────────────────────────┐
│ │ TCS > ₹3,400: Triggered ✓  (Today 2:30 PM)                 │
│ │ INFY RSI < 30: Monitoring (Current RSI: 42)                │
│ └────────────────────────────────────────────────────────────┘
│
```

### 2.3 Stock Detail Page

```
┌──────────────────────────────────────────────────────┐
│ Reliance Industries | RIL | ISIN: INE002A01018       │
├──────────────────────────────────────────────────────┤
│
│ STOCK HEADER CARD
│ ┌─────────────────────────────────────────────────┐
│ │ Price: ₹2,845        Market Cap: ₹18,50,000 Cr │
│ │ Change: +₹85 (+3.08%) Investment Score: 78/100 │
│ │                                                 │
│ │ [Add to Watchlist] [Add to Portfolio] [Alerts]  │
│ │ [Set Journal Entry] [Generate Report]           │
│ └─────────────────────────────────────────────────┘
│
│ TABS
│ ┌─ Overview ─┬─ Fundamentals ─┬─ Financials ─┬─ Technical ─┐
│ ├────────────────────────────────────────────────────────┤
│
│ OVERVIEW TAB CONTENT
│ ┌────────────────────────┬───────────────────────────────┐
│ │ VALUATION METRICS      │ QUALITY SCORE                 │
│ │ ┌────────────────────┐ │ ┌──────────────────────────┐  │
│ │ │ P/E: 28.5          │ │ │ Overall: 78/100 (Good)   │  │
│ │ │ vs Sector: 24.3    │ │ │                          │  │
│ │ │ vs Nifty50: 26.2   │ │ │ ROE: 15.2% (85/100)      │  │
│ │ │                    │ │ │ ROCE: 16.8% (82/100)     │  │
│ │ │ P/B: 3.2           │ │ │ D/E: 0.45 (92/100)       │  │
│ │ │ EV/EBITDA: 16.5    │ │ │ Profit Growth: Strong    │  │
│ │ │ Price/Sales: 2.1   │ │ │                          │  │
│ │ │ Dividend Yield: 2.5%│ │ │ Explanation: Strong     │  │
│ │ │                    │ │ │ fundamentals with decent│  │
│ │ │ [Fairness: Fair]   │ │ │ growth and low debt      │  │
│ │ └────────────────────┘ │ └──────────────────────────┘  │
│ └────────────────────────┴───────────────────────────────┘
│
│ KEY METRICS CARD
│ ┌────────────────────────────────────────────────────────┐
│ │ 52-Week High: ₹3,200   │  Previous Close: ₹2,850      │
│ │ 52-Week Low: ₹2,100    │  Day's Volume: 45.2 Cr       │
│ │ Avg Volume: 32.5 Cr    │  Promoter Hold: 44.5%        │
│ │ FII Hold: 28.3%        │  DII Hold: 18.2%             │
│ └────────────────────────────────────────────────────────┘
│
│ INVESTMENT SCORE
│ ┌────────────────────────────────────────────────────────┐
│ │ Overall Score: 78/100 (Good)                           │
│ │                                                        │
│ │ Fundamentals: 82 (30%)  ████████░ 30%                │
│ │ Growth: 75 (20%)        ███████░  20%                │
│ │ Valuation: 72 (20%)     ██████░   20%                │
│ │ Quality: 85 (15%)       ████████░ 15%                │
│ │ Technical: 70 (10%)     ███████░  10%                │
│ │ Dividend: 68 (5%)       ██████░   5%                 │
│ │                                                        │
│ │ ⚠️ Disclaimer: This score is based on historical data │
│ │ and should not be considered investment advice.        │
│ └────────────────────────────────────────────────────────┘
│
```

### 2.4 Fundamentals Tab

```
┌──────────────────────────────────────────────────────┐
│ FUNDAMENTALS TAB                                      │
├──────────────────────────────────────────────────────┤
│
│ REVENUE & GROWTH
│ ┌────────────────────────────────────────────────────┐
│ │                                                   │
│ │ Line Chart: Revenue Trend (FY2019-FY2024)        │
│ │                   ╱─╲                             │
│ │                ╱      ╲                           │
│ │             ╱          ╲____╱                     │
│ │         ╱                                         │
│ │                                                   │
│ │ Revenue CAGR (5Y): 12.5%                         │
│ │ YoY Growth (FY2024): +18.3%                      │
│ │ QoQ Growth (Q4): +4.2%                           │
│ └────────────────────────────────────────────────────┘
│
│ PROFITABILITY METRICS
│ ┌────────────────────────────────────────────────────┐
│ │ EBITDA Margin (FY2024): 24.5% (Target: 25%)      │
│ │ EBIT Margin: 18.2%                               │
│ │ PAT Margin: 12.8%                                │
│ │                                                   │
│ │ [Bar Chart showing margin trends]                │
│ └────────────────────────────────────────────────────┘
│
│ FINANCIAL DATA TABLE
│ ┌────────────────────────────────────────────────────┐
│ │Year   │Revenue │EBITDA │PAT  │EPS   │CAGR(5Y) │
│ ├────────────────────────────────────────────────────┤
│ │FY2024 │ ₹180,000│ ₹44,100│ ₹23,040│ ₹45.10│        │
│ │FY2023 │ ₹152,500│ ₹37,150│ ₹19,535│ ₹38.30│        │
│ │FY2022 │ ₹145,000│ ₹33,280│ ₹17,400│ ₹34.10│        │
│ │FY2021 │ ₹120,000│ ₹27,600│ ₹14,400│ ₹28.23│        │
│ │FY2020 │ ₹98,500 │ ₹21,870│ ₹10,835│ ₹21.25│ 12.5% │
│ │FY2019 │ ₹85,200 │ ₹17,040│ ₹8,520 │ ₹16.72│        │
│ └────────────────────────────────────────────────────┘
│
│ BALANCE SHEET HIGHLIGHTS
│ ┌────────────┬────────────┐
│ │ Assets: ₹280,000 Cr    │ Equity: ₹150,000 Cr    │
│ │ Debt: ₹65,000 Cr       │ Cash: ₹25,000 Cr       │
│ │ D/E Ratio: 0.43        │ Current Ratio: 1.8x    │
│ └────────────┴────────────┘
│
│ CASH FLOW ANALYSIS
│ ┌────────────────────────────────────────────────────┐
│ │ Operating CF: ₹28,500 Cr                         │
│ │ Capex: ₹8,500 Cr                                 │
│ │ Free Cash Flow: ₹20,000 Cr                       │
│ │ FCF Margin: 11.1%                                │
│ │                                                   │
│ │ [Waterfall/Flow Chart]                           │
│ └────────────────────────────────────────────────────┘
│
```

### 2.5 Technical Tab

```
┌──────────────────────────────────────────────────────┐
│ TECHNICAL TAB                                         │
├──────────────────────────────────────────────────────┤
│
│ TIMEFRAME SELECTOR
│ [1D] [1W] [1M] [3M] [6M] [1Y] [3Y] [5Y] [10Y]
│
│ ┌──────────────────────────────────────────────────┐
│ │                                                  │
│ │          INTERACTIVE CHART (TradingView)        │
│ │          [Candlestick with indicators]          │
│ │                                                  │
│ │  Price ┤                    ╱╲                  │
│ │        │                  ╱   ╲                │
│ │        │               ╱       ╲              │
│ │        │            ╱           ╲            │
│ │        │         ╱               │          │
│ │        │      ╱                  │         │
│ │        └─────────────────────────────────  │
│ │                                                  │
│ │        SMA 200: ₹2,850   SMA 50: ₹2,920       │
│ │        SMA 20: ₹2,905    EMA 12: ₹2,918       │
│ │                                                  │
│ └──────────────────────────────────────────────────┘
│
│ TECHNICAL INDICATORS PANEL (Collapsible)
│ ┌──────────────────────────────────────────────────┐
│ │ ✓ SMA 20    ✓ SMA 50    ✓ RSI      ✓ MACD      │
│ │ ✓ SMA 200   ☐ EMA 20    ☐ Bollinger ☐ Volume  │
│ │                                                  │
│ │ [Indicator Settings] [Reset to Default]        │
│ └──────────────────────────────────────────────────┘
│
│ SUPPORT & RESISTANCE
│ ┌────────────────────────────────────────────────────┐
│ │ Resistance 1: ₹3,050  (Level formed: 15 days ago) │
│ │ Resistance 2: ₹3,150  (Level formed: 30 days ago) │
│ │ Current Price: ₹2,845                             │
│ │ Support 1: ₹2,750    (Level formed: 5 days ago)  │
│ │ Support 2: ₹2,650    (Level formed: 20 days ago) │
│ └────────────────────────────────────────────────────┘
│
│ TECHNICAL SUMMARY
│ ┌────────────────────────────────────────────────────┐
│ │ Trend: POSITIVE (with caution)                    │
│ │                                                    │
│ │ Signals:                                          │
│ │ ✓ Price above SMA 20, 50, 200 (Bullish)         │
│ │ ✓ RSI 58 (Overbought zone approaching)           │
│ │ ✓ MACD positive, histogram growing               │
│ │ ✓ Volume above average                           │
│ │ ⚠ Price near resistance, pullback possible       │
│ │                                                    │
│ │ Outlook: Strong uptrend intact. Watch for        │
│ │ resistance at ₹3,050. Support at ₹2,750.        │
│ └────────────────────────────────────────────────────┘
│
```

### 2.6 Screener Page

```
┌──────────────────────────────────────────────────────┐
│ Stock Screener                                        │
├──────────────────────────────────────────────────────┤
│
│ FILTER PANEL (Left Sidebar - 300px)
│ ┌────────────────────────────────────┐
│ │ Quick Filters:                     │
│ │ [Market Cap: All ▼]                │
│ │ [Sector: All ▼]                    │
│ │                                    │
│ │ [Add Custom Filter +]              │
│ │                                    │
│ │ Condition 1:                       │
│ │ [Valuation ▼] [P/E ▼] [< ▼] [20]  │
│ │ [+ Add Condition]                  │
│ │                                    │
│ │ Condition 2:                       │
│ │ [Growth ▼] [Revenue CAGR ▼] [> ▼] [15%]
│ │                                    │
│ │ [Clear All] [Save Screen]          │
│ └────────────────────────────────────┘
│
│ RESULTS AREA (Main - 900px wide)
│ ┌────────────────────────────────────────────────────┐
│ │ Found: 245 stocks                                  │
│ │ [Export CSV] [Export Excel]                        │
│ │                                                    │
│ │ ┌──────────────────────────────────────────────┐  │
│ │ │ Stock │ Price │ Market Cap │ P/E │ ROE │ Act│  │
│ │ ├──────────────────────────────────────────────┤  │
│ │ │ TCS   │ ₹3,450│ 8,60,000 Cr │ 28.5│ 14.2│ ...│  │
│ │ │ INFY  │ ₹1,650│ 6,75,000 Cr │ 32.1│ 12.5│ ...│  │
│ │ │ RELIANCE│₹2,845│18,50,000 Cr│ 25.8│ 15.2│ ...│  │
│ │ │ HDFC  │ ₹2,100│ 5,00,000 Cr │ 22.3│ 18.5│ ...│  │
│ │ │ ITC   │ ₹450 │ 4,50,000 Cr │ 18.9│ 22.3│ ...│  │
│ │ │ MARUTI│ ₹8,200│ 6,50,000 Cr │ 24.5│ 19.8│ ...│  │
│ │ │ BHARTI│ ₹1,150│ 5,50,000 Cr │ 35.2│ 11.2│ ...│  │
│ │ └──────────────────────────────────────────────┘  │
│ │ [Load More] Page 1 of 12                         │
│ └────────────────────────────────────────────────────┘
│
```

### 2.7 Portfolio Page

```
┌──────────────────────────────────────────────────────┐
│ My Portfolio: Aggressive Growth                       │
│ [Edit Portfolio] [Add Holding] [More Options ▼]       │
├──────────────────────────────────────────────────────┤
│
│ PORTFOLIO SUMMARY (4 columns)
│ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ │Total Invest  │ │Current Value │ │Unrealized P&L│ │Total Return  │
│ │ ₹50,00,000   │ │ ₹58,50,000   │ │ +₹8,50,000  │ │ +17.0%       │
│ │              │ │              │ │ +₹45,000    │ │              │
│ │              │ │              │ │ (Today)     │ │              │
│ └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘
│
│ ALLOCATION CHARTS (3 columns)
│ ┌──────────────────┐  ┌──────────────────┐  ┌─────────────────┐
│ │Sector Allocation│  │Market Cap Mix    │  │Top 5 Holdings   │
│ │                 │  │                  │  │                 │
│ │ IT: 35%         │  │ Large: 60%      │  │ 1. RELIANCE: 22%│
│ │ Finance: 25%    │  │ Mid: 30%         │  │ 2. INFY: 18%   │
│ │ Healthcare: 20% │  │ Small: 10%       │  │ 3. TCS: 15%    │
│ │ Others: 20%     │  │                  │  │ 4. HDFC: 12%   │
│ │                 │  │                  │  │ 5. Others: 33% │
│ └──────────────────┘  └──────────────────┘  └─────────────────┘
│
│ HOLDINGS TABLE
│ ┌────────────────────────────────────────────────────────┐
│ │Stock │Qty │ Avg  │Current │Value  │ Gain   │Gain%│Div%│
│ ├────────────────────────────────────────────────────────┤
│ │RIL   │50  │2200  │₹2,845  │₹1,42,250│+32,250│+29% │2.5%│
│ │TCS   │30  │3000  │₹3,450  │₹1,03,500│+13,500│+15% │2.0%│
│ │INFY  │60  │1400  │₹1,650  │₹99,000  │+15,000│+18% │1.8%│
│ │HDFC  │40  │1800  │₹2,100  │₹84,000  │+12,000│+17% │2.2%│
│ │ITC   │100 │400   │₹450    │₹45,000  │+5,000 │+12% │4.5%│
│ │MARUTI│20  │7500  │₹8,200  │₹1,64,000│+14,000│+9%  │1.8%│
│ │BHARTI│50  │1000  │₹1,150  │₹57,500  │+7,500 │+15% │2.1%│
│ │[Show More] Total Value: ₹5,95,250                     │
│ └────────────────────────────────────────────────────────┘
│
│ PERFORMANCE CHART
│ ┌────────────────────────────────────────────────────────┐
│ │ Portfolio Value Over Time                              │
│ │              ╱╲                                         │
│ │           ╱   ╲                                        │
│ │        ╱       ╲╱                                     │
│ │     ╱  ╲                                              │
│ │  ╱     ╲                                             │
│ │                                                        │
│ │ [1M] [3M] [6M] [1Y] [All]                           │
│ └────────────────────────────────────────────────────────┘
│
```

### 2.8 Comparison Page

```
┌──────────────────────────────────────────────────────┐
│ Stock Comparison: TCS vs INFY vs HCL vs WIPRO        │
│ [Modify Selection] [Add Stock] [Remove Stock]         │
├──────────────────────────────────────────────────────┤
│
│ QUICK METRICS (4 columns)
│ ┌────────────┬────────────┬────────────┬────────────┐
│ │ TCS        │ INFY       │ HCL        │ WIPRO      │
│ ├────────────┼────────────┼────────────┼────────────┤
│ │ ₹3,450     │ ₹1,650     │ ₹1,350     │ ₹520       │
│ │ +₹85       │ -₹25       │ +₹15       │ -₹5        │
│ │ 8,60,000Cr │ 6,75,000Cr │ 2,25,000Cr │ 1,50,000Cr│
│ │ Market Cap │ Market Cap │ Market Cap │ Market Cap│
│ └────────────┴────────────┴────────────┴────────────┘
│
│ DETAILED COMPARISON TABLE
│ ┌─────────────────────────────────────────────────────┐
│ │Metric            │ TCS   │INFY  │HCL  │WIPRO │Best│
│ ├─────────────────────────────────────────────────────┤
│ │Market Cap (₹Cr)  │860000│675000│225000│150000│TCS │
│ │Revenue (₹Cr)     │180000│160000│45000 │28000 │TCS │
│ │Revenue CAGR(5Y)  │12.5% │11.2% │9.8%  │8.5%  │TCS*│
│ │PAT Margin (%)    │12.8% │14.2% │16.5% │13.2% │HCL*│
│ │ROE (%)           │15.2% │14.8% │18.3% │12.5% │HCL*│
│ │ROCE (%)          │16.8% │15.9% │17.2% │14.3% │HCL*│
│ │P/E Ratio         │28.5  │32.1  │24.5  │22.3  │WPRO│
│ │P/B Ratio         │3.2   │4.1   │2.8   │2.5   │WPRO│
│ │Debt/Equity       │0.43  │0.38  │0.52  │0.61  │INFY│
│ │Dividend Yield(%) │2.0   │1.8   │2.3   │2.5   │WPRO│
│ └─────────────────────────────────────────────────────┘
│ * Highlighted: Highest value in category
│
│ VALUATION COMPARISON (Chart)
│ ┌────────────────────────────────────────────────────┐
│ │ P/E Ratio Comparison                              │
│ │                                                    │
│ │ 35 ┤    ┌──┐                                      │
│ │ 30 ┤    │  │  ┌──┐                               │
│ │ 25 ┤ ┌──┤  │  │  │ ┌──┐                         │
│ │ 20 ┤ │  │  │  │  │ │  │ ┌──┐                   │
│ │ 15 ┤ │  │  │  │  │ │  │ │  │                  │
│ │    └─┴──┴──┴──┴──┴─┴──┴─┴──┴────────────────  │
│ │      TCS INFY HCL WIPRO                        │
│ └────────────────────────────────────────────────────┘
│
```

---

## 3. MOBILE RESPONSIVE DESIGN

### 3.1 Mobile Dashboard Layout

```
Mobile View (< 768px):
┌──────────────────────────────┐
│  ≡  Logo  │Search│👤 │🔔      │  (Top bar)
├──────────────────────────────┤
│                              │
│ Nifty 50: 23,450 (+0.85%)   │
│ Sensex: 76,850 (+1.20%)     │
│                              │
│ Portfolio Overview           │
│ Total: ₹12,50,000           │
│ Today P&L: +₹5,000 (+0.40%)  │
│                              │
│ Quick Actions:               │
│ [Add Holding] [View Portfolio]
│                              │
│ Watchlist                    │
│ TCS ₹3,450 +1.32%           │
│ INFY ₹1,650 -1.49%          │
│ RELIANCE ₹2,845 +2.85%      │
│                              │
│ [See More]                   │
│                              │
├──────────────────────────────┤
│ • Dashboard                  │  (Sidebar menu
│ • Markets                    │   when opened)
│ • Screener                   │
│ • Stocks                     │
│ • Portfolio                  │
│ • Watchlist                  │
│ • Settings                   │
└──────────────────────────────┘
```

### 3.2 Mobile Stock Detail

```
Mobile Stock Page:
┌──────────────────────────────┐
│ ← TCS (NSE: TCS)             │
├──────────────────────────────┤
│                              │
│ Price: ₹3,450                │
│ +₹85 (+1.32%)                │
│                              │
│ Score: 78/100 (Good)        │
│                              │
│ Market Cap: ₹8,60,000 Cr    │
│ P/E: 28.5                    │
│                              │
│ [Watchlist] [Portfolio] [+]  │
│                              │
│ TABS (Scrollable):           │
│ Overview | Fundamentals      │
│ Technical | News             │
│                              │
│ OVERVIEW TAB:                │
│                              │
│ Valuation                    │
│ P/E: 28.5 vs Sector: 24.3   │
│ P/B: 3.2                     │
│ EV/EBITDA: 16.5             │
│ Dividend Yield: 2.0%        │
│                              │
│ Quality Score: 78/100       │
│                              │
│ 52-Week High: ₹3,850        │
│ 52-Week Low: ₹2,850         │
│                              │
│ [View Full Analysis]         │
│                              │
└──────────────────────────────┘
```

---

## 4. DARK MODE

Dark mode should invert all colors while maintaining contrast:

```
Dark Mode Colors:
- Background: #0F1419 (very dark gray/blue)
- Surface: #1A202C (dark gray)
- Text Primary: #F3F4F6 (light gray)
- Text Secondary: #D1D5DB (medium gray)
- Accent: Same as light mode (#3B82F6, #10B981, etc)

Example Dark Card:
┌─────────────────────────────┐
│ Stock Name          ▼       │
├─────────────────────────────┤
│ Price: ₹3,450              │
│ Change: +₹85 (+1.32%)      │
│ Market Cap: 8,60,000 Cr    │
│                             │
│ [Add to Watchlist]          │
└─────────────────────────────┘
```

---

## 5. COMPONENT SPECIFICATIONS

### 5.1 Stock Card Component

```
<StockCard
  symbol="TCS"
  name="Tata Consultancy Services"
  price={3450}
  change={85}
  changePercent={1.32}
  marketCap={860000}
  peRatio={28.5}
  roe={15.2}
  score={78}
  onViewDetails={() => {}}
  onAddWatchlist={() => {}}
  onAddPortfolio={() => {}}
/>

Renders:
┌─────────────────────────────────┐
│ TCS   NSE:TCS  Sector: IT       │
│ ₹3,450  ↑ +85 (+1.32%)          │
│ Mkt Cap: 8,60,000 Cr           │
│ P/E: 28.5  ROE: 15.2%          │
│ Score: 78/100                   │
│                                 │
│ [Details] [Watchlist] [Add]    │
└─────────────────────────────────┘
```

### 5.2 Chart Component

```
<FinancialChart
  type="line" | "bar" | "area"
  data={[
    { year: 2020, value: 85200 },
    { year: 2021, value: 120000 },
    { year: 2022, value: 145000 },
    { year: 2023, value: 152500 },
    { year: 2024, value: 180000 }
  ]}
  title="Revenue Trend (FY2020-FY2024)"
  yAxisLabel="Revenue (₹ Cr)"
  metric="Revenue"
  cagr={12.5}
  showCagr={true}
/>
```

### 5.3 Table Component

```
<DataTable
  columns={[
    { key: 'symbol', label: 'Stock', width: '80px' },
    { key: 'price', label: 'Price', width: '100px', align: 'right' },
    { key: 'change', label: 'Change', width: '100px', align: 'right', type: 'change' },
    { key: 'market_cap', label: 'Market Cap', width: '120px', align: 'right' }
  ]}
  data={stocksData}
  sortable={true}
  paginated={true}
  pageSize={20}
/>
```

---

## 6. INTERACTION PATTERNS

### 6.1 Stock Search

```
1. User types in search box
   ↓
2. Autocomplete suggestions appear (after 2 chars)
   - Company names matching
   - NSE symbols matching
   - BSE codes matching
   ↓
3. User clicks a suggestion or presses Enter
   ↓
4. Navigate to stock detail page
   OR
5. Show search results page if multiple matches
```

### 6.2 Adding to Portfolio

```
Click "Add to Portfolio" button
   ↓
Modal opens with form:
- Select Portfolio (dropdown or create new)
- Enter Quantity
- Enter Buy Price
- Select Buy Date
- Add Notes (optional)
   ↓
User clicks "Add Holding"
   ↓
Modal closes
Portfolio updated
Toast notification: "Added 10 shares of TCS to Portfolio"
```

### 6.3 Setting Price Alert

```
Click "Price Alert" button
   ↓
Modal opens:
- Alert Type selector (Price Above/Below/RSI/DMA)
- Value input with currency indicator
- Notification method (Email/Push/Both)
- Frequency (Immediate/Daily digest/Weekly)
   ↓
User clicks "Create Alert"
   ↓
Alert added to system
Toast: "Alert created for TCS > ₹3,500"
```

---

## 7. DATA VISUALIZATION GUIDELINES

### 7.1 Chart Types

- **Line Charts**: Revenue/EBITDA trends, price over time
- **Bar Charts**: Quarterly comparisons, metric comparisons
- **Area Charts**: Profit/Margin trends
- **Pie/Donut Charts**: Portfolio/Sector allocation
- **Candlestick Charts**: Technical analysis (TradingView)
- **Waterfall Charts**: Cash flow analysis
- **Scatter Charts**: Valuation scatter (P/E vs Growth)

### 7.2 Color Usage

- **Gains**: Green (#10B981)
- **Losses**: Red (#EF4444)
- **Neutral**: Gray (#6B7280)
- **Charts**: Use distinct colors from palette for different data series

### 7.3 Number Formatting

```
Large Numbers:
₹50,000 Cr    (Crores for large cap)
₹50,00,000    (Indian numbering)
₹50 Lac       (For mid-range)

Decimal Places:
- Prices: 2 decimals (₹3,450.00)
- Percentages: 1-2 decimals (12.5%, 1.23%)
- Ratios: 2 decimals (P/E: 28.50)

Trends:
- Up: Green color + ↑ symbol (+12.5%)
- Down: Red color + ↓ symbol (-5.25%)
```

---

This wireframe document provides the complete visual and interaction design for the platform, ready for implementation by the development team.
