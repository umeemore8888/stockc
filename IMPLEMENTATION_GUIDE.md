# Indian Stock Market Platform - Implementation Guide

## 1. DEVELOPMENT ENVIRONMENT SETUP

### 1.1 Prerequisites

```bash
# Required installations:
- Node.js 18+ (for Next.js frontend)
- Python 3.11+ (for FastAPI backend)
- PostgreSQL 15+ (database)
- Redis 7+ (caching)
- Docker & Docker Compose (containerization)
- Git (version control)

# Recommended:
- VS Code with extensions (Python, ES Lint, Prettier)
- Postman or Insomnia (API testing)
- pgAdmin or DBeaver (database management)
- Redis Desktop Manager (cache management)
```

### 1.2 Project Structure

```
india-stock-market-platform/
├── frontend/                          # Next.js application
│   ├── app/
│   │   ├── layout.tsx                 # Root layout
│   │   ├── page.tsx                   # Home page
│   │   ├── dashboard/                 # Dashboard pages
│   │   ├── stocks/                    # Stock pages
│   │   ├── screener/                  # Screener pages
│   │   ├── portfolio/                 # Portfolio pages
│   │   ├── watchlist/                 # Watchlist pages
│   │   ├── alerts/                    # Alert pages
│   │   ├── journal/                   # Journal pages
│   │   ├── admin/                     # Admin pages
│   │   └── settings/                  # Settings pages
│   │
│   ├── components/
│   │   ├── common/                    # Common components
│   │   ├── stock/                     # Stock-related components
│   │   ├── portfolio/                 # Portfolio components
│   │   ├── layout/                    # Layout components
│   │   └── forms/                     # Form components
│   │
│   ├── lib/
│   │   ├── api.ts                     # API client
│   │   ├── auth.ts                    # Auth utilities
│   │   ├── hooks/                     # Custom hooks
│   │   ├── utils/                     # Utility functions
│   │   └── types/                     # TypeScript types
│   │
│   ├── styles/
│   │   └── globals.css                # Global styles
│   │
│   ├── public/                        # Static assets
│   ├── .env.example                   # Environment template
│   ├── next.config.js                 # Next.js config
│   ├── tailwind.config.js             # Tailwind config
│   ├── tsconfig.json                  # TypeScript config
│   └── package.json                   # Dependencies
│
├── backend/                           # FastAPI application
│   ├── app/
│   │   ├── main.py                    # Application entry point
│   │   ├── api/
│   │   │   ├── v1/
│   │   │   │   ├── auth.py            # Auth endpoints
│   │   │   │   ├── users.py           # User endpoints
│   │   │   │   ├── stocks.py          # Stock endpoints
│   │   │   │   ├── screener.py        # Screener endpoints
│   │   │   │   ├── portfolio.py       # Portfolio endpoints
│   │   │   │   ├── watchlist.py       # Watchlist endpoints
│   │   │   │   ├── alerts.py          # Alert endpoints
│   │   │   │   ├── journal.py         # Journal endpoints
│   │   │   │   ├── market.py          # Market endpoints
│   │   │   │   ├── reports.py         # Report endpoints
│   │   │   │   └── admin.py           # Admin endpoints
│   │   │   └── dependencies.py        # Shared dependencies
│   │   │
│   │   ├── models/
│   │   │   ├── user.py                # User SQLAlchemy models
│   │   │   ├── stock.py               # Stock models
│   │   │   ├── portfolio.py           # Portfolio models
│   │   │   └── ... (other models)
│   │   │
│   │   ├── schemas/
│   │   │   ├── user.py                # Pydantic schemas for API
│   │   │   ├── stock.py               # Stock schemas
│   │   │   └── ... (other schemas)
│   │   │
│   │   ├── services/
│   │   │   ├── auth_service.py        # Auth business logic
│   │   │   ├── stock_service.py       # Stock business logic
│   │   │   ├── portfolio_service.py   # Portfolio logic
│   │   │   ├── screener_service.py    # Screener logic
│   │   │   ├── ai_service.py          # AI/Claude integration
│   │   │   └── ... (other services)
│   │   │
│   │   ├── data/
│   │   │   ├── providers/
│   │   │   │   ├── base.py            # Base provider interface
│   │   │   │   ├── nse_provider.py    # NSE data provider
│   │   │   │   ├── bse_provider.py    # BSE data provider
│   │   │   │   ├── finnhub_provider.py# Third-party provider
│   │   │   │   └── news_provider.py   # News data provider
│   │   │   │
│   │   │   └── jobs/
│   │   │       ├── price_update.py    # Price refresh job
│   │   │       ├── fundamentals_sync.py # Fundamentals refresh
│   │   │       ├── alert_processor.py # Alert processing
│   │   │       └── news_sync.py       # News refresh
│   │   │
│   │   ├── cache/
│   │   │   ├── redis_client.py        # Redis connection
│   │   │   ├── cache_keys.py          # Cache key patterns
│   │   │   └── cache_service.py       # Cache operations
│   │   │
│   │   ├── database/
│   │   │   ├── database.py            # DB connection
│   │   │   ├── session.py             # DB session management
│   │   │   └── migrations/            # Alembic migrations
│   │   │
│   │   ├── security/
│   │   │   ├── auth.py                # JWT authentication
│   │   │   ├── password.py            # Password hashing
│   │   │   └── permissions.py         # Authorization logic
│   │   │
│   │   ├── utils/
│   │   │   ├── logger.py              # Logging setup
│   │   │   ├── validators.py          # Data validation
│   │   │   ├── calculations.py        # Financial calculations
│   │   │   └── helpers.py             # Helper functions
│   │   │
│   │   └── config.py                  # Configuration
│   │
│   ├── tests/
│   │   ├── unit/                      # Unit tests
│   │   ├── integration/               # Integration tests
│   │   └── e2e/                       # End-to-end tests
│   │
│   ├── requirements.txt               # Python dependencies
│   ├── .env.example                   # Environment template
│   ├── docker.py                      # Docker entrypoint
│   └── alembic.ini                    # Alembic config
│
├── docker-compose.yml                 # Docker Compose setup
├── nginx.conf                         # Nginx configuration
├── .gitignore
├── README.md
└── docs/
    ├── API.md                         # API documentation
    ├── SETUP.md                       # Setup instructions
    └── DEPLOYMENT.md                  # Deployment guide
```

