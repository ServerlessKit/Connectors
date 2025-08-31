# Connector Development Guide

Complete guide for building, testing, and publishing ServerlessKit connectors.

## Prerequisites

- Python 3.8+ or Node.js 16+
- ServerlessKit CLI installed: `npm install -g @serverlesskit/cli`
- Git and GitHub account
- Stripe Connect account (for revenue payouts)

## Quick Start

### 1. Scaffold New Connector

```bash
# Create new connector from template
sk connector create my-awesome-service --type=communication

# This creates:
# connectors/communication/my-awesome-service/
# ├── connector.py (or connector.ts)
# ├── config.yml
# ├── README.md
# ├── tests/
# └── docs/
```

### 2. Implement Required Methods

Every connector must implement these core methods:

```python
class MyAwesomeServiceConnector:
    def __init__(self, config):
        self.config = config
        self.client = self._initialize_client()
    
    def authenticate(self):
        """Validate credentials and establish connection"""
        pass
    
    def test_connection(self):
        """Test that the connector can reach the service"""
        pass
    
    def get_rate_limits(self):
        """Return current rate limit status"""
        pass
    
    def handle_webhook(self, payload):
        """Process incoming webhooks from the service"""
        pass
```

## Configuration Schema

Define your connector's configuration in `config.yml`:

```yaml
name: my-awesome-service
version: 1.0.0
author: Your Name
email: your.email@example.com
category: communication
description: "Connector for My Awesome Service"

# Required credentials
credentials:
  api_key:
    type: string
    required: true
    description: "API key from My Awesome Service dashboard"
  base_url:
    type: string  
    default: "https://api.myawesomeservice.com"
    description: "API base URL"

# Supported methods
methods:
  - name: send_message
    description: "Send a message"
    parameters:
      channel: {type: string, required: true}
      text: {type: string, required: true}
      
  - name: list_channels
    description: "List available channels"
    parameters: {}

# Rate limiting
rate_limits:
  requests_per_minute: 60
  burst_limit: 100

# Webhook support
webhooks:
  supported: true
  events: ["message.sent", "channel.created"]
```

## Revenue Integration

### Stripe Metering Setup

```python
# Track usage for revenue sharing
def send_message(self, channel, text):
    result = self._send_message_impl(channel, text)
    
    # Track usage for billing
    self.track_usage('api_calls', 1, {
        'method': 'send_message',
        'connector': 'my-awesome-service',
        'user_id': self.context.user_id
    })
    
    return result
```

## Support & Resources

### Getting Help
- **Discord**: Join #connector-development channel
- **Office Hours**: Weekly office hours every Thursday 2-3pm PT
- **Email**: connectors@serverlesskit.com
- **GitHub**: Open issues in this repository

**Ready to build your first connector?** Start with `sk connector create <name>` and join our thriving community of connector developers!