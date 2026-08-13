# Indian Stock Market Analysis Platform - System Architecture

## 1. SYSTEM ARCHITECTURE OVERVIEW

### 1.1 High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                             │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  React/Next.js Frontend (TypeScript + Tailwind CSS)      │  │
│  │  ├─ Dashboard Pages                                       │  │
│  │  ├─ Stock Detail Pages                                   │  │
│  │  ├─ Screener & Comparison Tools                         │  │
│  │  ├─ Portfolio & Watchlist Management                    │  │
│  │  └─ Admin Dashboard                                      │  │
│  └──────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                      API GATEWAY & AUTHENTICATION                │
│  ├─ JWT Token Management                                        │
│  ├─ Rate Limiting                                               │
│  ├─ Request Validation                                          │
│  └─ CORS Handling                                               │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                      BACKEND API LAYER (FastAPI)                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Microservices Architecture:                              │  │
│  │ ├─ Stock Service (search, profiles, listings)           │  │
│  │ ├─ Fundamental Analysis Service                         │  │
│  │ ├─ Technical Analysis Service                           │  │
│  │ ├─ Valuation Service                                    │  │
│  │ ├─ Portfolio Service                                    │  │
│  │ ├─ Screener Service                                     │  │
│  │ ├─ User Service (auth, preferences)                     │  │
│  │ ├─ Alert Service                                        │  │
│  │ ├─ AI Research Service                                  │  │
│  │ └─ Admin Service                                        │  │
│  └──────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                      DATA & CACHING LAYER                        │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │ Redis Cache (Session, Price Cache, Computed Metrics)     │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │ PostgreSQL Database (Primary Data Store)                 │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                   EXTERNAL DATA PROVIDERS                        │
│  ├─ NSE/BSE APIs (Real-time market data)                        │
│  ├─ Financial Data APIs (Historical prices, fundamentals)       │
│  ├─ News APIs (Market news and events)                          │
│  ├─ AI/LLM Service (Claude API for research generation)        │
│  └─ Email Service (Alerts & notifications)                      │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                    BACKGROUND WORKERS                            │
│  ├─ Data Refresh Job (Market data, prices, fundamentals)        │
│  ├─ Alert Processing Job                                        │
│  ├─ Cache Invalidation Job                                      │
│  └─ Report Generation Job                                       │
└──────────────────────────────────────────────────────────────────┘
```

### 1.2 Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | React 18+ | UI Framework |
| Frontend Framework | Next.js 14+ | Server-side rendering, API routes |
| Language (Frontend) | TypeScript | Type safety |
| Styling | Tailwind CSS | Utility-first CSS |
| Charts | TradingView Lightweight Charts | Financial charting |
| UI Components | Shadcn/ui or Material-UI | Pre-built components |
| State Management | Redux/Context API | Global state |
| HTTP Client | Axios | API communication |
| Backend | FastAPI (Python 3.11+) | High-performance API framework |
| Database | PostgreSQL 15+ | Relational database |
| Cache | Redis 7+ | In-memory caching |
| Background Jobs | Celery + Redis | Task scheduling |
| Authentication | JWT (pyjwt) | Token-based auth |
| Password Hashing | bcrypt | Secure password storage |
| Data Validation | Pydantic | API validation |
| Environment | Docker & Docker Compose | Containerization |
| Deployment | AWS/DigitalOcean/Azure | Cloud hosting |

---

## 2. DATABASE SCHEMA

### 2.1 Core Tables

#### Users Table
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(255),
    avatar_url TEXT,
    phone_number VARCHAR(20),
    location VARCHAR(255),
    
    -- Preferences
    theme VARCHAR(20) DEFAULT 'light', -- light/dark
    currency VARCHAR(3) DEFAULT 'INR',
    notification_email BOOLEAN DEFAULT TRUE,
    notification_push BOOLEAN DEFAULT FALSE,
    
    -- Account Status
    is_active BOOLEAN DEFAULT TRUE,
    is_verified BOOLEAN DEFAULT FALSE,
    is_admin BOOLEAN DEFAULT FALSE,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP,
    
    -- Data Retention
    deleted_at TIMESTAMP NULL
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
```

#### Stocks Table
```sql
CREATE TABLE stocks (
    id SERIAL PRIMARY KEY,
    
    -- Identifiers
    nse_symbol VARCHAR(20) UNIQUE NOT NULL,
    bse_code VARCHAR(20) UNIQUE,
    isin VARCHAR(12) UNIQUE NOT NULL,
    company_name VARCHAR(255) NOT NULL,
    
    -- Classification
    sector VARCHAR(100) NOT NULL,
    industry VARCHAR(100) NOT NULL,
    sub_industry VARCHAR(100),
    market_cap_category VARCHAR(20), -- Large, Mid, Small
    
    -- Indices
    nifty_50 BOOLEAN DEFAULT FALSE,
    nifty_next_50 BOOLEAN DEFAULT FALSE,
    nifty_100 BOOLEAN DEFAULT FALSE,
    nifty_200 BOOLEAN DEFAULT FALSE,
    nifty_500 BOOLEAN DEFAULT FALSE,
    sensex BOOLEAN DEFAULT FALSE,
    
    -- Company Info
    company_description TEXT,
    website VARCHAR(255),
    listed_date DATE,
    face_value DECIMAL(10, 2) DEFAULT 1.0,
    promoter_name VARCHAR(255),
    
    -- Status
    is_active BOOLEAN DEFAULT TRUE,
    is_etf BOOLEAN DEFAULT FALSE,
    is_mutual_fund BOOLEAN DEFAULT FALSE,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_stocks_nse_symbol ON stocks(nse_symbol);
CREATE INDEX idx_stocks_company_name ON stocks(company_name);
CREATE INDEX idx_stocks_sector ON stocks(sector);
CREATE INDEX idx_stocks_industry ON stocks(industry);
```

