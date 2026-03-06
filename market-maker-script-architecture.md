# Market Maker Lookup Script - Architecture Design

## Overview
A lightweight Python script that accepts a stock ticker (e.g., TSLA or $TSLA) and prints the market makers for that stock.

---

## Script Requirements

### Functional Requirements
1. Accept ticker input from command line or interactive prompt
2. Handle both formats: "TSLA" and "$TSLA"
3. Fetch market maker data using free APIs
4. Display market makers in a clean, readable format
5. Handle errors gracefully (invalid ticker, API failures, etc.)

### Non-Functional Requirements
- Lightweight and fast execution
- Minimal dependencies
- No API keys required (use free tiers)
- Cross-platform compatibility (Windows, macOS, Linux)
- Clear, user-friendly output

---

## Technical Architecture

### Language: Python 3.7+
**Rationale:**
- Widely available and easy to install
- Excellent HTTP library support (requests)
- Built-in JSON parsing
- Cross-platform compatibility
- Simple syntax for quick scripts

### Dependencies
```python
# Required packages
requests>=2.28.0  # HTTP requests
```

**Rationale:**
- Minimal dependencies to keep script lightweight
- requests is the de facto standard for HTTP in Python
- No heavy data science libraries needed

---

## Data Sources and APIs

### Primary Data Sources

#### 1. IEX Cloud (Free Tier)
- **Endpoint**: `/stock/{symbol}/quote` and `/stock/{symbol}/company`
- **Rate Limit**: 100,000 requests/month (free tier)
- **No API Key Required**: For basic endpoints
- **Market Maker Data**: Limited, but provides exchange info

#### 2. Alpha Vantage (Free Tier)
- **Endpoint**: `GLOBAL_QUOTE` and `SYMBOL_SEARCH`
- **Rate Limit**: 500 requests/day (free tier)
- **API Key Required**: Free key available
- **Market Maker Data**: Limited, provides exchange info

#### 3. Yahoo Finance (Unofficial API)
- **Endpoint**: Various endpoints via yfinance library
- **Rate Limit**: Reasonable for personal use
- **No API Key Required**
- **Market Maker Data**: Limited, but provides exchange info

#### 4. FINRA BrokerCheck API
- **Endpoint**: Firm search endpoint
- **Rate Limit**: Reasonable
- **No API Key Required**
- **Market Maker Data**: Can verify market makers if known

### Fallback Strategy
Since free APIs have limited market maker data, the script will:
1. First attempt to get exchange information
2. Cross-reference with known market maker lists
3. Provide guidance on where to find complete lists
4. Display available information clearly

---

## Script Flow

```mermaid
flowchart TD
    A[Start Script] --> B{Input Method?}
    B -->|Command Line| C[Parse Argument]
    B -->|Interactive| D[Prompt for Ticker]
    C --> E[Clean Ticker Input]
    D --> E
    E --> F[Validate Ticker Format]
    F --> G{Valid?}
    G -->|No| H[Display Error]
    G -->|Yes| I[Fetch Exchange Info]
    I --> J{API Success?}
    J -->|Yes| K[Get Market Makers]
    J -->|No| L[Try Fallback API]
    L --> M{Fallback Success?}
    M -->|Yes| K
    M -->|No| N[Display Limited Info]
    K --> O[Format Output]
    N --> O
    O --> P[Display Results]
    P --> Q[End Script]
```

---

## Script Components

### 1. Input Handler Module
**Responsibilities:**
- Accept ticker from command line or interactive prompt
- Clean input (remove $ sign, convert to uppercase)
- Validate ticker format (1-5 letters, optional numbers)

**Functions:**
```python
def clean_ticker(ticker: str) -> str
def validate_ticker(ticker: str) -> bool
def get_ticker_input() -> str
```

### 2. Data Fetcher Module
**Responsibilities:**
- Make API requests to fetch stock information
- Handle API rate limits and errors
- Parse JSON responses
- Implement fallback strategies

**Functions:**
```python
def fetch_exchange_info(ticker: str) -> dict
def fetch_from_iex(ticker: str) -> dict
def fetch_from_alphavantage(ticker: str) -> dict
def fetch_from_yahoo(ticker: str) -> dict
```

### 3. Market Maker Lookup Module
**Responsibilities:**
- Map exchange to known market makers
- Cross-reference with exchange lists
- Provide guidance for complete lists

**Functions:**
```python
def get_market_makers_by_exchange(exchange: str) -> list
def get_dmm_for_nyse(ticker: str) -> str
def get_market_makers_for_nasdaq(ticker: str) -> list
```

### 4. Output Formatter Module
**Responsibilities:**
- Format results for terminal display
- Handle different output formats (table, list, etc.)
- Include metadata (exchange, timestamp, data source)

**Functions:**
```python
def format_output(ticker: str, exchange: str, market_makers: list) -> str
def print_results(ticker: str, data: dict)
```

### 5. Error Handler Module
**Responsibilities:**
- Catch and handle exceptions
- Provide user-friendly error messages
- Log errors for debugging

**Functions:**
```python
def handle_api_error(error: Exception)
def handle_invalid_ticker(ticker: str)
def handle_network_error(error: Exception)
```

---

## Data Structures

### Market Maker Database
```python
# NYSE Designated Market Makers (sample)
NYSE_DMM = {
    "AAPL": "Citadel Securities",
    "MSFT": "Virtu Financial",
    # ... more mappings
}

# Nasdaq Market Makers (general list)
NASDAQ_MARKET_MAKERS = [
    "Citadel Securities",
    "Virtu Financial",
    "Jane Street",
    "Susquehanna International",
    "Two Sigma Securities",
    "Wolverine Trading",
    "IMC Trading",
    "Optiver",
    "Flow Traders",
    "Hudson River Trading"
]
```

