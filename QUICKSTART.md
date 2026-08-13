# Indian Stock Market Platform - Quick Start Guide

## 📋 Project Overview

A professional, production-grade Indian stock market research and analysis platform built for serious investors.

**Key Stats:**
- 30 Major Features
- Complete Financial Analysis
- AI-Powered Research
- Real-time Portfolio Tracking
- Advanced Stock Screening
- Full India NSE/BSE Coverage

---

## 🚀 Quick Start (5 Steps)

### Step 1: Clone Repository
```bash
git clone https://github.com/yourusername/india-stock-market-platform.git
cd india-stock-market-platform
```

### Step 2: Copy Environment Files
```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local

# Edit .env files with your values:
# - Database credentials
# - API keys (Anthropic, NSE, etc)
# - JWT secret
# - Email configuration
```

### Step 3: Start Docker Containers
```bash
docker-compose up -d

# Wait for services to be healthy (~30 seconds)
docker-compose ps
```

### Step 4: Initialize Database
```bash
# Run migrations
docker exec ismp_backend alembic upgrade head

# Seed initial stock data
docker exec ismp_backend python scripts/seed_stocks.py
```

### Step 5: Access Application
```
Frontend:  http://localhost:3000
Backend:   http://localhost:8000
API Docs:  http://localhost:8000/api/docs
Admin:     http://localhost:3000/admin
```

---

## 📁 Architecture at a Glance

```
┌─────────────────────────────────────────────────────┐
│         React/Next.js Frontend (Port 3000)          │
├─────────────────────────────────────────────────────┤
            ↓
┌─────────────────────────────────────────────────────┐
│       FastAPI Backend (Port 8000) - Microservices   │
├─────────────────────────────────────────────────────┤
            ↓ ↓
    ┌───────────────────┬────────────────┐
    ↓                   ↓                ↓
PostgreSQL Database   Redis Cache    External APIs
(Primary Data)     (Performance)    (Market Data)
```

---

## 🔑 Core Architecture Decisions

| Component | Technology | Why |
|-----------|-----------|-----|
| Frontend | Next.js + React + TypeScript | Server-side rendering, API routes, fast development |
| Backend | FastAPI + Python | High performance, built-in async, excellent for financial calculations |
| Database | PostgreSQL | ACID compliance, JSON support, excellent for financial data |
| Cache | Redis | Sub-millisecond performance, session management |
| Charts | TradingView Lightweight | Professional quality, highly customizable |
| Auth | JWT + httpOnly Cookies | Stateless, secure, industry standard |
| AI | Claude API (Anthropic) | Latest models, excellent reasoning for financial analysis |
| Hosting | Docker + Cloud (AWS/Azure) | Scalable, reproducible, easy deployment |

---

## 📊 Database Schema Summary

**11 Core Tables:**
1. `users` - User accounts and preferences
2. `stocks` - Stock master data (NSE/BSE)
3. `price_data` - OHLCV historical data
4. `financial_statements` - Income statements (P&L)
5. `valuation_metrics` - P/E, P/B, EV/EBITDA, etc
6. `portfolios` - User portfolios
7. `portfolio_holdings` - Individual holdings
8. `watchlists` - Saved watchlists
9. `price_alerts` - Price and technical alerts
10. `investment_journal` - User investment tracking
11. `news_events` - Company news and events
12. `corporate_actions` - Dividend, bonus, split history
13. `shareholding` - Promoter, FII, DII patterns
14. `quality_scores` - Computed quality metrics (0-100)
15. `investment_scores` - Overall investment score (0-100)

**Plus Admin & Audit tables for comprehensive tracking**

---

## 🎯 API Architecture

### Base URL
```
http://localhost:8000/api/v1
```

### Main Endpoints (45+ in total)

```
Authentication:
  POST   /auth/register         - Register new user
  POST   /auth/login            - Login
  POST   /auth/refresh          - Refresh token

Stocks:
  GET    /stocks/search         - Search stocks
  GET    /stocks/{id}           - Get stock details
  GET    /stocks/{id}/technical - Technical data
  GET    /stocks/{id}/research  - AI research report

Screener:
  POST   /screener/filter       - Apply filters (powerful!)
  POST   /screener/saved        - Save screens

Portfolio:
  GET    /portfolio/            - List portfolios
  POST   /portfolio/            - Create portfolio
  POST   /portfolio/{id}/holdings - Add holding

Watchlist:
  GET    /watchlist/            - List watchlists
  POST   /watchlist/            - Create watchlist

Alerts:
  POST   /alerts/               - Create price alert
  GET    /alerts/triggered      - Check triggered alerts

Reports:
  POST   /reports/generate      - Generate research report
  GET    /reports/{id}          - View report
  POST   /reports/{id}/export   - Export (PDF/Excel)
```

