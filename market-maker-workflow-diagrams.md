# Market Maker Research Workflow Diagrams

## Overview
This document provides visual workflow diagrams for conducting market maker research using public information and limited resources.

---

## 1. General Research Workflow

```mermaid
flowchart TD
    A[Start Research] --> B{Asset Type?}
    B -->|Stock| C[Stock Research Workflow]
    B -->|Bond| D[Bond Research Workflow]
    B -->|ETF| E[ETF Research Workflow]
    B -->|Option| F[Option Research Workflow]
    B -->|Commodity| G[Commodity Research Workflow]
    C --> H[Cross-Reference & Validate]
    D --> H
    E --> H
    F --> H
    H --> I[Document Findings]
    I --> J[Complete]
```

---

## 2. Stock Research Workflow

```mermaid
flowchart TD
    A[Start Stock Research] --> B[Identify Ticker & Exchange]
    B --> C[Access Exchange Market Maker List]
    C --> D[Download DMM/LMM Assignments]
    D --> E[Search SEC EDGAR Filings]
    E --> F{Review 13F Filings}
    F -->|Yes| G[Identify Institutional Holders]
    F -->|No| H[Skip to Level 2 Data]
    G --> H
    H --> I[Access Level 2 Quotes]
    I --> J[Monitor Bid/Ask Patterns]
    J --> K[Identify Active Market Makers]
    K --> L[Cross-Reference with FINRA BrokerCheck]
    L --> M[Verify Registration Status]
    M --> N[Check for Disciplinary History]
    N --> O[Search News & Press Releases]
    O --> P[Compile All Findings]
    P --> Q[Create Summary Report]
    Q --> R[End Stock Research]
```

---

## 3. Bond Research Workflow

```mermaid
flowchart TD
    A[Start Bond Research] --> B[Identify CUSIP]
    B --> C[Access FINRA TRACE Data]
    C --> D[Search by CUSIP]
    D --> E[Identify Active Dealers]
    E --> F[Check MSRB EMMA for Municipal Bonds]
    F --> G[Review Bond Prospectus on SEC EDGAR]
    G --> H[Identify Underwriters & Market Makers]
    H --> I[Monitor Bond Trading Platforms]
    I --> J[Cross-Reference with FINRA BrokerCheck]
    J --> K[Verify Dealer Registrations]
    K --> L[Compile Dealer List]
    L --> M[End Bond Research]
```

---

## 4. ETF Research Workflow

```mermaid
flowchart TD
    A[Start ETF Research] --> B[Identify ETF Ticker]
    B --> C[Access ETF Prospectus]
    C --> D[Locate Authorized Participants Section]
    D --> E[List Primary Market Makers]
    E --> F[Check ETF Issuer Website]
    F --> G[Verify Market Maker Listings]
    G --> H[Monitor Creation/Redemption Activity]
    H --> I[Use ETF.com or Morningstar]
    I --> J[Analyze Activity Patterns]
    J --> K[Cross-Reference with Exchange Data]
    K --> L[Compile Authorized Participants]
    L --> M[End ETF Research]
```

---

## 5. Option Research Workflow

```mermaid
flowchart TD
    A[Start Option Research] --> B[Identify Underlying Stock]
    B --> C[Determine Options Exchange]
    C --> D{Which Exchange?}
    D -->|CBOE| E[Access CBOE Market Maker List]
    D -->|NYSE Arca| F[Access NYSE Arca List]
    D -->|Nasdaq Options| G[Access Nasdaq List]
    D -->|ISE| H[Access ISE List]
    E --> I[Download Participant Directory]
    F --> I
    G --> I
    H --> I
    I --> J[Analyze Options Flow Data]
    J --> K[Use Free Tools - Unusual Whales, FlowAlgo]
    K --> L[Review Open Interest]
    L --> M[Identify High Activity Market Makers]
    M --> N[Cross-Reference with Exchange Data]
    N --> O[Compile Market Maker List]
    O --> P[End Option Research]
```

---

## 6. Commodity Research Workflow

```mermaid
flowchart TD
    A[Start Commodity Research] --> B[Identify Commodity & Contract]
    B --> C[Determine Exchange]
    C --> D{Which Exchange?}
    D -->|CME Group| E[Access CME Market Maker Programs]
    D -->|ICE| F[Access ICE Market Maker Lists]
    D -->|NYMEX| G[Access NYMEX Data]
    D -->|COMEX| H[Access COMEX Data]
    D -->|LME| I[Access LME Data]
    E --> J[Download Participant Directory]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K[Access CFTC COT Reports]
    K --> L[Download Weekly Reports]
    L --> M[Analyze Large Trader Positions]
    M --> N[Monitor Large Trader Reports]
    N --> O[Review Exchange Volume & Open Interest]
    O --> P[Track by Participant Type]
    P --> Q[Cross-Reference with Industry Publications]
    Q --> R[Compile Market Maker List]
    R --> S[End Commodity Research]
```

---

## 7. Data Collection Workflow

