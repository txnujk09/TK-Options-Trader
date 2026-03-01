# TK Options Trading Platform
A full-stack options trading simulator with Monte Carlo & Black-Scholes pricing, real-time Greeks calculation, and a robust order-matching engine — built with Python, Flask, and SQLite.

---

## Overview

A web-based options trading simulation platform that replicates real-world market conditions. Designed for educational use, quantitative finance research, and algorithmic trading development.

**Core capabilities:**
- **Option Pricing** — Monte Carlo simulation and Black-Scholes analytical model for European option valuation
- **Greeks Calculator** — Real-time computation of Delta, Gamma, Theta, Vega, and Rho for risk analysis
- **Order Matching Engine** — Bid-ask trade execution using a merge sort-based matching algorithm
- **Portfolio Management** — Real-time balance updates, position tracking, and P&L calculation
- **Market Simulation** — Geometric Brownian Motion (GBM) for realistic stock price path generation
- **Live Data Integration** — Yahoo Finance API for dynamic option chain valuation

---

## Architecture

```
TK-Options-Trader/
├── app/                    # Flask application
│   ├── routes/             # API endpoints & page routing
│   ├── models/             # SQLAlchemy database models
│   ├── services/           # Business logic layer
│   │   ├── pricing.py      # Monte Carlo & Black-Scholes engines
│   │   ├── greeks.py       # Options Greeks computation
│   │   └── matching.py     # Order matching engine
│   └── templates/          # Jinja2 HTML templates
├── static/                 # CSS, JS, assets
├── tests/                  # Unit & integration tests
├── setup_db.py             # Database initialisation
└── requirements.txt        # Python dependencies
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.10+, Flask, SQLAlchemy |
| Database | SQLite |
| Pricing Models | Monte Carlo simulation, Black-Scholes |
| Market Data | Yahoo Finance API |
| Frontend | HTML/CSS, JavaScript |
| Testing | pytest, coverage |

---

## Getting Started

### Prerequisites
- Python 3.10+
- pip

### Installation

```bash
# Clone the repository
git clone https://github.com/txnujk09/TK-Options-Trader.git
cd TK-Options-Trader

# Install dependencies
pip install -r requirements.txt

# Initialise the database
python setup_db.py

# Run the application
flask run
```

The app will be available at `http://localhost:5000`.

---

## Key Features

### Monte Carlo Option Pricing
Simulates thousands of GBM price paths to estimate option fair value, with configurable parameters for number of simulations, time steps, volatility, and risk-free rate.

### Black-Scholes Analytical Pricing
Closed-form European option pricing with full Greeks output for instantaneous risk measurement.

### Order Matching Engine
Processes limit and market orders with price-time priority, using merge sort for efficient bid-ask matching across the order book.

### User Authentication
Flask-based session management with secure login, registration, and portfolio isolation per user.

---

## Testing

```bash
# Run tests with coverage
pytest --cov=app tests/
```

---

## Future Improvements
- [ ] Implied volatility surface fitting
- [ ] Options strategy builder (spreads, straddles, iron condors)
- [ ] WebSocket-based real-time price streaming
- [ ] Historical backtesting module

---

## Author

**Tanuj Kakumani** — BSc Economics, Finance & Data Science, Imperial College London

Built as a personal project to deepen understanding of derivatives pricing, market microstructure, and full-stack development.
Built as a personal project to deepen understanding of derivatives pricing, market microstructure, and full-stack development.