---

## 🎨 Frontend Structure

### Main Pages

| Page | Purpose | Key Features |
|------|---------|--------------|
| `/` | Dashboard | Market overview, portfolio summary, watchlist |
| `/stocks/[symbol]` | Stock Detail | Complete analysis across 10+ tabs |
| `/screener` | Stock Screener | Filter by 20+ conditions, save screens |
| `/portfolio` | Portfolio View | Holdings, P&L, allocation, XIRR |
| `/watchlist` | Watchlist | Track multiple watchlists |
| `/alerts` | Price Alerts | Set and manage alerts |
| `/journal` | Investment Log | Track buy/sell decisions |
| `/research` | AI Research | Generated reports and analysis |
| `/admin` | Admin Panel | User/stock/data management |

### Key Components (30+)

```
Stock-specific:
  - StockHeader (price, change, score)
  - ValuationMetrics (P/E, P/B, etc)
  - FundamentalChart (revenue, EBITDA trends)
  - TechnicalChart (candlesticks + indicators)
  - NewsCard (company news)

Portfolio:
  - PortfolioHeader (summary)
  - HoldingsList (detailed holdings)
  - AllocationChart (sector/cap split)

Screener:
  - FilterBuilder (condition builder)
  - ResultsTable (sortable results)

Common:
  - StockCard (compact stock preview)
  - DataTable (reusable tables)
  - Chart (wrapper for charts)
  - AlertBadge (data freshness)
```

---

## 🔄 Data Flow Example: Viewing Stock

```
User navigates to /stocks/TCS
    ↓
Frontend calls GET /api/v1/stocks/TCS
    ↓
Backend:
  1. Checks Redis cache
  2. If miss, queries PostgreSQL
  3. Fetches latest price data
  4. Calculates ratios (if needed)
  5. Gets peer comparison data
  6. Returns comprehensive response
    ↓
Frontend receives ~200KB JSON
    ↓
React renders:
  - Stock header (price, change, score)
  - Quick metrics card
  - Tab interface
  - Valuation metrics
  - Charts, news, fundamentals
    ↓
User sees complete analysis in < 2 seconds
```

---

## 💾 Data Management

### Price Data
```
Market Hours:
  Refresh: Every 5 minutes (900 timestamps/day)
  Source: NSE/BSE Official APIs
  Quality: Verified before storage
  Retention: 10 years

After Hours:
  Refresh: Once daily (EOD update)
  Validation: Range checks, volume checks
  Storage: Compressed historical table
```

### Financial Statements
```
Trigger: Company announces results
Update: Within 24 hours
Validation:
  - Revenue > 0
  - Assets = Equity + Liabilities
  - Profit < Revenue
  
Retention: Complete historical records (20+ years)
```

### Calculated Metrics
```
Valuation Ratios: Updated daily
  - Recalculated from: Current price + Latest financials
  - Cached: 1 hour
  - Comparison: Against sector/Nifty averages

Quality Score: Updated weekly
  - Components: ROE, ROCE, D/E, profit growth (10 metrics)
  - Rating: Excellent/Good/Average/Weak/Poor
  - Cached: 7 days

Investment Score: Updated weekly
  - Fundamentals (30%), Growth (20%), Valuation (20%), Quality (15%), Technical (10%), Dividend (5%)
  - Overall: Weighted average 0-100
```

---

## 🎯 Key Features Breakdown

### 1. Stock Search & Profiles (5 features)
- Search by name/symbol/ISIN
- Autocomplete suggestions
- NSE/BSE/Nifty listings
- Sector/industry classification
- Basic info + current price

### 2. Fundamental Analysis (8 features)
- P&L statements (5-10 years)
- Balance sheet analysis
- Cash flow tracking
- Ratio calculations (ROE, ROCE, D/E)
- Revenue/EBITDA/PAT CAGR
- Quarterly vs annual comparison

### 3. Valuation (6 features)
- P/E, P/B, EV/EBITDA, PEG, Price/Sales
- Dividend yield
- Comparisons vs sector/Nifty/company history
- Fairness assessment