### 1.3 Docker Compose Setup

```yaml
# docker-compose.yml
version: '3.8'

services:
  # PostgreSQL Database
  postgres:
    image: postgres:15-alpine
    container_name: ismp_postgres
    environment:
      POSTGRES_DB: stock_market
      POSTGRES_USER: stock_user
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U stock_user"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis Cache
  redis:
    image: redis:7-alpine
    container_name: ismp_redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # FastAPI Backend
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: ismp_backend
    environment:
      DATABASE_URL: postgresql://stock_user:${DB_PASSWORD}@postgres:5432/stock_market
      REDIS_URL: redis://redis:6379/0
      JWT_SECRET_KEY: ${JWT_SECRET_KEY}
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      ENVIRONMENT: development
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    ports:
      - "8000:8000"
    volumes:
      - ./backend:/app
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

  # Next.js Frontend
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: ismp_frontend
    environment:
      NEXT_PUBLIC_API_URL: http://localhost:8000/api/v1
      NEXT_PUBLIC_WS_URL: ws://localhost:8000
    depends_on:
      - backend
    ports:
      - "3000:3000"
    volumes:
      - ./frontend:/app
      - /app/node_modules
    command: npm run dev

  # Nginx Reverse Proxy
  nginx:
    image: nginx:alpine
    container_name: ismp_nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./certs:/etc/nginx/certs:ro
    depends_on:
      - backend
      - frontend

volumes:
  postgres_data:
  redis_data:

networks:
  default:
    name: ismp_network
```

### 1.4 Environment Configuration

