# Finance Analytics Platform - Ultimate Version

A premium AI-powered finance analytics web platform with advanced charting, technical analysis, and real-time insights.

![Python](https://img.shields.io/badge/python-3.9+-blue.svg)
![React](https://img.shields.io/badge/react-18+-61dafb.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-latest-009688.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## ✨ Features

### Premium UI/UX
- **Gaming-Inspired Design**: Dark theme with neon accents and glassmorphism effects
- **Smooth Animations**: Framer Motion for fluid transitions
- **Responsive Design**: Works beautifully on all screen sizes
- **Premium Typography**: Google Fonts (Inter & Outfit)

### Advanced Analytics
- **Technical Indicators**: SMA, EMA, RSI, MACD, Bollinger Bands
- **Multiple Chart Types**: Candlestick, Line, Area, Volume
- **AI-Powered Insights**: Gemini AI integration for intelligent analysis
- **Peer Comparison**: Radar charts and comprehensive metrics
- **Valuation Models**: DCF, Piotroski F-Score, Altman Z-Score

### Core Features
- **Stock Screener**: Filter by sector, P/E, ROE, market cap
- **Portfolio Tracker**: Track holdings, P&L, allocation
- **Watchlist**: Monitor favorite stocks with real-time updates
- **News Feed**: Latest news with sentiment analysis
- **BI Integration**: Embedded Looker Studio reports
- **PDF Reports**: Export comprehensive analysis

### Real-time Data
- **Live Price Updates**: Auto-refresh every 30 seconds
- **Price Alerts**: Notifications for price changes
- **Market Data**: Yahoo Finance integration

## 🚀 Quick Start (Local)

### Prerequisites
- Python 3.9+
- Node.js 18+
- Git (for cloning)

### Backend Setup

1. Navigate to `backend`:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the server:
   ```bash
   python -m uvicorn app.main:app --reload --port 8000
   ```
   
   API will be at `http://localhost:8000`

### Frontend Setup

1. Navigate to `frontend`:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the dev server:
   ```bash
   npm run dev
   ```
   
   App will be at `http://localhost:5173`

## 📁 Project Structure

```
finance-analytics-platform/
├── backend/              # FastAPI backend
│   ├── app/
│   │   ├── main.py      # Main application
│   │   ├── models.py    # Database models
│   │   ├── routers/     # API endpoints
│   │   ├── services/    # Business logic
│   │   └── workflows/   # Scheduled tasks
│   └── requirements.txt
│
├── frontend/            # React + Vite frontend
│   ├── src/
│   │   ├── pages/      # 5 main pages
│   │   ├── components/ # Reusable components
│   │   └── index.css   # Design system
│   └── package.json
│
├── database/           # Database schema
└── README.md
```

## 🎨 Pages

1. **Home** - Stock search and recent companies
2. **Dashboard** - Comprehensive stock analysis with 5 tabs:
   - Overview: Charts, AI insights, peer comparison
   - Technical Analysis: Advanced charts with indicators
   - Peer Comparison: Radar charts and tables
   - News & Insights: News feed with sentiment
   - BI Reports: Embedded Looker Studio
3. **Screener** - Filter and discover stocks
4. **Portfolio** - Track investments and P&L
5. **Watchlist** - Monitor favorite stocks

## 🛠️ Tech Stack

### Frontend
- **Framework**: React 18 with Vite
- **Styling**: TailwindCSS + Custom CSS
- **Animations**: Framer Motion
- **Charts**: Recharts, Lightweight Charts
- **Icons**: Lucide React
- **Notifications**: React Hot Toast

### Backend
- **Framework**: FastAPI
- **Database**: SQLAlchemy (SQLite/PostgreSQL)
- **Data Source**: yfinance (Yahoo Finance)
- **AI**: Google Gemini API
- **News**: NewsAPI
- **Technical Analysis**: pandas-ta
- **Scheduling**: APScheduler
- **PDF Generation**: FPDF

## 📊 API Endpoints

- `GET /` - API status
- `GET /companies` - List all companies
- `POST /companies/` - Add new company
- `GET /dashboard/{id}` - Get dashboard data
- `GET /reports/pdf/{id}` - Generate PDF report

## 🚢 Deployment

See [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) for full instructions on deploying to:
- **Backend**: Render.com
- **Frontend**: Vercel
- **Database**: Supabase (PostgreSQL)

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the backend directory:

```env
DATABASE_URL=sqlite:///./finance.db
GEMINI_API_KEY=your_api_key_here
NEWS_API_KEY=your_api_key_here
```

### Frontend Configuration

Update API URL in frontend if needed:

```javascript
// In src/pages/*.jsx
const API_URL = import.meta.env.VITE_API_URL || "http://localhost:8000";
```

## 📝 License

MIT License - feel free to use this project for learning or commercial purposes.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.

## 🌟 Acknowledgments

- Yahoo Finance for market data
- Google Gemini for AI capabilities
- Recharts for beautiful charts
- Framer Motion for smooth animations

---

**Made with ❤️ using React, FastAPI, and AI**
