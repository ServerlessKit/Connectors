# Marketplace API Reference

Complete API documentation for the ServerlessKit Connector Marketplace.

## Base URL
```
https://api.serverlesskit.com/v1/marketplace
```

## Authentication
```javascript
const headers = {
  'Authorization': 'Bearer sk_your_api_key',
  'Content-Type': 'application/json'
};
```

## Endpoints

### List Connectors
```http
GET /connectors
```

Query Parameters:
- `category` - Filter by category (payment, communication, etc.)
- `status` - Filter by status (active, pending, deprecated)
- `certification` - Filter by certification level (bronze, silver, gold)
- `author` - Filter by author
- `sort` - Sort by (popularity, rating, revenue, recent)
- `limit` - Results per page (default: 50)
- `offset` - Pagination offset

Response:
```json
{
  "connectors": [
    {
      "id": "stripe",
      "name": "Stripe",
      "description": "Payment processing and subscriptions",
      "category": "payment",
      "author": {
        "id": "serverlesskit",
        "name": "ServerlessKit Team",
        "type": "official"
      },
      "certification": {
        "level": "gold",
        "verified_at": "2024-01-15T10:00:00Z"
      },
      "badges": [
        "official",
        "verified",
        "premium"
      ],
      "stats": {
        "installations": 2847,
        "rating": 4.9,
        "reviews": 234,
        "revenue": 45230
      },
      "pricing": {
        "model": "freemium",
        "base_price": 0,
        "usage_price": 0.001
      },
      "created_at": "2024-01-01T00:00:00Z",
      "updated_at": "2024-01-20T15:30:00Z"
    }
  ],
  "pagination": {
    "total": 54,
    "page": 1,
    "per_page": 50,
    "has_next": true
  }
}
```

### Get Connector Details
```http
GET /connectors/{connector_id}
```

### Install Connector
```http
POST /connectors/{connector_id}/install
```

Request Body:
```json
{
  "workspace_id": "ws_...",
  "config": {
    "api_key": "...",
    "settings": {}
  },
  "version": "1.2.0"
}
```

### Submit Connector for Certification
```http
POST /connectors/submit
```

Request Body:
```json
{
  "name": "my-connector",
  "category": "communication",
  "certification_level": "silver",
  "repository_url": "https://github.com/...",
  "description": "...",
  "pricing_model": "subscription"
}
```

### Get Leaderboard
```http
GET /leaderboard
```

Query Parameters:
- `period` - Time period (week, month, quarter, year, all_time)
- `metric` - Sort by metric (installations, revenue, rating)
- `limit` - Number of results (default: 10)

Response:
```json
{
  "leaderboard": [
    {
      "rank": 1,
      "connector": {
        "id": "stripe",
        "name": "Stripe",
        "author": "ServerlessKit Team"
      },
      "stats": {
        "installations": 2847,
        "revenue": 45230,
        "rating": 4.9,
        "growth": 15.3
      },
      "badges": ["official", "verified", "premium"]
    }
  ],
  "period": "month",
  "generated_at": "2024-01-31T23:59:59Z"
}
```

### Get Developer Analytics
```http
GET /developers/{developer_id}/analytics
```

### Submit Review
```http
POST /connectors/{connector_id}/reviews
```

Request Body:
```json
{
  "rating": 5,
  "title": "Excellent connector!",
  "comment": "Easy to integrate and works perfectly",
  "workspace_id": "ws_..."
}
```
