# Code Reference

## Core Components

### BoxArbitrageScannerWS
Main scanner class that identifies arbitrage opportunities.
```python
BoxArbitrageScannerWS(
    ws_fetcher: MultiWSMarketDataFetcher,
    currency: str,
    coins: List[str],
    opportunity_threshold: float = 0.0,
    hold_to_expiry: bool = True,
    instruments: Optional[List[Dict[str, Any]]] = None
)
```
Key methods:
- `find_opportunities()`: Scans for box spread opportunities exceeding the threshold

### MultiWSMarketDataFetcher
Manages WebSocket connections for real-time market data.
```python
MultiWSMarketDataFetcher(
    instruments: List[str], 
    heartbeat_interval: int = 30
)
```
Key methods:
- `get_ticker()`: Retrieves latest ticker data for an instrument
- `run()`: Starts the WebSocket connection and data fetching

### BoxArbitrage
Represents and analyzes a box spread opportunity.
```python
BoxArbitrage(
    coin: str,
    expiry: datetime.date,
    K_low: float,
    K_high: float,
    call_low_order: Dict[str, Any],
    put_low_order: Dict[str, Any],
    call_high_order: Dict[str, Any],
    put_high_order: Dict[str, Any],
    T: float,
    threshold: float,
    underlying_price: float,
    contract_size: float,
    hold_to_expiry: bool = True
)
```
Key methods:
- `check_opportunity()`: Checks if a profitable opportunity exists
- `print_details()`: Prints formatted opportunity details

## Utility Functions

### Fee Calculations
```python
FeeCalculator.compute_usdc_linear_option_taker_fee_leg(
    premium_per_unit: float,
    index_price: float,
    contract_size: float,
    hold_to_expiry: bool = True
) -> float
```

### Logging Configuration
```python
setup_logging(
    level=logging.INFO,
    log_to_file: bool = False,
    log_filename: str = "deribit_arb_bot.log"
)
```

## Configuration

### Environment Variables
See [Getting Started](Getting-Started#configuration) for details on configuring:
- API connection settings
- Market data parameters
- Scanning thresholds
- Asset selection