#### Price Data Table
```sql
CREATE TABLE price_data (
    id BIGSERIAL PRIMARY KEY,
    stock_id INT NOT NULL REFERENCES stocks(id),
    
    -- Date Information
    price_date DATE NOT NULL,
    time_period VARCHAR(20), -- 1D, 1W, 1M, etc
    
    -- OHLCV Data
    open_price DECIMAL(12, 2),
    high_price DECIMAL(12, 2),
    low_price DECIMAL(12, 2),
    close_price DECIMAL(12, 2),
    volume BIGINT,
    turnover DECIMAL(15, 2),
    
    -- Calculated Fields
    day_change DECIMAL(10, 4),
    day_change_percent DECIMAL(10, 4),
    
    -- 52-Week Data
    week_52_high DECIMAL(12, 2),
    week_52_low DECIMAL(12, 2),
    
    -- Data Quality
    data_source VARCHAR(50),
    is_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(stock_id, price_date, time_period)
);

CREATE INDEX idx_price_data_stock_date ON price_data(stock_id, price_date);
CREATE INDEX idx_price_data_date ON price_data(price_date);
```

#### Financial Statements Table
```sql
CREATE TABLE financial_statements (
    id SERIAL PRIMARY KEY,
    stock_id INT NOT NULL REFERENCES stocks(id),
    
    -- Period Information
    fiscal_year INT NOT NULL,
    quarter INT, -- NULL for annual, 1-4 for Q1-Q4
    statement_type VARCHAR(20), -- Annual, Quarterly
    filing_date DATE,
    
    -- P&L Data
    revenue BIGINT,
    revenue_growth_pct DECIMAL(10, 4),
    ebitda BIGINT,
    ebitda_margin DECIMAL(10, 4),
    ebit BIGINT,
    ebit_margin DECIMAL(10, 4),
    pat BIGINT, -- Profit After Tax
    pat_margin DECIMAL(10, 4),
    eps DECIMAL(12, 4),
    
    -- Other P&L Items
    interest_expense BIGINT,
    tax_expense BIGINT,
    other_income BIGINT,
    
    -- Balance Sheet
    total_assets BIGINT,
    total_equity BIGINT,
    reserves BIGINT,
    total_debt BIGINT,
    net_debt BIGINT,
    cash BIGINT,
    working_capital BIGINT,
    receivables BIGINT,
    inventory BIGINT,
    payables BIGINT,
    
    -- Cash Flow
    operating_cash_flow BIGINT,
    investing_cash_flow BIGINT,
    financing_cash_flow BIGINT,
    free_cash_flow BIGINT,
    capex BIGINT,
    
    -- Calculated Ratios
    debt_to_equity DECIMAL(10, 4),
    net_debt_to_ebitda DECIMAL(10, 4),
    current_ratio DECIMAL(10, 4),
    asset_turnover DECIMAL(10, 4),
    roe DECIMAL(10, 4),
    roce DECIMAL(10, 4),
    roic DECIMAL(10, 4),
    
    -- Data Quality
    data_source VARCHAR(50),
    is_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(stock_id, fiscal_year, quarter)
);

CREATE INDEX idx_fin_statements_stock ON financial_statements(stock_id);
CREATE INDEX idx_fin_statements_fiscal_year ON financial_statements(fiscal_year);
```

#### Valuation Metrics Table
```sql
CREATE TABLE valuation_metrics (
    id SERIAL PRIMARY KEY,
    stock_id INT NOT NULL REFERENCES stocks(id),
    
    -- Date
    metric_date DATE NOT NULL,
    
    -- Current Valuation
    current_price DECIMAL(12, 2),
    market_cap BIGINT,
    
    -- Valuation Ratios
    pe_ratio DECIMAL(10, 4),
    pb_ratio DECIMAL(10, 4),
    ev_to_ebitda DECIMAL(10, 4),
    price_to_sales DECIMAL(10, 4),
    peg_ratio DECIMAL(10, 4),
    
    -- Dividend
    dividend_yield DECIMAL(10, 4),
    dps DECIMAL(10, 4), -- Dividend Per Share
    
    -- Comparison Benchmarks
    sector_avg_pe DECIMAL(10, 4),
    sector_avg_pb DECIMAL(10, 4),
    nifty50_avg_pe DECIMAL(10, 4),
    nifty50_avg_pb DECIMAL(10, 4),
    
    -- Company Historical Averages
    company_avg_pe_5y DECIMAL(10, 4),
    company_avg_pb_5y DECIMAL(10, 4),
    
    -- Data Quality
    data_source VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(stock_id, metric_date)
);

CREATE INDEX idx_valuation_stock_date ON valuation_metrics(stock_id, metric_date);
```

#### Portfolio Table
```sql
CREATE TABLE portfolios (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    name VARCHAR(100) NOT NULL,
    description TEXT,
    portfolio_type VARCHAR(50), -- Personal, Professional
    
    -- Portfolio Metrics (calculated)
    total_investment DECIMAL(15, 2),
    current_value DECIMAL(15, 2),
    unrealized_pnl DECIMAL(15, 2),
    unrealized_pnl_pct DECIMAL(10, 4),
    
    is_public BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(user_id, name)
);

CREATE INDEX idx_portfolios_user ON portfolios(user_id);
```

