# Getting Started

This guide will help you set up and run the Box Spread Arbitrage Scanner.

## Prerequisites

- Python 3.8 or higher
- Git
- (Optional) A Deribit account for API credentials

## Installation

1. **Clone the Repository**
```bash
git clone https://github.com/yourusername/box-spread-arbitrage.git
cd box-spread-arbitrage
```

2. **Create and Activate Virtual Environment**
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/MacOS
python -m venv venv
source venv/bin/activate
```

3. **Install Dependencies**
```bash
pip install -r requirements.txt
```

## Configuration

1. **Create Environment File**
   - Copy `.env.example` to `.env`
   ```bash
   cp .env.example .env
   ```

2. **Configure Environment Variables**
   ```dotenv
   # --- Deribit API Configuration ---
   DERIBIT_API_URL = "https://www.deribit.com/api/v2"
   DERIBIT_WS_URL = "wss://www.deribit.com/ws/api/v2"

   # API Credentials (optional for scanner-only mode)
   CLIENT_ID = ''
   CLIENT_SECRET = ''

   # --- Strategy Configuration ---
   RISK_FREE_RATE = 0.05
   OPPORTUNITY_THRESHOLD = 0

   # --- Market Data Configuration ---
   MAX_INSTRUMENTS_PER_WS = 500
   COINS_FOR_INDEX_PRICE = "PAXG,BNB,SOL,XRP"
   DESIRED_COINS_SET = "PAXG,BNB,SOL,XRP"
   FETCH_INSTRUMENT_CURRENCIES = USDC
   ```

3. **Key Configuration Parameters**
   - `RISK_FREE_RATE`: Annual risk-free rate for theoretical calculations
   - `OPPORTUNITY_THRESHOLD`: Minimum profit threshold in USD
   - `COINS_FOR_INDEX_PRICE`: Comma-separated list of coins to monitor
   - `DESIRED_COINS_SET`: Coins to scan for arbitrage opportunities
   - `MAX_INSTRUMENTS_PER_WS`: Maximum instruments per WebSocket connection

## Running the Scanner

1. **Basic Usage**
```bash
python main.py
```

2. **With Custom Log Level**
```bash
# Set environment variable before running
set LOG_LEVEL=DEBUG  # Windows
export LOG_LEVEL=DEBUG  # Linux/MacOS

python main.py
```

## Understanding the Output

The scanner will output several types of information:

1. **Initialization Messages**
```
Loading environment variables...
Starting background data fetching tasks...
Filtered instruments for desired coins: {count}
```

2. **Scan Cycle Updates**
```
--- Scan Cycle Start ---
Checked: X, Found: Y, Skipped (Data): Z, Skipped (ZeroPx): W
```

3. **Opportunity Details** (when found)
```
--- Box Spread Analysis ---
Expiry: {date}
Strikes: Low={K1}, High={K2}
Profit Potential: {amount} USD
```

## Monitoring Performance

Key metrics to watch:
- Scan cycle duration (ms)
- Number of opportunities found
- Skipped boxes due to missing data
- Connection status

## Common Issues and Solutions

1. **WebSocket Connection Issues**
   - Check internet connection
   - Verify API endpoints in `.env`
   - Ensure no firewall blocking WebSocket connections

2. **Missing Market Data**
   - Verify coins are correctly configured
   - Check if instruments are available on Deribit
   - Ensure market is open and active

## Next Steps

1. Review the [Technical Documentation](Technical-Documentation) for detailed understanding
2. Check [Development](Development) for contributing guidelines
3. Configure alerting and monitoring as needed

## Safety Notes

- Start with small sets of instruments while testing
- Monitor system resource usage
- Be aware of API rate limits
- Use testnet for initial testing
- Change threshold variable to negative values as a proxy for testing.

For more detailed information, see:
- [Technical Documentation](Technical-Documentation)
- [API Reference](API-Reference)
- [FAQ](FAQ)