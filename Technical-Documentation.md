# Technical Documentation

## Architecture Overview

### Component Diagram
```
[HTTP Fetcher] ---> [Initial Instruments & Data]
       |
       v
[WebSocket Clients] <--- Market Data ---> [Deribit API]
       |                                       ^
       v                                       |
[Market Data Cache] <--> [Scanner Service] ----+
       |                      |
       v                      v
[Index Prices] -----> [Box Arbitrage Analysis]
```

### Key Components

#### 1. API Layer (`arb/api/`)
- **HTTPMarketDataFetcher**: Initial data fetching via REST API
- **MultiWSMarketDataFetcher**: WebSocket connection management
- **DeribitAPIClient**: Authenticated API interactions

#### 2. Models (`arb/models/`)
- **BoxArbitrage**: Core arbitrage calculations and opportunity detection
- **ArbitrageOpportunity**: Base class for arbitrage strategies

#### 3. Services (`arb/services/`)
- **BoxArbitrageScannerWS**: Main scanning logic and opportunity detection

#### 4. Utilities (`arb/utils/`)
- **FeeCalculator**: Deribit fee structure calculations
- **Global State Management**: Index price tracking
- **Logging Configuration**: Structured logging setup

## Data Flow

### 1. Initialization Phase
1. Load configuration from environment variables
2. Establish WebSocket connections for market data
3. Fetch initial instrument list via HTTP
4. Initialize scanners for configured coins

### 2. Continuous Operation
1. Receive real-time market data via WebSocket
2. Update index prices and market data caches
3. Scan for arbitrage opportunities
4. Log potential opportunities exceeding threshold

## Box Spread Implementation

### Theory
A box spread combines two call-put pairs at different strikes:
```
Long Box:
- Buy Call @ K_low
- Sell Put @ K_low
- Sell Call @ K_high
- Buy Put @ K_high

Theoretical Value = e^(-rT) * (K_high - K_low)
```

### Key Calculations
1. **Theoretical Value**:
```python
payoff = K_high - K_low
pv_payoff = math.exp(-settings.RISK_FREE_RATE * T) * payoff
theoretical_value = pv_payoff * contract_size  # For linear options
```

2. **Fee Structure**:
- Linear (USDC) options: Fee based on index value or premium
- Execution fee: min(0.05% of index value, 12.5% of premium)
- Settlement fee: min(0.015% of index value, 12.5% of premium)

## Market Data Handling

### WebSocket Channels
- Primary: `ticker.{instrument_name}.100ms`
- Format: Full ticker snapshots
- Data includes:
  - `best_ask_price`/`best_bid_price`
  - `best_ask_amount`/`best_bid_amount` (in underlying units)
  - `greeks`, `index_price`, `mark_iv`, `timestamps` 

### Contract Multipliers
Important multipliers for USDC-settled options:
- SOL: 10
- XRP: 1000
- BNB: 1
- PAXG: 1

## Performance Considerations

### Latency Sources
1. WebSocket message processing
2. Strike combination iterations
3. Fee calculations
4. Opportunity validation

### Optimization Points
1. Efficient strike pair generation
2. Smart filtering of invalid combinations
3. Cache management for market data

## Error Handling

### Connection Management
- Automatic WebSocket reconnection
- Connection state validation
- Message queue monitoring

### Data Validation
- Price sanity checks
- Quote presence verification
- Amount validation

## Configuration Parameters

### Key Settings
```python
MAX_INSTRUMENTS_PER_WS = 500
RISK_FREE_RATE = 0.05
OPPORTUNITY_THRESHOLD = 0  # Configurable profit threshold
```

### Environment Variables
See `.env.example` for complete configuration options.

## Logging and Monitoring

### Log Levels
- DEBUG: Detailed operation tracking
- INFO: General operation status
- WARNING: Potential issues
- ERROR: Operation failures

### Key Metrics
1. Scan cycle duration
2. Number of opportunities found
3. Skipped combinations
4. Connection status

## Safety Measures

1. Graceful shutdown handling
2. Connection state validation
3. Data freshness checks
4. Amount and price validation
5. Error recovery mechanisms