```bash
# .env.example

# Database
DATABASE_URL=postgresql://stock_user:password@localhost:5432/stock_market
DB_ECHO=false

# Redis
REDIS_URL=redis://localhost:6379/0

# JWT & Security
JWT_SECRET_KEY=your-secret-key-here-min-32-chars
JWT_ALGORITHM=HS256
JWT_EXPIRATION_HOURS=24
JWT_REFRESH_EXPIRATION_DAYS=30

# API Keys
ANTHROPIC_API_KEY=sk-ant-xxxxx
NSE_API_KEY=optional
BSE_API_KEY=optional
FINNHUB_API_KEY=optional
NEWSAPI_KEY=optional

# Email Configuration
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=app-password
FROM_EMAIL=noreply@stockmarket.app

# Application
APP_NAME=India Stock Market Platform
APP_VERSION=1.0.0
ENVIRONMENT=development
DEBUG=true
LOG_LEVEL=INFO

# CORS & Security
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:80
CORS_CREDENTIALS=true
SECURE_COOKIES=false

# Frontend
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
NEXT_PUBLIC_WS_URL=ws://localhost:8000
NEXT_PUBLIC_APP_NAME=India Stock Market Platform

# Data Refresh Intervals
PRICE_REFRESH_INTERVAL_MINUTES=5
FUNDAMENTALS_REFRESH_HOURS=24
NEWS_REFRESH_MINUTES=30

# Feature Flags
ENABLE_AI_RESEARCH=true
ENABLE_ALERTS=true
ENABLE_JOURNAL=true
ENABLE_PORTFOLIO=true
```

---

## 2. BACKEND DEVELOPMENT SETUP

### 2.1 Python Dependencies

```
# requirements.txt

# Core Framework
fastapi==0.104.1
uvicorn[standard]==0.24.0
pydantic==2.5.0
pydantic-settings==2.1.0

# Database
sqlalchemy==2.0.23
alembic==1.12.1
psycopg2-binary==2.9.9

# Authentication & Security
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-multipart==0.0.6
pydantic-extra-types==2.1.0

# Caching
redis==5.0.1
aioredis==2.0.1

# Task Queue
celery==5.3.4
flower==2.0.1

# HTTP & Async
httpx==0.25.2
aiohttp==3.9.1

# Data Processing
pandas==2.1.3
numpy==1.26.2

# AI Integration
anthropic==0.7.6

# Utilities
python-dotenv==1.0.0
python-dateutil==2.8.2
requests==2.31.0

# Logging & Monitoring
python-json-logger==2.0.7
sentry-sdk==1.38.0

# Testing
pytest==7.4.3
pytest-asyncio==0.21.1
pytest-cov==4.1.0
httpx==0.25.2

# Development
black==23.12.0
flake8==6.1.0
isort==5.13.2
mypy==1.7.1
```

### 2.2 FastAPI Application Structure

```python
# app/main.py

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware

from app.api.v1 import (
    auth, users, stocks, screener, portfolio,
    watchlist, alerts, journal, market, reports, admin
)
from app.config import settings
from app.database import Base, engine
from app.cache import redis_client

# Create database tables
Base.metadata.create_all(bind=engine)

# Initialize FastAPI app
app = FastAPI(
    title=settings.APP_NAME,
    version=settings.APP_VERSION,
    description="Indian Stock Market Analysis Platform",
    docs_url="/api/docs",
    redoc_url="/api/redoc",
    openapi_url="/api/openapi.json"
)

# Middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS,
    allow_credentials=settings.CORS_CREDENTIALS,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.add_middleware(
    TrustedHostMiddleware,
    allowed_hosts=["localhost", "127.0.0.1"]
)

# Health check endpoint
@app.get("/health")
async def health_check():
    return {"status": "healthy", "version": settings.APP_VERSION}

# API Routes
app.include_router(auth.router, prefix="/api/v1/auth", tags=["Authentication"])
app.include_router(users.router, prefix="/api/v1/users", tags=["Users"])
app.include_router(stocks.router, prefix="/api/v1/stocks", tags=["Stocks"])
app.include_router(screener.router, prefix="/api/v1/screener", tags=["Screener"])
app.include_router(portfolio.router, prefix="/api/v1/portfolio", tags=["Portfolio"])
app.include_router(watchlist.router, prefix="/api/v1/watchlist", tags=["Watchlist"])
app.include_router(alerts.router, prefix="/api/v1/alerts", tags=["Alerts"])
app.include_router(journal.router, prefix="/api/v1/journal", tags=["Journal"])
app.include_router(market.router, prefix="/api/v1/market", tags=["Market"])
app.include_router(reports.router, prefix="/api/v1/reports", tags=["Reports"])
app.include_router(admin.router, prefix="/api/v1/admin", tags=["Admin"])

# Startup & Shutdown events
@app.on_event("startup")
async def startup_event():
    # Initialize Redis connection
    await redis_client.connect()
    print("Application startup complete")

@app.on_event("shutdown")
async def shutdown_event():
    # Close Redis connection
    await redis_client.disconnect()
    print("Application shutdown complete")

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(
        "main:app",
        host="0.0.0.0",
        port=8000,
        reload=settings.DEBUG
    )
```

