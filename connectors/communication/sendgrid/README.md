# SendGrid Connector

ServerlessKit connector for SendGrid email delivery service.

## Setup

1. Get SendGrid API key from [SendGrid Dashboard](https://app.sendgrid.com/settings/api_keys)
2. Install connector: `sk connectors install sendgrid`
3. Configure credentials: `sk connectors configure sendgrid`

## Usage

```python
sendgrid = sk.connectors.get("sendgrid")

sendgrid.send_email(
    to="user@example.com",
    subject="Welcome to our platform!",
    html_content="<h1>Welcome!</h1><p>Thanks for signing up.</p>",
    from_email="noreply@myapp.com"
)
```