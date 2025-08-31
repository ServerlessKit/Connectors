# Stripe Connector

Official ServerlessKit connector for Stripe payment processing and subscription management.

## Features

- **Payment Processing**: Create payment intents, handle payments
- **Subscription Management**: Create, update, and cancel subscriptions  
- **Customer Management**: Create and manage customer records
- **Webhook Handling**: Process Stripe webhook events
- **Usage Metering**: Track usage for subscription billing

## Setup

1. Get your Stripe API keys from [Stripe Dashboard](https://dashboard.stripe.com/apikeys)
2. Install connector: `sk connectors install stripe`
3. Configure credentials: `sk connectors configure stripe`

## Usage

```python
# Python
stripe = sk.connectors.get("stripe")

# Create customer
customer = stripe.create_customer(
    email="user@example.com",
    name="John Doe"
)

# Create payment intent
payment = stripe.create_payment_intent(
    amount=2000,  # $20.00
    currency="usd",
    customer_id=customer.id
)
```