### 2.3 Database Models Example

```python
# app/models/stock.py

from sqlalchemy import Column, Integer, String, Float, Boolean, DateTime, Text
from sqlalchemy.orm import relationship
from datetime import datetime
from app.database import Base

class Stock(Base):
    __tablename__ = "stocks"

    id = Column(Integer, primary_key=True, index=True)
    nse_symbol = Column(String(20), unique=True, nullable=False, index=True)
    bse_code = Column(String(20), unique=True, nullable=True)
    isin = Column(String(12), unique=True, nullable=False)
    company_name = Column(String(255), nullable=False, index=True)
    
    sector = Column(String(100), nullable=False, index=True)
    industry = Column(String(100), nullable=False, index=True)
    sub_industry = Column(String(100))
    market_cap_category = Column(String(20))
    
    company_description = Column(Text)
    website = Column(String(255))
    listed_date = Column(DateTime)
    face_value = Column(Float, default=1.0)
    
    nifty_50 = Column(Boolean, default=False)
    nifty_next_50 = Column(Boolean, default=False)
    nifty_100 = Column(Boolean, default=False)
    nifty_500 = Column(Boolean, default=False)
    sensex = Column(Boolean, default=False)
    
    is_active = Column(Boolean, default=True)
    is_etf = Column(Boolean, default=False)
    is_mutual_fund = Column(Boolean, default=False)
    
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    price_data = relationship("PriceData", back_populates="stock")
    financial_statements = relationship("FinancialStatement", back_populates="stock")
    valuation_metrics = relationship("ValuationMetric", back_populates="stock")


class PriceData(Base):
    __tablename__ = "price_data"

    id = Column(Integer, primary_key=True, index=True)
    stock_id = Column(Integer, foreign_key="stocks.id", nullable=False)
    
    price_date = Column(DateTime, nullable=False, index=True)
    open_price = Column(Float)
    high_price = Column(Float)
    low_price = Column(Float)
    close_price = Column(Float)
    volume = Column(Integer)
    turnover = Column(Float)
    
    day_change = Column(Float)
    day_change_percent = Column(Float)
    
    week_52_high = Column(Float)
    week_52_low = Column(Float)
    
    data_source = Column(String(50))
    is_verified = Column(Boolean, default=False)
    
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    stock = relationship("Stock", back_populates="price_data")
```

### 2.4 Pydantic Schemas Example

```python
# app/schemas/stock.py

from pydantic import BaseModel, Field
from typing import Optional
from datetime import datetime

class StockBase(BaseModel):
    nse_symbol: str
    bse_code: Optional[str] = None
    isin: str
    company_name: str
    sector: str
    industry: str

class StockCreate(StockBase):
    pass

class StockUpdate(BaseModel):
    company_name: Optional[str] = None
    sector: Optional[str] = None
    industry: Optional[str] = None
    nifty_50: Optional[bool] = None

class StockResponse(StockBase):
    id: int
    market_cap_category: Optional[str]
    website: Optional[str]
    nifty_50: bool
    nifty_500: bool
    created_at: datetime
    
    class Config:
        from_attributes = True

class StockDetailResponse(StockResponse):
    company_description: Optional[str]
    is_active: bool
    current_price: Optional[float] = None
    day_change: Optional[float] = None
    day_change_percent: Optional[float] = None

class PriceDataResponse(BaseModel):
    price_date: datetime
    open_price: float
    high_price: float
    low_price: float
    close_price: float
    volume: int
    day_change_percent: float
    
    class Config:
        from_attributes = True
```

