# Trading Dashboard API Integration Guide

This document provides comprehensive instructions for integrating your Python AI trading system with the Trading Dashboard.

## Overview

The Trading Dashboard exposes a REST API that allows your Python trading bot to:
- Submit executed trades in real-time
- Update bot status and configuration
- Retrieve trade history and current positions
- Send heartbeat signals to keep the connection alive

All API endpoints require authentication via Bearer token.

## Authentication

All API requests must include an `Authorization` header with a Bearer token:

```
Authorization: Bearer YOUR_API_KEY
```

The API key is configured via the `TRADING_API_KEY` environment variable. Default: `default-api-key`

## Base URL

```
https://your-dashboard-url.manus.space
```

## Endpoints

### 1. Create a Trade

**Endpoint:** `POST /api/trades`

**Description:** Submit a newly executed trade to the dashboard.

**Request Body:**
```json
{
  "userId": 1,
  "symbol": "AAPL",
  "entryPrice": 150.25,
  "quantity": 10,
  "side": "long",
  "entryTime": "2026-05-29T14:30:00Z",
  "strategy": "momentum",
  "notes": "Optional trade notes"
}
```

**Response:**
```json
{
  "success": true,
  "trade": {
    "id": 123,
    "userId": 1,
    "symbol": "AAPL",
    "entryPrice": "150.25",
    "quantity": "10",
    "side": "long",
    "status": "open",
    "entryTime": "2026-05-29T14:30:00.000Z",
    ...
  }
}
```

**Example (Python):**
```python
import requests
from datetime import datetime

api_key = "your-api-key"
headers = {"Authorization": f"Bearer {api_key}"}

trade_data = {
    "userId": 1,
    "symbol": "AAPL",
    "entryPrice": 150.25,
    "quantity": 10,
    "side": "long",
    "entryTime": datetime.utcnow().isoformat() + "Z",
    "strategy": "momentum"
}

response = requests.post(
    "https://your-dashboard.manus.space/api/trades",
    json=trade_data,
    headers=headers
)
print(response.json())
```

### 2. Get Trade History

**Endpoint:** `GET /api/trades`

**Description:** Retrieve historical trades for a user.

**Query Parameters:**
- `userId` (required): User ID
- `limit` (optional): Number of trades to return (default: 100, max: 500)
- `offset` (optional): Number of trades to skip (default: 0)

**Response:**
```json
{
  "success": true,
  "trades": [...],
  "count": 50
}
```

**Example (Python):**
```python
response = requests.get(
    "https://your-dashboard.manus.space/api/trades",
    params={"userId": 1, "limit": 100},
    headers=headers
)
trades = response.json()["trades"]
```

### 3. Update a Trade

**Endpoint:** `PUT /api/trades/:id`

**Description:** Update an existing trade (typically to close it and record exit price/P&L).

**Request Body:**
```json
{
  "exitPrice": 152.50,
  "exitTime": "2026-05-29T15:45:00Z",
  "status": "closed",
  "pnl": 225.00,
  "pnlPercent": 1.50,
  "notes": "Closed due to profit target"
}
```

**Response:**
```json
{
  "success": true,
  "trade": { ... }
}
```

**Example (Python):**
```python
trade_update = {
    "exitPrice": 152.50,
    "exitTime": datetime.utcnow().isoformat() + "Z",
    "status": "closed",
    "pnl": 225.00,
    "pnlPercent": 1.50
}

response = requests.put(
    f"https://your-dashboard.manus.space/api/trades/123",
    json=trade_update,
    headers=headers
)
```

### 4. Get Bot Configuration

**Endpoint:** `GET /api/bot/config`

**Description:** Retrieve the current bot configuration and risk parameters.

**Query Parameters:**
- `userId` (required): User ID

**Response:**
```json
{
  "success": true,
  "config": {
    "id": 1,
    "userId": 1,
    "maxPositionSize": "10000",
    "stopLossPercent": "2",
    "takeProfitPercent": "5",
    "selectedStrategy": "momentum",
    "tradingEnabled": "enabled",
    "maxDailyLoss": null
  }
}
```

**Example (Python):**
```python
response = requests.get(
    "https://your-dashboard.manus.space/api/bot/config",
    params={"userId": 1},
    headers=headers
)
config = response.json()["config"]
print(f"Max Position Size: ${config['maxPositionSize']}")
print(f"Stop Loss: {config['stopLossPercent']}%")
```

### 5. Update Bot Configuration

**Endpoint:** `POST /api/bot/config`

**Description:** Update bot configuration and risk parameters.

**Request Body:**
```json
{
  "userId": 1,
  "maxPositionSize": 15000,
  "stopLossPercent": 3,
  "takeProfitPercent": 6,
  "selectedStrategy": "mean-reversion",
  "tradingEnabled": "enabled"
}
```

**Response:**
```json
{
  "success": true,
  "config": { ... }
}
```

### 6. Get Bot Status

**Endpoint:** `GET /api/bot/status`

**Description:** Get the current operational status of the bot.

**Query Parameters:**
- `userId` (required): User ID

**Response:**
```json
{
  "success": true,
  "status": {
    "id": 1,
    "userId": 1,
    "state": "running",
    "lastHeartbeat": "2026-05-29T14:45:00.000Z",
    "isConnected": "connected",
    "totalTradesDay": 5,
    "dailyPnl": "450.00",
    "lastErrorMessage": null,
    "lastErrorTime": null
  }
}
```