#### Portfolio Holdings Table
```sql
CREATE TABLE portfolio_holdings (
    id SERIAL PRIMARY KEY,
    portfolio_id INT NOT NULL REFERENCES portfolios(id) ON DELETE CASCADE,
    stock_id INT NOT NULL REFERENCES stocks(id),
    
    -- Holdings Info
    quantity INT NOT NULL,
    buy_price DECIMAL(12, 4) NOT NULL,
    buy_date DATE NOT NULL,
    buy_value DECIMAL(15, 2), -- quantity * buy_price
    
    -- Current Status
    current_price DECIMAL(12, 2),
    current_value DECIMAL(15, 2),
    unrealized_pnl DECIMAL(15, 2),
    unrealized_pnl_pct DECIMAL(10, 4),
    
    -- Exit (if sold)
    exit_quantity INT DEFAULT 0,
    sell_price DECIMAL(12, 4),
    sell_date DATE,
    sell_value DECIMAL(15, 2),
    realized_pnl DECIMAL(15, 2),
    
    -- Notes
    notes TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(portfolio_id, stock_id)
);

CREATE INDEX idx_holdings_portfolio ON portfolio_holdings(portfolio_id);
CREATE INDEX idx_holdings_stock ON portfolio_holdings(stock_id);
```

#### Watchlist Table
```sql
CREATE TABLE watchlists (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    name VARCHAR(100) NOT NULL,
    description TEXT,
    is_default BOOLEAN DEFAULT FALSE,
    sort_order INT,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(user_id, name)
);

CREATE INDEX idx_watchlists_user ON watchlists(user_id);
```

#### Watchlist Items Table
```sql
CREATE TABLE watchlist_items (
    id SERIAL PRIMARY KEY,
    watchlist_id INT NOT NULL REFERENCES watchlists(id) ON DELETE CASCADE,
    stock_id INT NOT NULL REFERENCES stocks(id),
    
    added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    notes TEXT,
    
    UNIQUE(watchlist_id, stock_id)
);

CREATE INDEX idx_watchlist_items_watchlist ON watchlist_items(watchlist_id);
```

#### Price Alerts Table
```sql
CREATE TABLE price_alerts (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    stock_id INT NOT NULL REFERENCES stocks(id),
    
    -- Alert Type
    alert_type VARCHAR(50), -- price_above, price_below, rsi, dma, high_low, result
    
    -- Condition
    condition_value DECIMAL(12, 4),
    condition_operator VARCHAR(20), -- >, <, =, >=, <=
    condition_secondary_value DECIMAL(12, 4), -- For ranges
    
    -- Status
    is_active BOOLEAN DEFAULT TRUE,
    triggered_at TIMESTAMP,
    trigger_count INT DEFAULT 0,
    
    -- Settings
    notify_email BOOLEAN DEFAULT TRUE,
    notify_push BOOLEAN DEFAULT FALSE,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_alerts_user ON price_alerts(user_id);
CREATE INDEX idx_alerts_stock ON price_alerts(stock_id);
CREATE INDEX idx_alerts_active ON price_alerts(is_active);
```

#### Investment Journal Table
```sql
CREATE TABLE investment_journal (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    stock_id INT NOT NULL REFERENCES stocks(id),
    
    -- Entry Type
    entry_type VARCHAR(50), -- buy, sell, review, target_update
    
    -- Entry Details
    entry_date DATE NOT NULL,
    entry_title VARCHAR(255),
    entry_content TEXT,
    
    -- Investment Thesis
    investment_thesis TEXT,
    target_price DECIMAL(12, 4),
    stop_loss DECIMAL(12, 4),
    expected_return_pct DECIMAL(10, 4),
    holding_period_months INT,
    
    -- Risk Analysis
    key_risks TEXT,
    key_catalysts TEXT,
    
    -- Outcome (after selling/closing)
    actual_outcome TEXT,
    thesis_correct BOOLEAN,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_journal_user ON investment_journal(user_id);
CREATE INDEX idx_journal_stock ON investment_journal(stock_id);
```

#### News & Events Table
```sql
CREATE TABLE news_events (
    id SERIAL PRIMARY KEY,
    stock_id INT NOT NULL REFERENCES stocks(id),
    
    -- News Info
    news_date DATE NOT NULL,
    headline VARCHAR(500) NOT NULL,
    summary TEXT,
    full_content TEXT,
    
    -- Classification
    news_category VARCHAR(50), -- Results, Orders, Management, Corporate, Regulatory, M&A, Rating
    news_sentiment VARCHAR(20), -- Positive, Neutral, Negative
    
    -- Source
    source_name VARCHAR(100),
    source_url TEXT,
    
    -- Processing
    is_fabricated BOOLEAN DEFAULT FALSE,
    is_verified BOOLEAN DEFAULT FALSE,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    published_at DATE
);

CREATE INDEX idx_news_stock_date ON news_events(stock_id, news_date);
CREATE INDEX idx_news_category ON news_events(news_category);
```

#### Corporate Actions Table
```sql
CREATE TABLE corporate_actions (
    id SERIAL PRIMARY KEY,
    stock_id INT NOT NULL REFERENCES stocks(id),
    
    -- Action Details
    action_type VARCHAR(50), -- dividend, bonus, split, rights, buyback, merger, demerger
    announcement_date DATE,
    ex_date DATE,
    record_date DATE,
    payment_date DATE,
    
    -- Action Specifics
    value_per_share DECIMAL(12, 4),
    ratio VARCHAR(20), -- For split/bonus
    description TEXT,
    
    -- Status
    is_upcoming BOOLEAN,
    is_completed BOOLEAN,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_corporate_actions_stock ON corporate_actions(stock_id);
```

