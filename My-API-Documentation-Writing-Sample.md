This is the technical writing portfolio of Shubham Borude.

# Sample Stripe API Documentation
## Introduction
Use this API for Finance management of online stores.
## How to connect to the stripe API.
To Connect the stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to able to get full access.
## How to Authenticate to the Stripe API
1. Login to stripe API base URL https://api.stripe.com.
2. Click on the API keys.
3. Copy the secret key.
Stripe API supports following type of Authentication:
- Bearer token etc..>  Example how it looks like:
"Authorization: Bearer sk_test_51MWcW1SGoOQ5VhAK1pmZdGFluJHqZ6268uEmMgqXQ2xrlr3l8Y45nuWDw5KS12cEmC1lO2GGOaXd6vAXIzQnaZWz00KIzVN40A" 

## Request and responses of the stripe API.
Types of request and responses.

## Functionality

As a developer using the Stripe API you can: 
1. Check the balance of credit card
2. Refund
### Balance 
You can use the balance request to check the balance on credit card

**GET** operation is only possible for this request, End-point for this operation:

 ****https://api.stripe.com/GET/v1/balance****
## Responses will return standard code
Response code `200:OK`

{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "inr",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "inr",
            "source_types": {
                "card": 0
            }
        }
    ]
}