### 7. Update Bot Status

**Endpoint:** `POST /api/bot/status`

**Description:** Update bot operational status and daily statistics.

**Request Body:**
```json
{
  "userId": 1,
  "state": "running",
  "isConnected": "connected",
  "totalTradesDay": 5,
  "dailyPnl": 450.00,
  "lastErrorMessage": null
}
```

**Response:**
```json
{
  "success": true,
  "status": { ... }
}
```

**Example (Python):**
```python
status_update = {
    "userId": 1,
    "state": "running",
    "isConnected": "connected",
    "totalTradesDay": 5,
    "dailyPnl": 450.00
}

response = requests.post(
    "https://your-dashboard.manus.space/api/bot/status",
    json=status_update,
    headers=headers
)
```

### 8. Bot Heartbeat

**Endpoint:** `POST /api/bot/heartbeat`

**Description:** Send a keep-alive signal to maintain connection status.

**Request Body:**
```json
{
  "userId": 1
}
```

**Response:**
```json
{
  "success": true,
  "status": { ... }
}
```

**Example (Python):**
```python
# Send heartbeat every 30 seconds
import time
import threading

def send_heartbeat():
    while True:
        try:
            requests.post(
                "https://your-dashboard.manus.space/api/bot/heartbeat",
                json={"userId": 1},
                headers=headers
            )
        except Exception as e:
            print(f"Heartbeat error: {e}")
        time.sleep(30)

# Run in background thread
heartbeat_thread = threading.Thread(target=send_heartbeat, daemon=True)
heartbeat_thread.start()
```

## Complete Python Integration Example

```python
import requests
from datetime import datetime
import time
import threading

class TradingDashboardClient:
    def __init__(self, base_url, api_key, user_id):
        self.base_url = base_url
        self.user_id = user_id
        self.headers = {"Authorization": f"Bearer {api_key}"}
    
    def submit_trade(self, symbol, entry_price, quantity, side, strategy=None):
        """Submit a new trade"""
        data = {
            "userId": self.user_id,
            "symbol": symbol,
            "entryPrice": entry_price,
            "quantity": quantity,
            "side": side,
            "entryTime": datetime.utcnow().isoformat() + "Z",
            "strategy": strategy
        }
        response = requests.post(
            f"{self.base_url}/api/trades",
            json=data,
            headers=self.headers
        )
        return response.json()
    
    def close_trade(self, trade_id, exit_price, pnl, pnl_percent):
        """Close an open trade"""
        data = {
            "exitPrice": exit_price,
            "exitTime": datetime.utcnow().isoformat() + "Z",
            "status": "closed",
            "pnl": pnl,
            "pnlPercent": pnl_percent
        }
        response = requests.put(
            f"{self.base_url}/api/trades/{trade_id}",
            json=data,
            headers=self.headers
        )
        return response.json()
    
    def update_status(self, state, is_connected, total_trades, daily_pnl):
        """Update bot status"""
        data = {
            "userId": self.user_id,
            "state": state,
            "isConnected": is_connected,
            "totalTradesDay": total_trades,
            "dailyPnl": daily_pnl
        }
        response = requests.post(
            f"{self.base_url}/api/bot/status",
            json=data,
            headers=self.headers
        )
        return response.json()
    
    def get_config(self):
        """Get current bot configuration"""
        response = requests.get(
            f"{self.base_url}/api/bot/config",
            params={"userId": self.user_id},
            headers=self.headers
        )
        return response.json()["config"]
    
    def send_heartbeat(self):
        """Send heartbeat to keep connection alive"""
        response = requests.post(
            f"{self.base_url}/api/bot/heartbeat",
            json={"userId": self.user_id},
            headers=self.headers
        )
        return response.json()

# Usage
client = TradingDashboardClient(
    base_url="https://your-dashboard.manus.space",
    api_key="your-api-key",
    user_id=1
)

# Submit a trade
trade = client.submit_trade(
    symbol="AAPL",
    entry_price=150.25,
    quantity=10,
    side="long",
    strategy="momentum"
)
trade_id = trade["trade"]["id"]

# Close the trade
client.close_trade(
    trade_id=trade_id,
    exit_price=152.50,
    pnl=225.00,
    pnl_percent=1.50
)

# Update status
client.update_status(
    state="running",
    is_connected="connected",
    total_trades=5,
    daily_pnl=450.00
)

# Start heartbeat in background
def heartbeat_loop():
    while True:
        try:
            client.send_heartbeat()
        except Exception as e:
            print(f"Heartbeat error: {e}")
        time.sleep(30)

heartbeat_thread = threading.Thread(target=heartbeat_loop, daemon=True)
heartbeat_thread.start()
```

## Error Handling

All endpoints return appropriate HTTP status codes:
- `200`: Success
- `400`: Bad request (missing or invalid parameters)
- `401`: Unauthorized (invalid API key)
- `404`: Resource not found
- `500`: Server error

Error responses include an `error` field:
```json
{
  "error": "Invalid API key"
}
```

## Rate Limiting

No rate limiting is currently enforced, but it's recommended to:
- Send heartbeats every 30 seconds
- Batch trade submissions when possible
- Avoid rapid repeated requests to the same endpoint

## Notifications

The dashboard sends real-time notifications for:
- Trade execution
- Stop-loss events
- Bot errors
- Daily performance reports

These are sent automatically and do not require API calls.

## Support

For issues or questions about the API integration, please refer to the dashboard documentation or contact support.