### 4. Technical Analysis (8 features)
- 7 timeframes (1D-10Y)
- Moving averages (SMA, EMA)
- Momentum indicators (RSI, MACD, Bollinger)
- Volume analysis
- Support/Resistance levels
- Technical summary (Bullish/Neutral/Bearish)

### 5. Stock Screener (advanced)
- 20+ filter conditions
- Valuation filters (P/E < 20)
- Growth filters (CAGR > 15%)
- Quality filters (ROE > 20%)
- Market cap filters
- Performance filters (1M-5Y returns)
- Save/manage screens
- Export results

### 6. Portfolio Management (7 features)
- Create multiple portfolios
- Add holdings (buy price, date, qty)
- Track P&L (realized + unrealized)
- Sector/Cap allocation
- XIRR calculation
- Performance graphs
- Dividend tracking

### 7. Alerts (5 features)
- Price alerts (above/below)
- Technical alerts (RSI, DMA)
- 52-week high/low
- Result/dividend announcements
- Email + push notifications

### 8. Additional Features
- Watchlists (multiple, sortable)
- Investment journal (thesis tracking)
- AI research reports (Claude)
- News categorization (results, M&A, regulatory)
- Corporate actions (dividend, bonus, split)
- Shareholding patterns (promoter, FII, DII)
- Quarterly results analysis
- Admin dashboard (user/data/logs)

---

## 🔐 Security Features

```
Authentication:
  ✓ JWT with refresh tokens
  ✓ Password hashing (bcrypt)
  ✓ Email verification
  ✓ 2FA ready (future)

API Security:
  ✓ Rate limiting (100 req/min)
  ✓ CORS validation
  ✓ Input validation
  ✓ SQL injection prevention
  ✓ XSS protection
  ✓ CSRF tokens (if needed)

Data Security:
  ✓ HTTPS/TLS 1.2+
  ✓ Encrypted at transit
  ✓ Database-level backups
  ✓ Audit logging
  ✓ IP whitelisting (admin)

Secrets:
  ✓ Environment variables
  ✓ No secrets in code
  ✓ AWS Secrets Manager
  ✓ Quarterly rotation
```

---

## 📈 Performance Targets

| Metric | Target | Strategy |
|--------|--------|----------|
| Page Load | < 2s | Redis cache, CDN, code splitting |
| Search | < 500ms | Indexed postgres queries, cache |
| Chart Render | < 1s | Client-side calculation, lazy load |
| API Response | < 200ms | Database optimization, caching |
| Memory | < 500MB | Paginated results, streaming |
| Uptime | 99.5% | Load balancing, redundancy |

---

## 🚀 Deployment Options

### Option 1: AWS
```
- EC2 (backend) + S3 (frontend) + CloudFront (CDN)
- RDS for PostgreSQL
- ElastiCache for Redis
- ALB for load balancing
- CloudWatch for monitoring
Cost: ~$500-1000/month at scale
```

### Option 2: DigitalOcean
```
- App Platform (auto-deployed from GitHub)
- Managed PostgreSQL
- Managed Redis
- Spaces (for static files)
- Monitoring included
Cost: ~$300-600/month
```

### Option 3: Self-Hosted
```
- VPS (e.g., Linode, Hetzner)
- Docker containers
- Nginx reverse proxy
- Manual backups
Cost: ~$100-200/month
```

---

## 📚 Learning Resources for Development

### Backend (FastAPI + Python)
```
- FastAPI documentation: https://fastapi.tiangolo.com
- SQLAlchemy ORM: https://docs.sqlalchemy.org
- PostgreSQL best practices: https://wiki.postgresql.org
- Celery tasks: https://docs.celeryproject.io
```

### Frontend (Next.js + React)
```
- Next.js: https://nextjs.org/docs
- React: https://react.dev
- TypeScript: https://www.typescriptlang.org/docs
- TailwindCSS: https://tailwindcss.com/docs
```

### Financial Calculations
```
- XIRR: Investment calculator formulas
- Technical Analysis: TradingView documentation
- Ratio calculations: Financial standards
- Index calculations: NSE/BSE documentation
```

---

## 🎓 Development Workflow

### Branch Strategy
```
main/production  ← Only for releases (stable)
develop          ← Integration branch (testing)
feature/*        ← Feature branches (development)
bugfix/*         ← Bug fix branches
hotfix/*         ← Emergency patches
```

### Commit Convention
```
feat: Add stock screener functionality
fix: Correct P/E ratio calculation
docs: Update API documentation
refactor: Simplify price update logic
test: Add unit tests for alerts
chore: Update dependencies
```