### 2.5 Service Layer Example

```python
# app/services/stock_service.py

from sqlalchemy.orm import Session
from typing import List, Optional
from app.models.stock import Stock, PriceData
from app.schemas.stock import StockResponse, StockDetailResponse
from app.cache import cache_service

class StockService:
    
    @staticmethod
    async def get_all_stocks(
        db: Session,
        skip: int = 0,
        limit: int = 50,
        sector: Optional[str] = None
    ) -> List[StockResponse]:
        query = db.query(Stock).filter(Stock.is_active == True)
        
        if sector:
            query = query.filter(Stock.sector == sector)
        
        stocks = query.offset(skip).limit(limit).all()
        return stocks
    
    @staticmethod
    async def get_stock_by_symbol(
        db: Session,
        nse_symbol: str
    ) -> Optional[StockDetailResponse]:
        # Try cache first
        cached = await cache_service.get(f"stock:{nse_symbol}")
        if cached:
            return cached
        
        # Query database
        stock = db.query(Stock).filter(
            Stock.nse_symbol == nse_symbol,
            Stock.is_active == True
        ).first()
        
        if stock:
            # Cache for 5 minutes
            await cache_service.set(f"stock:{nse_symbol}", stock, expire=300)
        
        return stock
    
    @staticmethod
    async def search_stocks(
        db: Session,
        query: str,
        limit: int = 10
    ) -> List[StockResponse]:
        # Search by company name, NSE symbol, or ISIN
        stocks = db.query(Stock).filter(
            Stock.is_active == True
        ).filter(
            (Stock.company_name.ilike(f"%{query}%")) |
            (Stock.nse_symbol.ilike(f"%{query}%")) |
            (Stock.isin.ilike(f"%{query}%"))
        ).limit(limit).all()
        
        return stocks
    
    @staticmethod
    async def get_stock_price_history(
        db: Session,
        stock_id: int,
        days: int = 365
    ) -> List[PriceDataResponse]:
        from datetime import datetime, timedelta
        
        cutoff_date = datetime.utcnow() - timedelta(days=days)
        
        prices = db.query(PriceData).filter(
            PriceData.stock_id == stock_id,
            PriceData.price_date >= cutoff_date,
            PriceData.is_verified == True
        ).order_by(PriceData.price_date.asc()).all()
        
        return prices
```

---

## 3. FRONTEND DEVELOPMENT SETUP

### 3.1 Next.js Configuration

```javascript
// next.config.js

/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  swcMinify: true,
  
  // Image optimization
  images: {
    unoptimized: true, // For self-hosted deployment
  },
  
  // Environment variables
  env: {
    NEXT_PUBLIC_API_URL: process.env.NEXT_PUBLIC_API_URL,
    NEXT_PUBLIC_WS_URL: process.env.NEXT_PUBLIC_WS_URL,
  },
  
  // Redirects & Rewrites
  async redirects() {
    return [
      {
        source: '/index',
        destination: '/',
        permanent: true,
      },
    ];
  },
  
  // Headers for security
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff'
          },
          {
            key: 'X-Frame-Options',
            value: 'DENY'
          },
          {
            key: 'X-XSS-Protection',
            value: '1; mode=block'
          },
        ],
      },
    ];
  },
};

module.exports = nextConfig;
```

### 3.2 TypeScript Definitions