#### Shareholding Table
```sql
CREATE TABLE shareholding (
    id SERIAL PRIMARY KEY,
    stock_id INT NOT NULL REFERENCES stocks(id),
    
    -- Period
    quarter INT,
    fiscal_year INT,
    as_of_date DATE NOT NULL,
    
    -- Shareholding %
    promoter_holding DECIMAL(10, 4),
    promoter_pledge DECIMAL(10, 4),
    fii_holding DECIMAL(10, 4),
    dii_holding DECIMAL(10, 4),
    public_holding DECIMAL(10, 4),
    
    -- Change Tracking
    promoter_holding_change DECIMAL(10, 4), -- vs previous period
    fii_holding_change DECIMAL(10, 4),
    dii_holding_change DECIMAL(10, 4),
    
    is_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(stock_id, as_of_date)
);

CREATE INDEX idx_shareholding_stock ON shareholding(stock_id);
```

#### Quality Score Table
```sql
CREATE TABLE quality_scores (
    id SERIAL PRIMARY KEY,
    stock_id INT NOT NULL REFERENCES stocks(id),
    
    -- Score Date
    score_date DATE NOT NULL,
    
    -- Component Scores (0-100)
    roe_score INT,
    roce_score INT,
    roic_score INT,
    debt_score INT,
    interest_coverage_score INT,
    profit_growth_score INT,
    revenue_growth_score INT,
    cash_flow_quality_score INT,
    margin_stability_score INT,
    dividend_history_score INT,
    
    -- Overall Score
    overall_score INT,
    score_rating VARCHAR(20), -- Excellent, Good, Average, Weak, Poor
    score_explanation TEXT,
    
    -- Data Quality
    is_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(stock_id, score_date)
);
```

#### Investment Score Table
```sql
CREATE TABLE investment_scores (
    id SERIAL PRIMARY KEY,
    stock_id INT NOT NULL REFERENCES stocks(id),
    
    -- Score Date
    score_date DATE NOT NULL,
    
    -- Component Scores (0-100) with Weights
    fundamentals_score INT, -- 30% weight
    growth_score INT, -- 20% weight
    valuation_score INT, -- 20% weight
    quality_score INT, -- 15% weight
    technical_score INT, -- 10% weight
    dividend_score INT, -- 5% weight
    
    -- Overall Score
    overall_score INT, -- Weighted average
    score_category VARCHAR(20), -- Strong(80-100), Good(65-79), Neutral(50-64), Weak(35-49), High Risk(<35)
    
    -- Additional Context
    key_strengths TEXT,
    key_concerns TEXT,
    disclaimer TEXT,
    
    is_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(stock_id, score_date)
);
```

#### Audit & Admin Table
```sql
CREATE TABLE audit_log (
    id BIGSERIAL PRIMARY KEY,
    user_id INT REFERENCES users(id),
    action VARCHAR(100),
    entity_type VARCHAR(50),
    entity_id INT,
    changes JSONB,
    ip_address VARCHAR(50),
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_audit_log_user ON audit_log(user_id);
CREATE INDEX idx_audit_log_created_at ON audit_log(created_at);
```

---

## 3. API ARCHITECTURE

### 3.1 API Structure

