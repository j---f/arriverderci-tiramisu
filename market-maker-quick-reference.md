# Market Maker Research Quick Reference Guide

## Essential Links (All Free)

### Regulatory Databases
| Resource | URL | What It Provides |
|----------|-----|------------------|
| SEC EDGAR | sec.gov/edgar | Company filings, 13F holdings |
| FINRA BrokerCheck | brokercheck.finra.org | Firm registration verification |
| FINRA Market Data | finra.org/marketdata | Trading statistics, TRACE |
| CFTC Market Data | cftc.gov/marketdata | COT reports, large trader data |
| MSRB EMMA | emma.msrb.org | Municipal bond data |

### Exchange Data
| Exchange | URL | Market Maker Info |
|----------|-----|-------------------|
| NYSE | nyse.com/trading | DMM assignments |
| Nasdaq | nasdaq.com/market-data | Market maker lists |
| CME Group | cmegroup.com/market-data | Market maker programs |
| ICE | theice.com/market-data | Participant directories |
| CBOE | cboe.com | Options market makers |

### Free Financial Platforms
| Platform | URL | Key Features |
|----------|-----|--------------|
| Yahoo Finance | finance.yahoo.com | Basic quotes, news |
| TradingView | tradingview.com | Level 2 data (free tier) |
| Finviz | finviz.com | Stock screening |
| MarketWatch | marketwatch.com | News, data |
| Investing.com | investing.com | Global markets |

### Free APIs
| API | URL | Free Tier Limits |
|-----|-----|-----------------|
| Alpha Vantage | alphavantage.co | 500 requests/day |
| IEX Cloud | iexcloud.io | 100,000 requests/month |
| Finnhub | finnhub.io | 60 requests/minute |
| Polygon.io | polygon.io | Limited free tier |

---

## Quick Start Checklist

### For Stocks
- [ ] Identify ticker and exchange
- [ ] Download exchange market maker list
- [ ] Search SEC EDGAR for 13F filings
- [ ] Access Level 2 quotes (TradingView, Webull)
- [ ] Verify firms on FINRA BrokerCheck
- [ ] Search news for recent announcements

### For Bonds
- [ ] Identify CUSIP
- [ ] Search FINRA TRACE
- [ ] Check MSRB EMMA (if municipal)
- [ ] Review prospectus on SEC EDGAR
- [ ] Verify dealers on FINRA BrokerCheck

### For ETFs
- [ ] Identify ETF ticker
- [ ] Download prospectus
- [ ] Find Authorized Participants section
- [ ] Check ETF issuer website
- [ ] Monitor creation/redemption activity

### For Options
- [ ] Identify underlying stock
- [ ] Determine options exchange
- [ ] Download exchange market maker list
- [ ] Analyze options flow (Unusual Whales, FlowAlgo)
- [ ] Review open interest

### For Commodities
- [ ] Identify commodity and contract
- [ ] Determine exchange (CME, ICE, etc.)
- [ ] Download market maker program list
- [ ] Access CFTC COT reports
- [ ] Monitor large trader reports
- [ ] Review exchange volume data

---

## Research Templates

### Stock Research Template

| Field | Value | Source |
|-------|-------|--------|
| Ticker | | Yahoo Finance |
| Exchange | | Exchange website |
| DMM/LMM | | Exchange list |
| Other Market Makers | | Exchange list, Level 2 |
| 13F Holders | | SEC EDGAR |
| Volume | | Yahoo Finance |
| Spread | | Level 2 data |
| FINRA Status | | FINRA BrokerCheck |
| Notes | | |

### Bond Research Template

| Field | Value | Source |
|-------|-------|--------|
| CUSIP | | Bond prospectus |
| Issuer | | SEC EDGAR |
| Type | | Prospectus |
| Dealers | | FINRA TRACE |
| MSRB Data | | emma.msrb.org |
| FINRA Status | | FINRA BrokerCheck |
| Notes | | |

### ETF Research Template

| Field | Value | Source |
|-------|-------|--------|
| Ticker | | Yahoo Finance |
| Issuer | | ETF website |
| Authorized Participants | | Prospectus |
| Creation/Redemption | | ETF.com |
| FINRA Status | | FINRA BrokerCheck |
| Notes | | |

### Commodity Research Template

| Field | Value | Source |
|-------|-------|--------|
| Contract | | Exchange website |
| Exchange | | Exchange website |
| Market Makers | | Exchange list |
| COT Report | | CFTC |
| Large Traders | | CFTC |
| Volume/OI | | Exchange data |
| Notes | | |

---

## Key Search Terms

### SEC EDGAR
- "market maker"
- "liquidity provider"
- "designated market maker"
- "authorized participant"

### News Sources
- "[Ticker] market maker"
- "[Ticker] liquidity provider"
- "[Exchange] appoints market maker"
- "[Firm] designated market maker"

### FINRA BrokerCheck
- Firm name
- CRD number
- Individual names

---

## Common Market Makers to Look For

### Major Equity Market Makers
- Citadel Securities
- Virtu Financial
- Jane Street
- Susquehanna International
- Two Sigma Securities
- Wolverine Trading
- IMC Trading
- Optiver
- Flow Traders
- Hudson River Trading