```typescript
// lib/types/index.ts

// API Response Types
export interface ApiResponse<T> {
  status: 'success' | 'error';
  data?: T;
  error?: ApiError;
  metadata: {
    timestamp: string;
    version: string;
  };
}

export interface ApiError {
  code: string;
  message: string;
  details?: Record<string, string[]>;
}

// Stock Types
export interface Stock {
  id: number;
  nse_symbol: string;
  bse_code: string;
  isin: string;
  company_name: string;
  sector: string;
  industry: string;
  market_cap_category: 'Large' | 'Mid' | 'Small';
  website: string;
  current_price: number;
  day_change: number;
  day_change_percent: number;
  market_cap: number;
  nifty_50: boolean;
  created_at: string;
}

export interface StockDetail extends Stock {
  company_description: string;
  pe_ratio: number;
  pb_ratio: number;
  dividend_yield: number;
  week_52_high: number;
  week_52_low: number;
  investment_score: number;
  quality_score: number;
}

export interface PriceData {
  price_date: string;
  open_price: number;
  high_price: number;
  low_price: number;
  close_price: number;
  volume: number;
  day_change_percent: number;
}

// Portfolio Types
export interface Portfolio {
  id: number;
  name: string;
  total_investment: number;
  current_value: number;
  unrealized_pnl: number;
  unrealized_pnl_pct: number;
}

export interface PortfolioHolding {
  id: number;
  stock_id: number;
  stock: Stock;
  quantity: number;
  buy_price: number;
  buy_date: string;
  current_price: number;
  current_value: number;
  unrealized_pnl: number;
  unrealized_pnl_pct: number;
}

// Auth Types
export interface LoginRequest {
  email: string;
  password: string;
}

export interface LoginResponse {
  access_token: string;
  refresh_token: string;
  user: User;
}

export interface User {
  id: number;
  email: string;
  full_name: string;
  is_admin: boolean;
  created_at: string;
}

// Screener Types
export interface ScreenerCondition {
  category: string; // valuation, growth, quality, size, performance
  metric: string; // P/E, ROE, etc
  operator: '>' | '<' | '=' | '>=' | '<=' | '!=';
  value: number;
}

export interface ScreenerRequest {
  conditions: ScreenerCondition[];
  limit?: number;
  offset?: number;
}

export interface ScreenerResult {
  stocks: Stock[];
  total: number;
  limit: number;
  offset: number;
}
```

### 3.3 API Client Setup

```typescript
// lib/api.ts

import axios, { AxiosInstance, AxiosRequestConfig } from 'axios';

class ApiClient {
  private client: AxiosInstance;
  private token: string | null = null;

  constructor() {
    this.client = axios.create({
      baseURL: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:8000/api/v1',
      timeout: 30000,
      headers: {
        'Content-Type': 'application/json',
      },
    });

    // Request interceptor for auth token
    this.client.interceptors.request.use((config) => {
      const token = this.getToken();
      if (token) {
        config.headers.Authorization = `Bearer ${token}`;
      }
      return config;
    });

    // Response interceptor for error handling
    this.client.interceptors.response.use(
      (response) => response.data,
      (error) => {
        if (error.response?.status === 401) {
          // Handle unauthorized - redirect to login
          this.logout();
        }
        throw error;
      }
    );
  }

  private getToken(): string | null {
    if (typeof window !== 'undefined') {
      return localStorage.getItem('access_token');
    }
    return this.token;
  }

  private setToken(token: string): void {
    this.token = token;
    if (typeof window !== 'undefined') {
      localStorage.setItem('access_token', token);
    }
  }

  private logout(): void {
    this.token = null;
    if (typeof window !== 'undefined') {
      localStorage.removeItem('access_token');
      localStorage.removeItem('user');
      window.location.href = '/login';
    }
  }

  // Auth methods
  async login(email: string, password: string) {
    const response = await this.client.post('/auth/login', { email, password });
    this.setToken(response.data.access_token);
    return response.data;
  }

  async register(email: string, password: string, full_name: string) {
    return this.client.post('/auth/register', { email, password, full_name });
  }

  async logout() {
    this.logout();
  }

  // Stock methods
  async searchStocks(query: string, limit: number = 10) {
    return this.client.get('/stocks/search', { params: { query, limit } });
  }

  async getStock(symbol: string) {
    return this.client.get(`/stocks/${symbol}`);
  }

  async getStockFundamentals(stockId: number) {
    return this.client.get(`/stocks/${stockId}/fundamentals`);
  }

  async getStockTechnical(stockId: number) {
    return this.client.get(`/stocks/${stockId}/technical`);
  }

  // Screener methods
  async runScreener(conditions: any[], limit: number = 100) {
    return this.client.post('/screener/filter', { conditions, limit });
  }

  // Portfolio methods
  async getPortfolios() {
    return this.client.get('/portfolio/');
  }

  async addHolding(portfolioId: number, holding: any) {
    return this.client.post(`/portfolio/${portfolioId}/holdings`, holding);
  }

  // Watchlist methods
  async getWatchlists() {
    return this.client.get('/watchlist/');
  }

  async addToWatchlist(watchlistId: number, stockId: number) {
    return this.client.post(`/watchlist/${watchlistId}/items`, { stock_id: stockId });
  }

  // Generic methods
  async get<T = any>(url: string, config?: AxiosRequestConfig) {
    return this.client.get<T>(url, config);
  }

  async post<T = any>(url: string, data?: any, config?: AxiosRequestConfig) {
    return this.client.post<T>(url, data, config);
  }

  async put<T = any>(url: string, data?: any, config?: AxiosRequestConfig) {
    return this.client.put<T>(url, data, config);
  }

  async delete<T = any>(url: string, config?: AxiosRequestConfig) {
    return this.client.delete<T>(url, config);
  }
}

export const api = new ApiClient();
```