```
/api/v1/
├── auth/
│   ├── POST   /register                 # Register new user
│   ├── POST   /login                    # Login
│   ├── POST   /refresh                  # Refresh token
│   ├── POST   /logout                   # Logout
│   ├── POST   /forgot-password          # Request password reset
│   └── POST   /reset-password           # Reset password
│
├── users/
│   ├── GET    /me                       # Get current user
│   ├── PUT    /me                       # Update profile
│   ├── DELETE /me                       # Delete account
│   ├── PUT    /preferences              # Update theme, currency, etc
│   ├── GET    /watchlists               # List all watchlists
│   └── GET    /portfolios               # List all portfolios
│
├── stocks/
│   ├── GET    /                         # List all stocks (paginated)
│   ├── GET    /search                   # Search stocks
│   ├── GET    /{id}                     # Get stock details
│   ├── GET    /{id}/overview            # Basic info & current data
│   ├── GET    /{id}/fundamentals        # Fundamentals data
│   ├── GET    /{id}/financials          # Financial statements
│   ├── GET    /{id}/valuation           # Valuation metrics
│   ├── GET    /{id}/technical           # Technical data & indicators
│   ├── GET    /{id}/shareholding        # Shareholding pattern
│   ├── GET    /{id}/corporate-actions   # Dividend, bonus, etc
│   ├── GET    /{id}/news                # Company news
│   ├── GET    /{id}/results             # Quarterly results
│   ├── GET    /{id}/quality-score       # Quality analysis
│   ├── GET    /{id}/investment-score    # Investment score
│   ├── GET    /{id}/peers               # Peer comparison data
│   ├── GET    /{id}/price-history       # Price data
│   └── GET    /{id}/research-report     # Generate AI research
│
├── screener/
│   ├── GET    /conditions               # Available screening conditions
│   ├── POST   /filter                   # Apply screening filters
│   ├── POST   /saved-screens            # Save screening criteria
│   ├── GET    /saved-screens            # List saved screens
│   ├── DELETE /saved-screens/{id}       # Delete saved screen
│   └── POST   /export                   # Export screener results
│
├── comparison/
│   ├── POST   /                         # Compare multiple stocks
│   └── GET    /metrics                  # Available comparison metrics
│
├── portfolio/
│   ├── POST   /                         # Create portfolio
│   ├── GET    /                         # List portfolios
│   ├── GET    /{id}                     # Get portfolio details
│   ├── PUT    /{id}                     # Update portfolio
│   ├── DELETE /{id}                     # Delete portfolio
│   ├── POST   /{id}/holdings            # Add holding
│   ├── PUT    /{id}/holdings/{holding_id} # Update holding
│   ├── DELETE /{id}/holdings/{holding_id} # Remove holding
│   ├── GET    /{id}/performance         # Portfolio performance analysis
│   ├── GET    /{id}/allocation          # Sector & market-cap allocation
│   └── GET    /{id}/xirr                # XIRR calculation
│
├── watchlist/
│   ├── POST   /                         # Create watchlist
│   ├── GET    /                         # List watchlists
│   ├── GET    /{id}                     # Get watchlist details
│   ├── PUT    /{id}                     # Update watchlist
│   ├── DELETE /{id}                     # Delete watchlist
│   ├── POST   /{id}/items               # Add stock to watchlist
│   ├── DELETE /{id}/items/{stock_id}    # Remove stock from watchlist
│   └── GET    /{id}/performance         # Watchlist performance
│
├── alerts/
│   ├── POST   /                         # Create alert
│   ├── GET    /                         # List alerts
│   ├── PUT    /{id}                     # Update alert
│   ├── DELETE /{id}                     # Delete alert
│   ├── PUT    /{id}/toggle              # Enable/disable alert
│   └── GET    /triggered                # Get triggered alerts
│
├── journal/
│   ├── POST   /                         # Create journal entry
│   ├── GET    /                         # List entries
│   ├── GET    /{id}                     # Get entry details
│   ├── PUT    /{id}                     # Update entry
│   ├── DELETE /{id}                     # Delete entry
│   └── GET    /stock/{stock_id}         # Get entries for stock
│
├── market/
│   ├── GET    /indices                  # Market indices (Nifty, Sensex)
│   ├── GET    /breadth                  # Market breadth data
│   ├── GET    /movers                   # Top gainers/losers
│   └── GET    /volume-leaders           # Volume leaders
│
├── reports/
│   ├── POST   /generate                 # Generate research report
│   ├── GET    /{id}                     # Get generated report
│   ├── POST   /{id}/export              # Export report (PDF/Excel)
│   └── DELETE /{id}                     # Delete report
│
└── admin/
    ├── GET    /users                    # List users
    ├── GET    /users/{id}               # Get user details
    ├── PUT    /users/{id}               # Update user
    ├── DELETE /users/{id}               # Delete user
    ├── GET    /stocks                   # List stocks
    ├── POST   /stocks                   # Add stock
    ├── PUT    /stocks/{id}              # Update stock
    ├── DELETE /stocks/{id}              # Delete stock
    ├── GET    /data-status              # Data provider status
    ├── POST   /data-refresh             # Trigger data refresh
    ├── GET    /system-logs              # System logs
    └── GET    /health                   # System health check
```

### 3.2 Request/Response Format

```json
// Success Response
{
  "status": "success",
  "data": { /* response data */ },
  "metadata": {
    "timestamp": "2024-01-15T10:30:00Z",
    "version": "1.0"
  }
}

// Error Response
{
  "status": "error",
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid parameters",
    "details": [
      {
        "field": "pe_ratio",
        "message": "Must be greater than 0"
      }
    ]
  },
  "metadata": {
    "timestamp": "2024-01-15T10:30:00Z",
    "version": "1.0"
  }
}

// Paginated Response
{
  "status": "success",
  "data": [ /* array of items */ ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 1250,
    "pages": 63
  },
  "metadata": {
    "timestamp": "2024-01-15T10:30:00Z",
    "version": "1.0"
  }
}
```

---

## 4. FRONTEND ARCHITECTURE

### 4.1 Page Structure & Layout