### Pull Request Process
```
1. Create feature branch from develop
2. Make commits with clear messages
3. Push and create PR
4. Request code review
5. CI/CD tests must pass
6. Approval required
7. Merge to develop
8. Deploy to staging
9. Test in staging
10. Merge develop to main
11. Deploy to production
```

---

## 📊 Feature Priority Matrix

### Must Have (MVP - Weeks 1-8)
- Stock profiles & search
- Fundamental analysis
- Stock screener
- Portfolio tracking
- Basic technical charts

### Should Have (Weeks 9-16)
- Advanced technical indicators
- Watchlists & alerts
- Investment journal
- News integration
- Peer comparison

### Nice to Have (Weeks 17-24)
- AI research reports
- Multiple watchlists
- Custom portfolios
- Report generation
- Admin dashboard

### Future Enhancements (Post v1.0)
- Mobile app
- Social features
- Options analysis
- Crypto integration
- API for partners
- Backtesting engine

---

## 🐛 Common Issues & Solutions

### Issue: Database migration fails
```bash
# Solution: Reset database
docker exec ismp_postgres psql -U stock_user -d stock_market -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
docker exec ismp_backend alembic upgrade head
```

### Issue: Redis connection timeout
```bash
# Solution: Check Redis status
docker exec ismp_redis redis-cli ping
# Should return: PONG

# Restart Redis if needed
docker restart ismp_redis
```

### Issue: Frontend can't reach backend
```bash
# Check backend is running
docker logs ismp_backend | tail -20

# Check API endpoint
curl http://localhost:8000/health

# Verify CORS settings in .env
```

### Issue: High memory usage
```bash
# Check running containers
docker stats

# Optimize database queries
# Analyze slow queries
# Implement pagination
# Use caching effectively
```

---

## ✅ Launch Checklist

### Pre-Launch (Week 23-24)
- [ ] All features tested and working
- [ ] Performance tested (load testing)
- [ ] Security audit completed
- [ ] User documentation complete
- [ ] API documentation finalized
- [ ] Database backups configured
- [ ] Monitoring alerts setup
- [ ] Support system ready
- [ ] Staging environment matches production
- [ ] Rollback plan documented

### Launch Day
- [ ] Database migrated to production
- [ ] Initial stock data loaded
- [ ] Backend deployed and verified
- [ ] Frontend deployed and verified
- [ ] SSL certificate active
- [ ] DNS propagated
- [ ] Health checks passing
- [ ] Team on standby for issues
- [ ] Communication channels open
- [ ] Monitoring dashboard live

### Post-Launch (Week 25)
- [ ] Monitor error rates
- [ ] Check performance metrics
- [ ] Review user feedback
- [ ] Fix critical bugs
- [ ] Optimize based on usage
- [ ] Plan next features
- [ ] Update documentation

---

## 📞 Support & Questions

### Documentation
- **API Docs**: http://localhost:8000/api/docs
- **Architecture**: See SYSTEM_ARCHITECTURE.md
- **UI Wireframes**: See UI_UX_WIREFRAMES.md
- **Implementation**: See IMPLEMENTATION_GUIDE.md

### Getting Help
1. Check documentation first
2. Review GitHub issues
3. Ask in project discussions
4. Contact project maintainers

### Reporting Bugs
```
Title: [BUG] Brief description
Environment: OS, Python version, Node version
Steps to reproduce: Clear steps
Expected: What should happen
Actual: What actually happened
Error log: Full error message
```

---

## 🎉 Next Steps

1. **Review Architecture** (30 min)
   - Read SYSTEM_ARCHITECTURE.md
   - Understand the database schema
   - Review API endpoints

2. **Understand Design** (20 min)
   - Review UI_UX_WIREFRAMES.md
   - Check layout wireframes
   - Understand responsive design

3. **Setup Environment** (30 min)
   - Follow QUICKSTART steps
   - Verify all services running
   - Test basic API calls

4. **Start Development** (Week 1)
   - Begin Phase 1 (Foundation)
   - Use IMPLEMENTATION_GUIDE
   - Follow development workflow

---

## 📜 License & Credits

**License**: MIT

**Built with**:
- FastAPI - Modern Python web framework
- Next.js - React framework with SSR
- TradingView Lightweight Charts - Professional charting
- PostgreSQL - Reliable database
- Redis - High-performance cache
- Claude API - AI-powered research

---

**Last Updated**: 2024
**Project Status**: Ready for Development
**Estimated Timeline**: 24 weeks to MVP launch

Good luck with your project! 🚀
