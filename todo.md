# Trading Dashboard TODO

## Database & Backend
- [x] Create database schema: trades, bot_config, bot_status tables
- [x] Implement trade CRUD operations in server/db.ts
- [x] Create tRPC procedures for trades (list, create, update)
- [x] Create tRPC procedures for bot config (get, update)
- [x] Create tRPC procedures for bot status (get, update)
- [x] Create REST API endpoints for Python integration (POST trades, GET history, POST status, GET config)
- [x] Implement bot status tracking with heartbeat
- [x] Set up notifications system for trade execution, stop-loss, and errors

## Dashboard UI - Core
- [x] Create dark-themed DashboardLayout with sidebar navigation
- [x] Build dashboard overview page with key metrics (P&L, win rate, trades count, max drawdown)
- [x] Build live trade log table with sorting and filtering
- [x] Build portfolio positions panel showing open positions and unrealized P&L
- [x] Create real-time status indicator (bot state, last heartbeat, connection)

## Charts & Analytics
- [x] Build P&L chart with Recharts (daily/weekly/monthly filters)
- [x] Build equity curve visualization
- [x] Create trade analytics page with performance breakdown by symbol
- [x] Implement win/loss ratio and average trade duration analytics
- [x] Show best/worst trades analytics

## Bot Controls & Settings
- [x] Build AI workflow control panel (start, stop, pause)
- [x] Create risk parameter configuration (max position size, stop-loss %)
- [x] Implement trading strategy selection dropdown
- [x] Add real-time validation for risk parameters

## Notifications & Automation
- [x] Implement real-time trade execution notifications
- [x] Implement stop-loss event notifications
- [x] Implement error notifications
- [x] Set up automated daily end-of-day report (cron schedule)
- [x] Create daily report template with P&L, win rate, top trades
- [x] Create comprehensive API documentation for Python integration

## Polish & Testing
- [x] Verify dark theme consistency across all pages
- [x] Test responsive design on mobile/tablet
- [x] Test Python REST API integration
- [x] Verify all tRPC procedures work correctly (14 tests passing)
- [x] Test notifications delivery
- [x] Verify cron job execution for daily reports
- [x] Performance optimization and loading states