---

## 4. IMPLEMENTATION CHECKLIST

### Phase 1: Foundation (Weeks 1-4)

- [ ] Project setup and Docker configuration
- [ ] Database schema and migrations
- [ ] Authentication system (JWT)
- [ ] User registration and login flow
- [ ] Stock table population (NSE/BSE listing)
- [ ] Stock search and autocomplete API
- [ ] Basic stock detail page
- [ ] Current price display
- [ ] Market overview dashboard with indices
- [ ] Sidebar navigation
- [ ] Theme toggle (light/dark mode)

### Phase 2: Stock Analysis (Weeks 5-8)

- [ ] Financial statements schema and API
- [ ] Ratio calculation engine
- [ ] Quality score calculation (0-100)
- [ ] Fundamentals display page
- [ ] Revenue/EBITDA/PAT trend charts
- [ ] Balance sheet display
- [ ] Cash flow analysis
- [ ] Valuation metrics display
- [ ] Peer comparison functionality
- [ ] Corporate actions tracking
- [ ] Shareholding pattern display

### Phase 3: Technical Analysis (Weeks 9-11)

- [ ] TradingView Lightweight Charts integration
- [ ] OHLCV data for multiple timeframes
- [ ] SMA, EMA implementation
- [ ] RSI, MACD, Bollinger Bands
- [ ] Volume profile
- [ ] Support/Resistance calculation
- [ ] Technical summary generation
- [ ] Indicator customization
- [ ] Chart preference saving

### Phase 4: Screening & Portfolio (Weeks 12-15)

- [ ] Screener condition builder UI
- [ ] Multi-condition filtering backend
- [ ] Screening result display
- [ ] Screener export (CSV/Excel)
- [ ] Save screening criteria
- [ ] Portfolio creation
- [ ] Holdings management
- [ ] P&L calculations
- [ ] Allocation charts (sector, market-cap)
- [ ] XIRR calculation
- [ ] Portfolio performance dashboard

### Phase 5: Additional Features (Weeks 16-18)

- [ ] Watchlist creation and management
- [ ] Multiple watchlists support
- [ ] Price alerts (price, RSI, DMA)
- [ ] Alert triggering and notifications
- [ ] Investment journal (buy/sell entries)
- [ ] Journal outcome tracking
- [ ] News integration
- [ ] News categorization
- [ ] Quarterly results analysis
- [ ] Research report generation UI
- [ ] Report export (PDF, Excel)

### Phase 6: AI & Advanced (Weeks 19-20)