### API Response Structure
```python
{
    "ticker": "TSLA",
    "exchange": "NASDAQ",
    "company_name": "Tesla, Inc.",
    "market_makers": [
        "Citadel Securities",
        "Virtu Financial",
        "Jane Street",
        # ...
    ],
    "data_source": "IEX Cloud",
    "timestamp": "2026-01-19T22:00:00Z"
}
```

---

## Error Handling Strategy

### Error Types
1. **Invalid Ticker**: User enters non-existent or malformed ticker
2. **API Failure**: API returns error or times out
3. **Network Error**: Connection issues
4. **Rate Limit**: API rate limit exceeded
5. **No Data**: No market maker data available

### Handling Approach
```python
try:
    # Attempt primary API
    data = fetch_from_primary_api(ticker)
except APIError:
    try:
        # Attempt fallback API
        data = fetch_from_fallback_api(ticker)
    except APIError:
        # Display limited info with guidance
        display_limited_info(ticker)
except NetworkError:
    # Display network error message
    display_network_error()
except InvalidTickerError:
    # Display invalid ticker message
    display_invalid_ticker_error(ticker)
```

---

## Output Format

### Standard Output
```
╔════════════════════════════════════════════════════════════╗
║              Market Makers for TSLA (Tesla, Inc.)          ║
╠════════════════════════════════════════════════════════════╣
║ Exchange: NASDAQ                                            ║
║ Data Source: IEX Cloud                                     ║
║ Last Updated: 2026-01-19 22:00:00 UTC                     ║
╠════════════════════════════════════════════════════════════╣
║ Market Makers:                                             ║
║  1. Citadel Securities                                     ║
║  2. Virtu Financial                                       ║
║  3. Jane Street                                            ║
║  4. Susquehanna International                             ║
║  5. Two Sigma Securities                                   ║
╚════════════════════════════════════════════════════════════╝

Note: For complete market maker lists, visit:
  - NASDAQ: https://www.nasdaq.com/market-data/market-makers
  - NYSE: https://www.nyse.com/market-data/market-makers
```

### Minimal Output (for scripting)
```
TSLA|NASDAQ|Citadel Securities,Virtu Financial,Jane Street,Susquehanna International,Two Sigma Securities
```

---

## Usage Examples

### Command Line Usage
```bash
# With ticker argument
python market_maker_lookup.py TSLA

# With $ prefix
python market_maker_lookup.py $TSLA

# Interactive mode
python market_maker_lookup.py
# Enter stock ticker: TSLA
```

### Output Options
```bash
# Standard output (default)
python market_maker_lookup.py TSLA

# Minimal output (for piping)
python market_maker_lookup.py TSLA --minimal

# Verbose output (with debugging)
python market_maker_lookup.py TSLA --verbose
```

---

## Limitations and Considerations

### API Limitations
- Free APIs have rate limits
- Market maker data may not be comprehensive
- Real-time data may require paid subscriptions
- Some APIs require registration

### Data Accuracy
- Market maker assignments change frequently
- Some exchanges don't publish complete lists
- Data may be delayed
- Cross-referencing required for accuracy

### Fallback Behavior
- If APIs fail, script provides guidance
- Not all market makers will be listed
- Users may need to visit exchange websites
- Script prioritizes reliability over completeness

---

## Future Enhancements

### Potential Improvements
1. Add support for bonds, ETFs, options
2. Implement caching to reduce API calls
3. Add batch mode for multiple tickers
4. Create configuration file for API keys
5. Add export functionality (CSV, JSON)
6. Implement database of known market makers
7. Add web scraping for exchange websites
8. Create GUI version

### Advanced Features
1. Real-time monitoring mode
2. Alert system for market maker changes
3. Historical market maker tracking
4. Integration with trading platforms
5. Machine learning for pattern recognition

---

## Testing Strategy

### Unit Tests
- Test ticker cleaning and validation
- Test API response parsing
- Test error handling
- Test output formatting

### Integration Tests
- Test with real tickers (AAPL, TSLA, MSFT)
- Test with invalid tickers
- Test API fallback behavior
- Test network error handling

### Manual Testing
- Test on different platforms (Windows, macOS, Linux)
- Test with different Python versions
- Test with various ticker formats
- Test edge cases (empty input, special characters)

---

## Security Considerations

### API Keys
- Store API keys in environment variables
- Never hardcode API keys in script
- Use .env file for local development
- Document API key setup in README

### Input Validation
- Sanitize all user input
- Validate ticker format
- Prevent injection attacks
- Limit request rate

### Error Messages
- Don't expose sensitive information
- Provide helpful but safe error messages
- Log detailed errors separately
- Display user-friendly messages

---

## Documentation Requirements

### README.md
- Installation instructions
- Usage examples
- API key setup (if needed)
- Troubleshooting guide
- Limitations and known issues

### Code Documentation
- Docstrings for all functions
- Type hints for function signatures
- Inline comments for complex logic
- Examples in docstrings

### User Guide
- How to find tickers
- Understanding the output
- Where to get more information
- FAQ section

---

## Deployment

### Distribution Options
1. **Single Script**: Simple Python file
2. **Package**: Installable via pip
3. **Executable**: PyInstaller for standalone binary
4. **Docker**: Containerized application

### Recommended Approach
Start with single script for simplicity, then package if needed for wider distribution.

---

*Last Updated: January 2026*