### Major Bond Dealers
- JPMorgan Chase
- Goldman Sachs
- Morgan Stanley
- Citigroup
- Bank of America
- Barclays
- Credit Suisse
- Deutsche Bank

### Major Commodity Firms
- Cargill
- Glencore
- Trafigura
- Vitol
- BP
- Shell
- Koch Supply & Trading

---

## Red Flags to Watch For

### Unverified Firms
- Not found on FINRA BrokerCheck
- No SEC registration
- Outdated or missing contact information
- Requests for payment for "exclusive" info

### Data Quality Issues
- Inconsistent information across sources
- Very old data presented as current
- No source attribution
- Unusual or unrealistic claims

### Regulatory Concerns
- Disciplinary history on FINRA
- SEC enforcement actions
- CFTC sanctions
- Exchange suspensions

---

## Time-Saving Tips

### Batch Processing
- Research multiple securities at once
- Use spreadsheet templates
- Set up browser bookmarks for frequently used sites

### Automation
- Use APIs for repetitive data collection
- Set up email alerts for SEC filings
- Configure news alerts for specific tickers

### Organization
- Create folder structure for each security type
- Use consistent naming conventions
- Document all sources with dates

---

## Verification Steps

### 1. Cross-Reference
- Compare exchange lists with SEC filings
- Check news for recent announcements
- Verify with multiple sources

### 2. Registration Check
- Use FINRA BrokerCheck
- Verify CRD numbers
- Check registration status

### 3. Disciplinary Review
- Review disciplinary history
- Check for regulatory actions
- Note any concerns

### 4. Activity Assessment
- Monitor trading patterns
- Evaluate liquidity provision
- Assess market impact

---

## Documentation Best Practices

### What to Record
- Source URL and access date
- Data points collected
- Any discrepancies found
- Verification status
- Notes and observations

### How to Organize
- One file per security type
- Consistent template format
- Clear section headers
- Timestamped entries

### When to Update
- After each research session
- When new information becomes available
- Before making decisions based on data
- On a regular schedule (weekly/monthly)

---

## Troubleshooting Guide

### Problem: Can't Find Market Maker List
**Solution:**
- Check exchange website directly
- Search for "market maker" or "participant directory"
- Contact exchange customer service
- Try alternative sources (news, filings)

### Problem: Information Seems Outdated
**Solution:**
- Check source date/timestamp
- Look for more recent filings
- Search news for recent changes
- Contact exchange for current list

### Problem: Firm Not Found on FINRA BrokerCheck
**Solution:**
- Verify correct firm name spelling
- Check alternative names or DBAs
- Search by CRD number if available
- Flag as unverified and proceed with caution

### Problem: Discrepancies Between Sources
**Solution:**
- Prioritize official exchange sources
- Check dates of each source
- Look for recent changes or announcements
- Document discrepancies and note most reliable source

### Problem: Access Denied to Data
**Solution:**
- Register for free account on platform
- Check if data requires paid subscription
- Look for alternative free sources
- Consider if data is essential to research

---

## Cost Comparison

| Resource | Cost | Key Features |
|----------|------|--------------|
| SEC EDGAR | FREE | All company filings |
| FINRA BrokerCheck | FREE | Registration verification |
| Exchange Websites | FREE | Market maker lists |
| TradingView | FREE | Level 2 data (limited) |
| Yahoo Finance | FREE | Basic quotes, news |
| Alpha Vantage API | FREE | 500 requests/day |
| IEX Cloud | FREE | 100,000 requests/month |
| Bloomberg Terminal | $24,000/year | Comprehensive data |
| Reuters Eikon | $1,800/month | Professional data |
| FactSet | $12,000/year | Institutional data |

---

## Research Workflow Summary

### Phase 1: Setup (5-10 minutes)
1. Identify target securities
2. Create research spreadsheet
3. Set up free accounts
4. Bookmark key websites

### Phase 2: Data Collection (30-60 minutes per security)
1. Download exchange lists
2. Search regulatory filings
3. Access market data
4. Monitor news sources

### Phase 3: Verification (15-30 minutes per security)
1. Cross-reference findings
2. Verify registrations
3. Check disciplinary history
4. Assess activity levels

### Phase 4: Documentation (10-15 minutes per security)
1. Compile all data
2. Create summary report
3. Document sources
4. Set update schedule

---

## Key Takeaways

### What Works
- Official exchange websites are most reliable
- SEC EDGAR provides comprehensive filings
- FINRA BrokerCheck is essential for verification
- Free tools can provide sufficient data
- Cross-referencing ensures accuracy

### What to Avoid
- Relying on single sources
- Paying for information available for free
- Ignoring data dates
- Skipping verification steps
- Assuming static market maker lists

### Best Practices
- Always verify with official sources
- Document everything with dates
- Set up regular update schedules
- Use consistent templates
- Flag any discrepancies or concerns

---

## Emergency Contacts

### Exchange Support
- NYSE: +1 212-656-3000
- Nasdaq: +1 301-978-8000
- CME Group: +1 312-930-1000
- ICE: +1 212-299-2000

### Regulatory Inquiries
- SEC: +1 202-551-6551
- FINRA: +1 301-590-6500
- CFTC: +1 202-418-5000

---

*Last Updated: January 2026*

*Disclaimer: This guide is for educational purposes only. Always conduct your own due diligence.*
