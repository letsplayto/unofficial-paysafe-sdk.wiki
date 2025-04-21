🧾 Overview

unofficial-paysafe-sdk is the first unofficial Python SDK for the Paysafe REST API.
This SDK allows developers to integrate card payments into games, web apps, bots, automation scripts, and other Python projects easily — without manually dealing with raw HTTP requests.

Supports:

    ✅ Card Authorization

    ✅ Capture

    ✅ Refunds

    ✅ Async usage (for event loops/game engines)

    ✅ CLI tool for terminal payments

    ✅ PyPI packaging & MIT licensed

    ⚠️ This SDK is not officially affiliated with Paysafe. It’s a developer-led project to empower the community.
-----------------------------------------------------------------------------------------------------------------
🚀 Setup Guide (Step-by-Step)
🔐 Step 1: Create a Paysafe Developer Account

    Visit: developer.paysafe.com

    Sign up and log in

    Go to your project settings

    Locate:

        API Key

        API Secret

        Merchant Account ID

💡 Use the TEST environment during development.
-----------------------------------------------------------------------------------------------------------------
📦 Step 2: Install the SDK

Install via pip:

`pip install unofficial-paysafe-sdk`

Alternatively, clone the repo:

`git clone https://github.com/letsplayto/unofficial-paysafe-sdk.git
cd unofficial-paysafe-sdk
pip install -e .
`
---------------------------------------------------------------------
🧠 Step 3: Example Usage (Sync Client)

from paysafe import PaysafeClient

client = PaysafeClient("API_KEY", "API_SECRET", environment="TEST")

response = client.payments.authorize_card({
    "merchantAccountId": "YOUR_MERCHANT_ID",
    "amount": 1000,
    "card": {
        "cardNum": "4111111111111111",
        "cvv": "123",
        "expiryMonth": 12,
        "expiryYear": 2025
    },
    "billingDetails": {
        "street": "100 Queen St",
        "city": "Toronto",
        "country": "CA"
    }
})

print(response)
----------------------------------------------------------
⏱️ Step 4: Async Usage
Useful for game loops, FastAPI, or Discord bots.
----------------------------------------------------------
import asyncio
from paysafe.async_support import AsyncPaysafeClient

client = AsyncPaysafeClient("API_KEY", "API_SECRET")

async def main():
    result = await client.authorize_card({
        "merchantAccountId": "YOUR_MERCHANT_ID",
        "amount": 1000,
        "card": {
            "cardNum": "4111111111111111",
            "cvv": "123",
            "expiryMonth": 12,
            "expiryYear": 2025
        },
        "billingDetails": {
            "street": "Game Dev Lane",
            "city": "Unityville",
            "country": "US"
        }
    })
    print(result)

asyncio.run(main())
----------------------------------------------------------
💻 Step 5: CLI Tool
Authorize a payment via terminal:
`python -m paysafe.cli --key API_KEY --secret API_SECRET --merchant MERCHANT_ID --amount 5000`
-------------------------------------------------------------------------------------------------
🧪 Test Your Integration
Use run_test.py with environment variables set:

export PS_API_KEY="your_key"
export PS_API_SECRET="your_secret"
python run_test.py