```mermaid
flowchart TD
    A[Start Data Collection] --> B[Set Up Free Accounts]
    B --> C[Exchange Websites]
    B --> D[Financial Platforms]
    B --> E[News Alerts]
    C --> F[Create Research Spreadsheet]
    D --> F
    E --> F
    F --> G[Collect Official Exchange Lists]
    G --> H[Download Market Maker Assignments]
    H --> I[Search SEC EDGAR Filings]
    I --> J[Review FINRA Reports]
    J --> K[Check CFTC Data]
    K --> L[Access Level 2 Data]
    L --> M[Monitor Trading Activity]
    M --> N[Search News & Press Releases]
    N --> O[Organize All Data]
    O --> P[End Data Collection]
```

---

## 8. Verification & Validation Workflow

```mermaid
flowchart TD
    A[Start Verification] --> B[Cross-Reference Findings]
    B --> C{Consistent Across Sources?}
    C -->|Yes| D[Mark as Verified]
    C -->|No| E[Investigate Discrepancies]
    E --> F[Check Official Sources]
    F --> G[Update Findings]
    G --> D
    D --> H[Verify with FINRA BrokerCheck]
    H --> I{Registered?}
    I -->|Yes| J[Check Registration Status]
    I -->|No| K[Flag as Unverified]
    J --> L[Review Disciplinary History]
    L --> M{Any Issues?}
    M -->|No| N[Mark as Clean]
    M -->|Yes| O[Document Concerns]
    N --> P[Assess Market Maker Activity]
    O --> P
    P --> Q[Analyze Trading Patterns]
    Q --> R[Evaluate Liquidity Provision]
    R --> S[Compile Verification Report]
    S --> T[End Verification]
```

---

## 9. Documentation Workflow

```mermaid
flowchart TD
    A[Start Documentation] --> B[Organize Data by Asset]
    B --> C[Create Summary Tables]
    C --> D[Document All Sources]
    D --> E[Include Dates & Timestamps]
    E --> F[Create Actionable Insights]
    F --> G[Identify Primary Market Makers]
    G --> H[Assess Market Quality]
    H --> I[Note Any Red Flags]
    I --> J[Generate Final Report]
    J --> K[Set Update Schedule]
    K --> L[Monitor for Changes]
    L --> M[End Documentation]
```

---

## 10. Complete End-to-End Research Process

```mermaid
flowchart TD
    A[Define Research Scope] --> B[List Target Securities]
    B --> C[Gather Basic Information]
    C --> D[Set Up Free Accounts]
    D --> E[Collect Exchange Lists]
    E --> F[Search Regulatory Filings]
    F --> G[Analyze Market Data]
    G --> H[Monitor News Sources]
    H --> I[Cross-Reference Findings]
    I --> J[Verify Market Makers]
    J --> K[Assess Activity Levels]
    K --> L[Compile Results]
    L --> M[Create Summary Report]
    M --> N[Document Sources]
    N --> O[Set Update Schedule]
    O --> P[Complete Research]
```

---

## 11. Resource Utilization Workflow

```mermaid
flowchart TD
    A[Identify Research Needs] --> B{Resource Type?}
    B -->|Regulatory Data| C[SEC EDGAR]
    B -->|Exchange Data| D[Exchange Websites]
    B -->|Market Data| E[Free Financial Platforms]
    B -->|News| F[News Websites]
    B -->|Verification| G[FINRA BrokerCheck]
    C --> H[Access & Download]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I[Organize in Spreadsheet]
    I --> J[Cross-Reference]
    J --> K[Verify]
    K --> L[Document]
    L --> M[End]
```

---

## 12. Troubleshooting Workflow

```mermaid
flowchart TD
    A[Encounter Issue] --> B{Issue Type?}
    B -->|Data Inconsistency| C[Cross-Reference Multiple Sources]
    B -->|Outdated Information| D[Check Source Date]
    B -->|Unverified Firm| E[Use FINRA BrokerCheck]
    B -->|Missing Data| F[Try Alternative Sources]
    B -->|Access Denied| G[Register for Free Account]
    C --> H{Resolved?}
    D --> H
    E --> H
    F --> H
    G --> H
    H -->|Yes| I[Continue Research]
    H -->|No| J[Document Issue]
    J --> K[Flag for Review]
    K --> L[Proceed with Available Data]
    L --> M[End]
```

---

## Key Workflow Notes

### Starting Points
- Always begin with identifying the asset type and exchange
- Set up free accounts before starting data collection
- Create a structured spreadsheet to track findings

### Critical Decision Points
- Asset type determines which workflow to follow
- Exchange selection affects data sources
- Verification status impacts data reliability

### Quality Control
- Always cross-reference with multiple sources
- Verify registration status through FINRA
- Document all sources and dates
- Flag any discrepancies or concerns

### Documentation
- Maintain organized records of all research
- Include timestamps for all data points
- Note any assumptions or limitations
- Create summary reports for easy reference

---

## Workflow Integration Tips

### Parallel Processing
- Research multiple securities simultaneously
- Use batch processing for similar asset types
- Set up alerts to monitor updates

### Efficiency Improvements
- Automate repetitive tasks with APIs
- Use templates for consistent documentation
- Create checklists for quality control

### Continuous Improvement
- Review and refine workflows regularly
- Update resource lists as new options become available
- Share findings with team members

---

*Last Updated: January 2026*