```
App
├── Layouts
│   ├── MainLayout (with sidebar)
│   ├── AuthLayout (for login/register)
│   └── AdminLayout
│
├── Pages
│   ├── Auth
│   │   ├── Login
│   │   ├── Register
│   │   └── ForgotPassword
│   │
│   ├── Dashboard
│   │   ├── MarketOverview
│   │   ├── UserPortfolio
│   │   ├── Watchlist
│   │   ├── Alerts
│   │   └── QuickStats
│   │
│   ├── Markets
│   │   ├── Indices
│   │   ├── Gainers/Losers
│   │   ├── Volume Leaders
│   │   └── Breadth Indicators
│   │
│   ├── Stocks
│   │   ├── StockSearch
│   │   ├── StockDetail
│   │   │   ├── Overview Tab
│   │   │   ├── Fundamentals Tab
│   │   │   ├── Financials Tab
│   │   │   ├── Technical Tab
│   │   │   ├── Valuation Tab
│   │   │   ├── Shareholding Tab
│   │   │   ├── Corporate Actions Tab
│   │   │   ├── News Tab
│   │   │   ├── AI Research Tab
│   │   │   ├── Peer Comparison Tab
│   │   │   └── Risks Tab
│   │   └── StockComparison
│   │
│   ├── Screener
│   │   ├── ScreenerBuilder
│   │   ├── ScreenerResults
│   │   └── SavedScreens
│   │
│   ├── Portfolio
│   │   ├── PortfolioList
│   │   ├── PortfolioDetail
│   │   ├── PortfolioPerformance
│   │   ├── PortfolioAllocation
│   │   └── AddHolding
│   │
│   ├── Watchlist
│   │   ├── WatchlistList
│   │   ├── WatchlistDetail
│   │   └── AddToWatchlist
│   │
│   ├── Alerts
│   │   ├── AlertList
│   │   ├── CreateAlert
│   │   └── TriggeredAlerts
│   │
│   ├── Journal
│   │   ├── JournalList
│   │   ├── JournalEntry
│   │   └── JournalStats
│   │
│   ├── Research
│   │   ├── ResearchReports
│   │   ├── ReportGeneration
│   │   └── ReportViewer
│   │
│   ├── Settings
│   │   ├── Profile
│   │   ├── Preferences
│   │   └── Security
│   │
│   └── Admin
│       ├── Dashboard
│       ├── UserManagement
│       ├── StockManagement
│       ├── DataStatus
│       └── SystemLogs
│
└── Components
    ├── Navigation
    │   ├── Sidebar
    │   ├── TopBar
    │   └── Breadcrumbs
    │
    ├── Common
    │   ├── Card
    │   ├── Table
    │   ├── Chart
    │   ├── Modal
    │   ├── Loader
    │   ├── NoData
    │   └── DataRefreshBadge
    │
    ├── Stock
    │   ├── StockHeader
    │   ├── PriceCard
    │   ├── ValuationMetrics
    │   ├── FundamentalMetrics
    │   ├── FinancialCharts
    │   ├── TechnicalChart
    │   ├── NewsCard
    │   └── NewsTablet
    │
    ├── Screener
    │   ├── FilterBuilder
    │   ├── ConditionRow
    │   ├── ResultsTable
    │   └── ExportOptions
    │
    ├── Portfolio
    │   ├── PortfolioHeader
    │   ├── HoldingsList
    │   ├── AllocationChart
    │   ├── PerformanceChart
    │   └── AddHoldingForm
    │
    └── Forms
        ├── LoginForm
        ├── RegisterForm
        ├── AlertForm
        ├── JournalForm
        └── ScreenerForm
```

### 4.2 Component Hierarchy Example

```
StockDetail (Page)
├── StockHeader (Name, Symbol, Price)
├── QuickStatsCards (Current Price, Change, Market Cap, etc)
├── StockTabs
│   ├── OverviewTab
│   │   ├── ValuationMetricsCard
│   │   ├── QualityScoreCard
│   │   ├── InvestmentScoreCard
│   │   └── KeyMetricsCard
│   │
│   ├── FundamentalsTab
│   │   ├── RevenueGrowthChart
│   │   ├── ProfitabilityChart
│   │   ├── ROEROCEChart
│   │   ├── FundamentalTable
│   │   └── CAGRAnalysis
│   │
│   ├── TechnicalTab
│   │   ├── InteractiveChart (TradingView)
│   │   ├── TechnicalIndicators
│   │   ├── TechnicalSummary
│   │   ├── SupportResistanceCard
│   │   └── IndicatorSettings
│   │
│   └── NewsTab
│       ├── NewsList
│       ├── NewsFilter
│       └── NewsCard (repeated)
│
├── ActionButtons
│   ├── AddToWatchlist
│   ├── AddToPortfolio
│   ├── SetAlert
│   └── GenerateReport
│
└── RelatedStocks
    └── PeerComparison
```

---

## 5. DATA PROVIDER INTEGRATION PLAN

### 5.1 Data Provider Architecture

```
┌─────────────────────────────────────────────────────────┐
│          Data Provider Abstraction Layer                │
│  (Allows switching providers without code change)       │
└─────────────────────────────────────────────────────────┘
         ↓
├─ Market Data Provider (Real-time prices)
│  ├─ NSE Official API
│  ├─ BSE Official API
│  └─ Third-party aggregator (Finnhub, Alpha Vantage)
│
├─ Financial Data Provider (Fundamentals)
│  ├─ Stock Exchange Filings (SEBI)
│  ├─ Company Websites
│  └─ Third-party financial APIs
│
├─ News & Events Provider
│  ├─ Financial News APIs
│  ├─ Company Press Releases
│  └─ News Aggregators
│
├─ Technical Analysis Data
│  ├─ Historical OHLCV data
│  └─ Technical indicators (calculated)
│
└─ Alternative Data
   ├─ Promoter transactions
   ├─ Insider trading data
   └─ Regulatory filings
```

### 5.2 Data Refresh Strategy

```python
# Refresh Schedule
Market Data (Prices):
  - During market hours: Every 5 minutes
  - After market hours: Once daily
  - Historical data: On demand

Financial Statements:
  - After quarterly results: Within 1 day
  - After annual results: Within 1 day
  - Historical: Weekly sync

News & Events:
  - Every 30 minutes
  - On demand when stock detail page loaded

Calculated Metrics:
  - Valuation metrics: Daily EOD
  - Quality/Investment scores: Daily/Weekly
  - Growth analysis: After new financial data

Watchlist Data:
  - Every 1 minute for active users
  - Cached aggressively
```

### 5.3 Data Validation Rules

```
Price Data:
  - High >= Low >= Close >= Open (or vice versa)
  - Volume > 0
  - Previous close must match current session's open
  - No price more than 20% different from previous close (without news event)

Financial Data:
  - Revenue > 0
  - Profit < Revenue
  - Total Assets = Equity + Liabilities
  - Debt values non-negative
  - Cash flow sums reasonable

Valuation Metrics:
  - P/E calculated from current price and EPS
  - P/B calculated from current price and Book Value
  - All ratios reasonable (P/E < 100, P/B < 10, etc)
```