- [ ] Claude API integration
- [ ] Business overview generation
- [ ] Investment thesis generation
- [ ] Risk analysis generation
- [ ] Bull/Base/Bear case generation
- [ ] Fact vs AI interpretation labeling
- [ ] Growth analysis charts
- [ ] Investment score calculation

### Phase 7: Polish & Production (Weeks 21-24)

- [ ] Performance optimization
- [ ] Caching strategies (Redis)
- [ ] Database query optimization
- [ ] Frontend bundle optimization
- [ ] Unit tests coverage > 80%
- [ ] Integration tests
- [ ] E2E tests
- [ ] Security audit
- [ ] Admin dashboard
- [ ] Data validation hardening
- [ ] Error handling and logging
- [ ] System monitoring setup
- [ ] User documentation
- [ ] Production deployment

---

## 5. TESTING STRATEGY

### 5.1 Backend Testing

```python
# tests/test_auth.py
import pytest
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

@pytest.fixture
def test_user_data():
    return {
        "email": "test@example.com",
        "password": "testpass123",
        "full_name": "Test User"
    }

def test_user_registration(test_user_data):
    response = client.post("/api/v1/auth/register", json=test_user_data)
    assert response.status_code == 201
    assert response.json()["data"]["email"] == test_user_data["email"]

def test_user_login(test_user_data):
    # First register
    client.post("/api/v1/auth/register", json=test_user_data)
    
    # Then login
    response = client.post(
        "/api/v1/auth/login",
        json={"email": test_user_data["email"], "password": test_user_data["password"]}
    )
    assert response.status_code == 200
    assert "access_token" in response.json()["data"]

def test_protected_endpoint_without_token():
    response = client.get("/api/v1/users/me")
    assert response.status_code == 401
```

### 5.2 Frontend Testing

```typescript
// __tests__/components/StockCard.test.tsx
import { render, screen } from '@testing-library/react';
import StockCard from '@/components/stock/StockCard';

describe('StockCard', () => {
  const mockStock = {
    id: 1,
    nse_symbol: 'TCS',
    company_name: 'Tata Consultancy Services',
    current_price: 3450,
    day_change: 85,
    day_change_percent: 1.32,
    market_cap: 860000,
    pe_ratio: 28.5,
    roe: 15.2,
    investment_score: 78,
  };

  it('renders stock information', () => {
    render(<StockCard stock={mockStock} />);
    expect(screen.getByText('TCS')).toBeInTheDocument();
    expect(screen.getByText('₹3,450')).toBeInTheDocument();
    expect(screen.getByText('+1.32%')).toBeInTheDocument();
  });

  it('shows positive change in green', () => {
    render(<StockCard stock={mockStock} />);
    const changeElement = screen.getByText('+1.32%');
    expect(changeElement).toHaveClass('text-green-600');
  });
});
```

---

## 6. DEPLOYMENT CHECKLIST

### 6.1 Pre-Deployment

- [ ] Run all tests (unit, integration, E2E)
- [ ] Code review and approval
- [ ] Security audit completed
- [ ] Performance testing done
- [ ] Database backup strategy confirmed
- [ ] Monitoring and alerting setup
- [ ] Documentation updated
- [ ] API documentation generated
- [ ] Environment variables configured
- [ ] SSL certificates obtained
- [ ] DNS records updated
- [ ] CDN configured

### 6.2 Production Deployment

- [ ] Database migrations run
- [ ] Environment variables set
- [ ] Secrets manager configured
- [ ] Backend deployment
- [ ] Frontend deployment
- [ ] Nginx/reverse proxy configured
- [ ] SSL/TLS enabled
- [ ] Health checks passing
- [ ] Smoke tests completed
- [ ] User acceptance testing

### 6.3 Post-Deployment

- [ ] Monitor error rates
- [ ] Monitor performance metrics
- [ ] Verify all features working
- [ ] Check data integrity
- [ ] Review logs for issues
- [ ] Communicate with users
- [ ] Plan rollback if needed
- [ ] Schedule post-launch review

---

This implementation guide provides a complete roadmap for developing the Indian Stock Market platform from setup through deployment. Follow the phases sequentially and use the checklists to track progress.
