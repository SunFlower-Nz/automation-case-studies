# Case Study 01: Financial Reconciliation Automation

## 📋 Overview

| Field | Detail |
|-------|--------|
| **Industry** | Banking / Finance |
| **Client Type** | Mid-size fintech (200+ employees) |
| **Duration** | 6 weeks (discovery to production) |
| **Stack** | Python, Pandas, openpyxl, Power Automate Cloud |

---

## 🔴 Situation

A financial services company processed **2,500+ bank transactions daily** across 8 bank accounts from 3 different banks. The reconciliation team of **4 analysts** spent approximately **6 hours per day** manually comparing bank statements (OFX/CSV files) against the internal ERP system.

### Pain Points
- **Manual Excel work**: Analysts copy-pasted data between spreadsheets, using VLOOKUP and conditional formatting
- **Error rate**: ~3.2% of transactions were mismatched or missed entirely, causing audit findings
- **Month-end bottleneck**: Reconciliation backlog created 5-day delays in financial closing
- **Scalability**: Adding new bank accounts required training new analysts
- **No audit trail**: Changes made in Excel files were not tracked

### Business Impact of Problems
- **R$ 45,000/month** in analyst salaries dedicated to reconciliation
- **R$ 12,000/month** estimated cost of errors (chargebacks, penalties, manual corrections)
- **5 audit findings** in the previous year related to reconciliation gaps

---

## 🎯 Task

Design and implement an automated reconciliation engine that:

1. **Ingests** bank statements (OFX, CSV) and internal records from multiple sources
2. **Matches** transactions using multi-criteria algorithms (amount, date, description)
3. **Flags** unmatched and potentially duplicate transactions
4. **Generates** formatted Excel reports for analyst review
5. **Integrates** with Power Automate for scheduling and notifications

### Constraints
- Must handle 3 different bank OFX formats + 2 CSV formats
- Must maintain backward compatibility with existing Excel reporting format
- Date tolerance of ±3 business days for matching
- Amount tolerance of R$ 0.05 for rounding differences
- Must run unattended on schedule (daily at 7 AM)

---

## ⚙️ Action

### Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Bank Files      │────▶│  Python Engine    │────▶│  Excel Reports   │
│  (OFX/CSV)       │     │                  │     │  (5 tabs)        │
└─────────────────┘     │  1. Parse         │     └─────────────────┘
                        │  2. Normalize     │              │
┌─────────────────┐     │  3. Match         │     ┌─────────────────┐
│  ERP Export      │────▶│  4. Report        │────▶│  Power Automate  │
│  (CSV)           │     └──────────────────┘     │  Notification    │
└─────────────────┘                               └─────────────────┘
```

### Phase 1: Data Ingestion (Week 1-2)

Built parsers for each bank format:

- **OFX Parser**: Used `ofxparse` library to extract transactions, normalizing field names across Banco do Brasil, Itaú, and Bradesco formats
- **CSV Parser**: Configurable column mapping to handle different CSV structures, with Brazilian date/number format detection (`dd/mm/yyyy`, `1.234,56`)
- **Data Model**: Unified `Transaction` dataclass with: `date`, `amount`, `description`, `reference_id`, `source`, `type`

### Phase 2: Matching Engine (Week 2-3)

Implemented a 4-phase reconciliation algorithm:

1. **Exact Match** (Pass 1): Match by reference ID + exact amount → ~65% of transactions
2. **Fuzzy Match** (Pass 2): Match by date range (±3 days) + amount tolerance (±R$ 0.05) + description similarity (Levenshtein distance > 0.8) → ~28% additional
3. **Partial Match** (Pass 3): Split transaction detection (one bank entry matching multiple internal records summing to the same amount)
4. **Unmatched** (Pass 4): Flag remaining transactions for manual review

Key implementation decisions:
- Built an **amount index** (dictionary keyed by rounded amount) for O(1) lookup instead of O(n²) comparison
- Used **confidence scoring** (HIGH/MEDIUM/LOW) so analysts could prioritize review
- Implemented **duplicate detection** using hash-based comparison of amount + date + counterpart

### Phase 3: Reporting (Week 3-4)

Generated 5-tab Excel reports using `openpyxl`:
- **Summary**: KPIs (match rate, total matched/unmatched, value by category)
- **Matched**: All matched pairs with confidence level, color-coded
- **Bank Only**: Unmatched bank transactions (potential missing internal records)
- **Internal Only**: Unmatched internal records (potential missing bank entries)
- **Duplicates**: Flagged potential duplicate transactions

### Phase 4: Integration (Week 4-6)

- **Power Automate Cloud Flow**: Scheduled trigger (daily 7 AM) → runs Python script on VM → picks up output Excel → sends email summary to team
- **Error handling**: Try-catch-finally pattern with Teams notification on failure
- **SharePoint archival**: Reports automatically saved to SharePoint document library with date-stamped folders

---

## ✅ Result

### Quantified Outcomes

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Daily reconciliation time | 6 hours (4 analysts) | 22 minutes (1 analyst review) | **94% reduction** |
| Monthly analyst cost | R$ 45,000 | R$ 8,000 | **-82%** |
| Error rate | 3.2% | 0.08% | **97.5% reduction** |
| Month-end closing delay | 5 days | Same day | **100% improvement** |
| Transactions processed/day | 2,500 | 15,000+ | **6x capacity** |
| Audit findings (annual) | 5 | 0 | **100% reduction** |

### Financial Impact

- **Annual savings**: R$ 444,000 (labor) + R$ 144,000 (error costs) = **R$ 588,000/year**
- **Implementation cost**: R$ 35,000 (6 weeks development)
- **ROI**: **1,580%** (first year)
- **Payback period**: 22 days

### Qualitative Outcomes

- 3 analysts **reassigned** to higher-value financial analysis work
- Finance team reported **increased confidence** in monthly reports
- External auditors praised the **automated audit trail**
- System successfully scaled when company acquired 2 additional entities (6 new bank accounts) with **zero additional development**

---

## 💡 Lessons Learned

1. **Start with data quality**: 40% of development time was spent on parsing edge cases in bank files — invest in robust parsers early
2. **Confidence scoring is essential**: Binary match/no-match isn't enough — analysts need to know WHERE to focus review time
3. **Amount indexing changed everything**: Naive O(n²) comparison took 45 minutes for 15k transactions; indexed approach takes 8 seconds
4. **Power Automate orchestration simplifies operations**: Using Power Automate as the scheduler instead of cron/Task Scheduler gave IT team visibility and control without touching the Python code