---

## 6. SECURITY ARCHITECTURE

### 6.1 Authentication & Authorization

```
Authentication Flow:
1. User Login (email + password)
2. Backend validates credentials
3. Generate JWT token with user ID, role, permissions
4. Return refresh token (long-lived, stored in httpOnly cookie)
5. Access token (short-lived, in memory)
6. All API calls include Authorization: Bearer <token>
7. Token refresh before expiry

Authorization Levels:
- Public: Anyone can access (Screener, Stock pages)
- Authenticated: Logged-in users (Portfolio, Watchlist)
- Admin: Admin users (User management, data management)

JWT Claims:
{
  "sub": user_id,
  "email": user_email,
  "role": "user|admin",
  "permissions": ["portfolio_read", "portfolio_write", ...],
  "iat": issued_at,
  "exp": expiration_time
}
```

### 6.2 Data Protection

```
Passwords:
- Hash with bcrypt (cost factor: 12)
- Never store plaintext passwords
- Require: min 8 chars, 1 uppercase, 1 number, 1 special

API Keys & Secrets:
- Store in environment variables
- Never commit to git
- Use AWS Secrets Manager or similar
- Rotate quarterly

Financial Data:
- Validate all data before storing
- Audit log all modifications
- Versioning for historical data
- Encryption for sensitive fields (if needed)

User Data:
- Encrypt sensitive fields (phone, SSN if stored)
- GDPR compliant data deletion
- User consent for data collection
```

### 6.3 API Security

```
Rate Limiting:
- 100 requests per minute per user (authenticated)
- 20 requests per minute per IP (anonymous)
- 10 requests per second for bulk operations

Input Validation:
- Validate all request parameters
- Check data types, ranges, lengths
- Sanitize strings to prevent SQL injection
- Validate JSON schema

CORS Configuration:
- Only allow requests from known domains
- Specific methods: GET, POST, PUT, DELETE
- Credentials: include for same-origin only

CSRF Protection:
- CSRF token for state-changing operations
- Verify referer header
- SameSite cookie attribute

HTTPS:
- All endpoints over HTTPS
- SSL/TLS 1.2+
- Certificate pinning for mobile apps (if applicable)
```

### 6.4 Audit Logging

```
Log All:
- User login/logout
- Data access (stocks, portfolios)
- Portfolio modifications
- Alert creations/triggers
- Admin actions
- API errors
- Failed authentication attempts

Log Fields:
{
  "timestamp": ISO 8601,
  "user_id": user_id,
  "action": action_name,
  "entity": entity_type,
  "entity_id": entity_id,
  "old_value": previous_value,
  "new_value": new_value,
  "ip_address": ip,
  "user_agent": user_agent,
  "status": success|failure,
  "error_message": if failed
}

Retention:
- Keep for 2 years
- Immutable logs (append-only)
- Regular backups
```

---

## 7. DEPLOYMENT ARCHITECTURE

### 7.1 Infrastructure

```
┌─────────────────────────────────────────────────────┐
│              Cloud Provider (AWS/Azure/DO)          │
├─────────────────────────────────────────────────────┤
│
├─ Frontend Hosting
│  └─ CDN + Static hosting (S3 + CloudFront / Vercel)
│
├─ Application Servers
│  ├─ Docker container running FastAPI
│  ├─ Auto-scaling based on load
│  └─ Load balancer (ALB/NLB)
│
├─ Database
│  ├─ PostgreSQL managed instance (RDS)
│  ├─ Read replicas for analytics queries
│  ├─ Automated backups
│  └─ Point-in-time recovery
│
├─ Caching Layer
│  └─ Redis managed instance (ElastiCache)
│
├─ Background Jobs
│  ├─ Celery workers
│  ├─ Redis as message broker
│  └─ Scheduler (Celery Beat)
│
├─ Monitoring
│  ├─ CloudWatch logs
│  ├─ Error tracking (Sentry)
│  ├─ Performance monitoring (New Relic/DataDog)
│  └─ Uptime monitoring
│
└─ Backups & DR
   ├─ Daily snapshots
   ├─ Cross-region backup
   └─ Recovery procedures documented
```

### 7.2 Docker Setup

```dockerfile
# Backend Dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]

# Frontend Dockerfile
FROM node:18-alpine as builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/.next /app/.next
COPY --from=builder /app/node_modules /app/node_modules
COPY --from=builder /app/package*.json ./
EXPOSE 3000
CMD ["npm", "start"]
```

---

## 8. DEVELOPMENT ROADMAP

### Phase 1: Foundation (Weeks 1-4)
**Goal: Core infrastructure and stock dashboard**

Week 1-2:
- [ ] Project setup (Next.js, FastAPI, PostgreSQL)
- [ ] Database schema creation and migrations
- [ ] Docker setup and local development environment
- [ ] Authentication system (JWT, login/register)

Week 3-4:
- [ ] Stock table and data ingestion
- [ ] Stock search API and autocomplete
- [ ] Basic stock detail page layout
- [ ] Price data API and current price display
- [ ] Basic market overview dashboard

**Deliverable:** Core platform with stock search and basic dashboard

### Phase 2: Stock Analysis (Weeks 5-8)
**Goal: Comprehensive stock analysis features**

Week 5-6:
- [ ] Fundamental analysis data structure
- [ ] Financial statements display (P&L, Balance Sheet, Cash Flow)
- [ ] Revenue/EBITDA/PAT CAGR calculations
- [ ] Ratio calculations (ROE, ROCE, D/E, etc)

