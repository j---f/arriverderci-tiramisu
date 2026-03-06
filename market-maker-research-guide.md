# Market Maker Research Guide
## Finding Market Makers Using Public Information (Limited Resources)

---

## Table of Contents
1. [Understanding Market Makers](#understanding-market-makers)
2. [Public Data Sources Overview](#public-data-sources-overview)
3. [Research Methodology for Stocks](#research-methodology-for-stocks)
4. [Research Methodology for Securities](#research-methodology-for-securities)
5. [Research Methodology for Commodities](#research-methodology-for-commodities)
6. [Free and Low-Cost Resources](#free-and-low-cost-resources)
7. [Step-by-Step Workflow](#step-by-step-workflow)
8. [Data Verification and Validation](#data-verification-and-validation)

---

## Understanding Market Makers

### What Are Market Makers?
Market makers are firms or individuals that provide liquidity to financial markets by continuously quoting both buy (bid) and sell (ask) prices for specific securities. They profit from the bid-ask spread and are obligated to maintain orderly markets.

### Types of Market Makers:
- **Designated Market Makers (DMMs)**: NYSE-specific, assigned to specific stocks
- **Lead Market Makers (LMMs)**: Nasdaq-specific
- **Retail Market Makers**: Serve retail brokerages (e.g., Citadel Securities, Virtu)
- **Wholesale Market Makers**: Internalize order flow
- **Specialist Market Makers**: Focus on specific sectors or asset classes

### Why Identify Market Makers?
- Understand liquidity sources
- Analyze trading patterns and price impact
- Identify potential counterparties
- Assess market quality and efficiency
- Inform trading strategies

---

## Public Data Sources Overview

### Regulatory Bodies

#### SEC (Securities and Exchange Commission)
- **EDGAR Database**: Free access to company filings
  - 13F filings: Institutional holdings
  - 13D/G filings: Beneficial ownership
  - 10-K/10-Q: Market maker disclosures in footnotes
  - Form 4: Insider trading (may reveal market maker activity)

#### FINRA (Financial Industry Regulatory Authority)
- **BrokerCheck**: Verify broker-dealer registrations
- **Market Maker Lists**: Official lists by exchange
- **TRACE**: Trade reporting for bonds
- **ATS Transparency**: Alternative trading system data

#### CFTC (Commodity Futures Trading Commission)
- **Large Trader Reporting**: Large position holders
- **Commitment of Traders (COT) Reports**: Weekly market positioning

### Exchange Data

#### NYSE (New York Stock Exchange)
- **Designated Market Maker (DMM) Assignments**: Publicly available
- **Market Data APIs**: Some free tiers available
- **Daily Bulletins**: Trading statistics and participant lists

#### Nasdaq
- **Market Maker Lists**: By security
- **Level 2 Data**: Available through various providers
- **Market Quality Metrics**: Publicly reported

#### CME Group (Commodities)
- **Market Maker Programs**: Participant directories
- **Volume and Open Interest**: By participant type
- **Daily Market Reports**: Trading activity summaries

### Free Data Providers

#### Financial Data APIs
- **Alpha Vantage**: Free tier (500 requests/day)
- **IEX Cloud**: Free tier (100,000 requests/month)
- **Yahoo Finance API**: Limited but free
- **Finnhub**: Free tier (60 requests/minute)

#### Market Data Websites
- **FINRA Market Data Center**: Free market statistics
- **NASDAQ Data Store**: Some free datasets
- **TradingView**: Free tier with Level 2 data
- **Investing.com**: Market maker information

### News and Press Releases
- **Bloomberg**: Market maker announcements
- **Reuters**: Industry news and appointments
- **PR Newswire**: Company announcements
- **Exchange Press Releases**: Market maker appointments

---

## Research Methodology for Stocks

### Step 1: Identify the Exchange and Ticker

**Action**: Determine which exchange lists the stock
- Use Yahoo Finance, Google Finance, or broker platforms
- Note the exchange symbol (NYSE, Nasdaq, etc.)

**Example**: Apple Inc. (AAPL) - Nasdaq

### Step 2: Access Official Exchange Market Maker Lists

**For NYSE Stocks:**
1. Visit NYSE.com
2. Navigate to "Trading & Markets" → "Market Participants"
3. Download Designated Market Maker (DMM) assignments
4. Search by ticker symbol

**For Nasdaq Stocks:**
1. Visit NASDAQ.com
2. Access "Market Data" → "Market Makers"
3. Search by ticker symbol
4. Note all registered market makers

**For Other Exchanges:**
- Follow similar procedures on respective exchange websites
- Examples: TSX, LSE, ASX, HKEX

### Step 3: Analyze SEC Filings

**Key Filings to Review:**

**13F Filings (Quarterly):**
- Search EDGAR for institutional holdings
- Identify large market makers holding the stock
- Look for firms like Citadel, Virtu, Jane Street, Susquehanna

**10-K and 10-Q Reports:**
- Search for "market maker" in the document
- Review "Risk Factors" section
- Check "Liquidity and Capital Resources" section

**Form 4 Filings:**
- Monitor insider trading
- May indicate market maker activity

### Step 4: Use Level 2 Data to Identify Active Market Makers

**Free Options:**
- TradingView (free tier)
- Webull (free account)
- Robinhood (limited Level 2 data)
- Thinkorswim (TD Ameritrade - free account)

**Process:**
1. Open Level 2 quotes for the stock
2. Observe bid/ask quotes over time
3. Note which firms appear consistently
4. Track quote sizes and frequency

**What to Look For:**
- Firms quoting on both sides of the market
- High quote frequency
- Large quote sizes
- Consistent presence throughout trading day

### Step 5: Cross-Reference with Broker-Dealer Information

**FINRA BrokerCheck:**
1. Visit brokercheck.finra.org
2. Search for identified firms
3. Verify registration status
4. Check for disciplinary history

**CRD Number Lookup:**
- Use Central Registration Depository numbers
- Verify firm legitimacy

### Step 6: Monitor Trading Activity

**Free Tools:**
- FINRA TRACE (for bonds)
- Exchange trade reports
- Yahoo Finance trading data
- Google Finance trading data

**Metrics to Track:**
- Daily volume by participant
- Trade size distribution
- Time of day patterns
- Price impact analysis

### Step 7: Leverage News and Industry Reports

**Sources:**
- Bloomberg (free articles)
- Reuters (free articles)
- Financial Times (limited free articles)
- MarketWatch (free)
- The Street (free)

**Search Terms:**
- "[Ticker] market maker"
- "[Ticker] liquidity provider"
- "[Exchange] appoints market maker"
- "[Firm name] designated market maker"

---

## Research Methodology for Securities (Bonds, ETFs, Options)

### For ETFs (Exchange-Traded Funds)

**Step 1: Identify Authorized Participants**
- These are the primary market makers for ETFs
- Often large banks and broker-dealers

**Step 2: Review ETF Prospectus**
- Section on "Creation and Redemption"
- Lists authorized participants
- Available on ETF issuer website or SEC EDGAR

**Step 3: Check ETF Issuer Website**
- Many list their market makers
- Example: SPDR, iShares, Vanguard

**Step 4: Monitor Creation/Redemption Activity**
- Large creations indicate active market makers
- Use ETF.com or Morningstar for data

### For Bonds

**Step 1: Use FINRA TRACE**
- Access TRACE data through FINRA
- Search by CUSIP
- Identify active dealers

**Step 2: Check MSRB (Municipal Securities Rulemaking Board)**
- EMMA (Electronic Municipal Market Access)
- Free municipal bond data
- Dealer transaction information

**Step 3: Review Bond Prospectuses**
- Available on SEC EDGAR
- May list underwriters and market makers

**Step 4: Monitor Bond Buying Platforms**
- MarketAxess
- Bloomberg (if accessible)
- Tradeweb

### For Options

**Step 1: Identify Options Exchange**
- CBOE, NYSE Arca, Nasdaq Options, ISE, etc.

**Step 2: Access Exchange Market Maker Lists**
- Each exchange publishes participant lists
- Often available on exchange websites

**Step 3: Analyze Options Flow**
- Use free tools like:
  - Unusual Whales (limited free)
  - FlowAlgo (limited free)
  - Barchart Options Flow

**Step 4: Review Open Interest**
- High open interest indicates active market makers
- Use Yahoo Finance or similar free platforms

---

## Research Methodology for Commodities

### Step 1: Identify the Exchange and Contract

**Major Commodity Exchanges:**
- CME Group (Chicago Mercantile Exchange)
- ICE (Intercontinental Exchange)
- NYMEX (New York Mercantile Exchange)
- COMEX
- LME (London Metal Exchange)

**Action:**
- Determine which exchange lists the commodity
- Note the contract specifications

### Step 2: Access Exchange Market Maker Programs

**CME Group:**
1. Visit cmegroup.com
2. Navigate to "Market Data" → "Market Maker Programs"
3. Download participant directories
4. Search by contract symbol

**ICE:**
1. Visit theice.com
2. Access "Market Data" → "Participants"
3. Review market maker listings

### Step 3: Analyze CFTC Commitment of Traders (COT) Reports

**Access:**
- Visit cftc.gov
- Navigate to "Market Data" → "Commitment of Traders"
- Download weekly reports
- Search by commodity

**What to Look For:**
- Large commercial positions
- Large non-commercial positions
- Changes in positioning

### Step 4: Monitor Large Trader Reports

**CFTC Large Trader Reporting:**
- Firms holding positions above thresholds must report
- Publicly available data
- Indicates major market participants

### Step 5: Use Exchange Volume and Open Interest Data

**Free Sources:**
- CME Group Daily Market Reports
- ICE Market Reports
- Exchange websites

**Analysis:**
- Track volume by participant type
- Monitor open interest changes
- Identify consistent liquidity providers

### Step 6: Review Industry Publications

**Sources:**
- Futures Magazine
- Commodities Now
- Risk.net (some free content)
- Exchange newsletters

### Step 7: Leverage Commodity-Specific Resources

**For Energy:**
- EIA (Energy Information Administration) reports
- API (American Petroleum Institute) data

**For Metals:**
- World Gold Council reports
- Silver Institute data
- LME market reports

**For Agriculture:**
- USDA reports
- FAO data
- Exchange crop reports

---

## Free and Low-Cost Resources

### Completely Free Resources

#### Regulatory Databases
- **SEC EDGAR**: sec.gov/edgar
- **FINRA BrokerCheck**: brokercheck.finra.org
- **FINRA Market Data Center**: finra.org/marketdata
- **CFTC Market Data**: cftc.gov/marketdata
- **MSRB EMMA**: emma.msrb.org

#### Exchange Data
- **NYSE Data**: nyse.com/data
- **NASDAQ Data**: nasdaq.com/data
- **CME Group Data**: cmegroup.com/market-data
- **ICE Data**: theice.com/market-data

#### Financial Platforms (Free Tiers)
- **Yahoo Finance**: finance.yahoo.com
- **Google Finance**: google.com/finance
- **TradingView**: tradingview.com (free tier)
- **Investing.com**: investing.com (free)
- **MarketWatch**: marketwatch.com (free)
- **Finviz**: finviz.com (free)

#### News Sources
- **Reuters**: reuters.com (free articles)
- **Bloomberg**: bloomberg.com (free articles)
- **MarketWatch**: marketwatch.com (free)
- **The Street**: thestreet.com (free)

### Low-Cost Resources (Under $50/month)

#### Data APIs
- **Alpha Vantage**: Free tier available, Premium from $9.99/month
- **IEX Cloud**: Free tier available, Paid from $9/month
- **Finnhub**: Free tier available, Paid from $24.99/month
- **Polygon.io**: Free tier available, Paid from $49/month

#### Trading Platforms
- **Webull**: Free with Level 2 data
- **Robinhood**: Free (limited data)
- **Moomoo**: Free with some Level 2 data
- **Thinkorswim**: Free with TD Ameritrade account

#### Specialized Tools
- **Barchart**: Free tier available, Premium from $24.95/month
- **Stock Rover**: Free tier available, Premium from $7.99/month
- **Simply Wall St**: Free tier available, Premium from $15/month

### University and Library Resources

**Many universities provide access to:**
- Bloomberg Terminal
- Thomson Reuters Eikon
- FactSet
- Capital IQ
- Morningstar Direct

**Public Libraries:**
- Some offer financial database access
- Check with local library system

---

## Step-by-Step Workflow

### Phase 1: Preparation

1. **Define Research Scope**
   - List specific stocks/securities/commodities
   - Determine time frame for research
   - Set research objectives

2. **Gather Basic Information**
   - Create spreadsheet to track findings
   - Collect ticker symbols, CUSIPs, contract symbols
   - Note exchanges and markets

3. **Set Up Free Accounts**
   - Register on exchange websites
   - Create accounts on free financial platforms
   - Sign up for newsletters and alerts

### Phase 2: Data Collection

4. **Official Exchange Lists**
   - Download market maker lists from exchanges
   - Cross-reference with multiple sources
   - Verify current status

5. **Regulatory Filings**
   - Search SEC EDGAR for relevant filings
   - Review FINRA reports
   - Check CFTC data for commodities

6. **Market Data Analysis**
   - Access Level 2 data where available
   - Monitor trading activity
   - Track quote patterns

7. **News and Press Releases**
   - Search for recent announcements
   - Monitor industry news
   - Track market maker appointments

### Phase 3: Analysis and Verification

8. **Cross-Reference Findings**
   - Compare data from multiple sources
   - Identify discrepancies
   - Verify with official sources

9. **Validate Market Makers**
   - Use FINRA BrokerCheck
   - Check registration status
   - Review disciplinary history

10. **Assess Market Maker Activity**
    - Analyze trading patterns
    - Evaluate liquidity provision
    - Assess market impact

### Phase 4: Documentation

11. **Compile Findings**
    - Organize data by asset
    - Create summary tables
    - Document sources

12. **Create Actionable Insights**
    - Identify primary market makers
    - Assess market quality
    - Note any concerns or red flags

13. **Update Regularly**
    - Set schedule for updates
    - Monitor changes
    - Maintain current data

---

## Data Verification and Validation

### Cross-Reference Techniques

**Multiple Source Verification:**
- Compare exchange lists with SEC filings
- Cross-check with news announcements
- Validate with trading data

**Temporal Verification:**
- Ensure data is current
- Check for recent changes
- Monitor for updates

### Quality Indicators

**Reliable Sources:**
- Official exchange websites
- SEC EDGAR filings
- FINRA databases
- CFTC reports

**Caution with:**
- Third-party aggregators (may have outdated data)
- Social media information
- Unverified websites

### Red Flags

**Warning Signs:**
- Inconsistent information across sources
- Unregistered firms claiming to be market makers
- Outdated data presented as current
- Requests for payment for "exclusive" information

**Due Diligence:**
- Always verify with official sources
- Check registration status
- Review disciplinary history
- Be skeptical of too-good-to-be-true offers

---

## Practical Tips and Best Practices

### Efficiency Tips

1. **Use Spreadsheets**: Track all findings in organized format
2. **Set Alerts**: Configure alerts for news and filings
3. **Automate Where Possible**: Use APIs for repetitive tasks
4. **Batch Process**: Research multiple securities simultaneously
5. **Document Sources**: Keep track of where information came from

### Common Pitfalls to Avoid

1. **Relying on Single Sources**: Always cross-reference
2. **Ignoring Data Dates**: Ensure information is current
3. **Overlooking Regulatory Changes**: Stay updated on rules
4. **Assuming Static Lists**: Market makers change frequently
5. **Neglecting Validation**: Always verify firm legitimacy

### Advanced Techniques (When Resources Allow)

1. **Network Analysis**: Map relationships between market makers
2. **Pattern Recognition**: Identify trading patterns over time
3. **Volume Analysis**: Correlate volume with market maker activity
4. **Sentiment Analysis**: Monitor news sentiment around market makers
5. **Machine Learning**: Use algorithms to identify patterns (requires technical skills)

---

## Sample Research Template

### Stock Market Maker Research Template

| Field | Description | Source |
|-------|-------------|--------|
| Ticker Symbol | Stock ticker | Yahoo Finance |
| Company Name | Full company name | Exchange |
| Exchange | Trading exchange | Exchange website |
| DMM/LMM | Designated/Lead Market Maker | Exchange list |
| Other Market Makers | Additional market makers | Exchange list, Level 2 |
| 13F Holders | Institutional holders | SEC EDGAR |
| Recent Filings | Relevant SEC filings | SEC EDGAR |
| Trading Volume | Average daily volume | Yahoo Finance |
| Liquidity Metrics | Bid-ask spread, depth | Level 2 data |
| News Items | Recent market maker news | News sources |
| Verification | FINRA BrokerCheck status | FINRA |
| Notes | Additional observations | Research |

---

## Conclusion

Finding market makers using public information is entirely possible with limited resources. The key is to:

1. **Leverage Official Sources**: Exchange websites, SEC, FINRA, CFTC
2. **Use Free Tools**: Trading platforms, financial websites, APIs
3. **Cross-Reference**: Always verify information from multiple sources
4. **Stay Current**: Market maker assignments change regularly
5. **Document Everything**: Track sources and dates for all findings

By following this systematic approach and utilizing the free and low-cost resources outlined, you can conduct comprehensive market maker research without significant financial investment.

---

## Additional Resources

### Learning Materials
- **SEC Investor.gov**: investor.gov (free educational resources)
- **FINRA Investor Education**: finra.org/investors
- **CFTC Consumer Advice**: cftc.gov/consumer-protection

### Professional Organizations
- **Security Traders Association**: securitytraders.org
- **Futures Industry Association**: fia.org
- **Managed Funds Association**: managedfunds.org

### Books (Available at Libraries)
- "Market Microstructure Theory" by Maureen O'Hara
- "Trading and Exchanges" by Larry Harris
- "The Economics of Financial Markets" by Roy E. Bailey

---

*Last Updated: January 2026*

*Disclaimer: This guide is for educational purposes only. Always conduct your own due diligence and consult with financial professionals before making investment decisions.*