Week 7-8:
- [ ] Valuation metrics display
- [ ] Quality score calculation (0-100)
- [ ] Peer comparison functionality
- [ ] Corporate actions tracking
- [ ] Shareholding pattern display

**Deliverable:** Complete fundamental and valuation analysis

### Phase 3: Technical Analysis (Weeks 9-11)
**Goal: Technical analysis and charting**

Week 9-10:
- [ ] Integrate TradingView Lightweight Charts
- [ ] OHLCV data display for multiple timeframes
- [ ] SMA, EMA indicators
- [ ] RSI, MACD, Bollinger Bands
- [ ] Volume profile

Week 11:
- [ ] Support/Resistance level calculation/display
- [ ] Technical summary (Bullish/Neutral/Bearish)
- [ ] Indicator customization
- [ ] Save chart preferences

**Deliverable:** Professional interactive charting

### Phase 4: Screening & Portfolio (Weeks 12-15)
**Goal: Powerful screener and portfolio management**

Week 12-13:
- [ ] Screener filter builder UI
- [ ] Multi-condition filtering backend
- [ ] Screening results display and export
- [ ] Save screening criteria

Week 14-15:
- [ ] Portfolio creation and management
- [ ] Holdings tracking (buy price, quantity, date)
- [ ] P&L calculations (realized/unrealized)
- [ ] Portfolio allocation charts (sector, market-cap)
- [ ] XIRR calculation

**Deliverable:** Advanced stock screener + portfolio tracker

### Phase 5: Additional Features (Weeks 16-18)
**Goal: Watchlists, alerts, journal, and reports**

Week 16:
- [ ] Watchlist creation and management
- [ ] Multiple watchlists support
- [ ] Watchlist performance tracking

Week 17:
- [ ] Price alerts (price above/below, RSI, DMA)
- [ ] Alert triggering and notifications
- [ ] Triggered alerts dashboard

Week 18:
- [ ] Investment journal (buy/sell entries, thesis tracking)
- [ ] Journal-stock linking and outcome tracking
- [ ] Research report generation (AI)
- [ ] Report export (PDF, Excel)

**Deliverable:** Complete user tools for tracking and research

### Phase 6: AI & Advanced (Weeks 19-20)
**Goal: AI research assistant and advanced features**

Week 19:
- [ ] Anthropic Claude API integration
- [ ] Business overview generation
- [ ] Investment thesis generation
- [ ] Risk analysis generation
- [ ] Bull/Base/Bear case generation
- [ ] Fact vs AI interpretation labeling

Week 20:
- [ ] News integration and categorization
- [ ] Quarterly results analysis
- [ ] Growth analysis charts
- [ ] Investment score calculation (0-100)

**Deliverable:** AI-powered research insights

### Phase 7: Polish & Production (Weeks 21-24)
**Goal: Polish, testing, security, deployment**

Week 21:
- [ ] Performance optimization
- [ ] Caching strategies (Redis)
- [ ] Database query optimization
- [ ] Frontend bundle optimization

Week 22:
- [ ] Comprehensive testing (unit, integration, e2e)
- [ ] Security audit and fixes
- [ ] Data validation hardening
- [ ] Error handling and logging

Week 23:
- [ ] Admin dashboard completion
- [ ] User management features
- [ ] Data provider status monitoring
- [ ] System health checks

Week 24:
- [ ] Production deployment preparation
- [ ] User documentation
- [ ] Admin documentation
- [ ] Monitoring and alerting setup
- [ ] Initial user onboarding

**Deliverable:** Production-ready platform

---

## 9. SUCCESS METRICS

### Technical Metrics
- Page load time < 2 seconds (desktop) < 3 seconds (mobile)
- 99.5% uptime SLA
- All data within 15 minutes of market close
- Database query response < 200ms
- Search results in < 500ms

### User Experience Metrics
- User retention rate > 40% monthly
- Average session duration > 10 minutes
- Task completion rates > 80%
- Error rate < 0.1%

### Business Metrics
- Support ticket response < 24 hours
- Bug fix time < 48 hours
- Feature release cycle < 2 weeks
- User satisfaction score > 4.0/5

---

## 10. RISK MITIGATION

### Data Quality Risks
- **Risk:** Incorrect financial data could mislead investors
- **Mitigation:** 
  - Data validation rules before storage
  - Regular reconciliation with official sources
  - Clear data freshness indicators
  - Audit trail for all data modifications

### Performance Risks
- **Risk:** Slow performance under high load
- **Mitigation:**
  - Aggressive caching strategy
  - Database query optimization
  - CDN for frontend assets
  - Load testing before production

### Security Risks
- **Risk:** User data breach or unauthorized access
- **Mitigation:**
  - Regular security audits
  - Penetration testing
  - Rate limiting and DDoS protection
  - Encryption at rest and in transit

### Regulatory Risks
- **Risk:** Non-compliance with financial regulations
- **Mitigation:**
  - Clear disclaimers on investment advice
  - Secure handling of personal information
  - Regular compliance review
  - Legal consultation for new features

### Data Provider Risks
- **Risk:** Data provider API downtime or changes
- **Mitigation:**
  - Multiple data provider integrations
  - Data caching to handle outages
  - Monitoring for provider status changes
  - Fallback options
  - Clear communication to users about data gaps

---

This architecture provides a solid foundation for building a professional-grade Indian stock market platform. The modular design allows for incremental development and easy scaling as requirements grow.
