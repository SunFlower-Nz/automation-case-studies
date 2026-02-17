# Case Study 02: Invoice Processing Pipeline

## 📋 Overview

| Field | Detail |
|-------|--------|
| **Industry** | Logistics / Supply Chain |
| **Client Type** | National logistics operator (1,200+ employees) |
| **Duration** | 8 weeks (discovery to production) |
| **Stack** | Power Automate Desktop & Cloud, AI Builder, SharePoint, Outlook |

---

## 🔴 Situation

A logistics company received **800+ vendor invoices per month** via email (PDF attachments), physical mail (scanned PDFs), and supplier portals. A team of **6 accounts payable clerks** manually processed each invoice:

1. Open email/scan → download PDF
2. Manually key invoice data (number, date, vendor, line items, totals) into ERP
3. Cross-reference against purchase orders in a separate system
4. Route for approval based on amount thresholds
5. File the PDF in a folder structure on the network drive

### Pain Points
- **Keystroke errors**: 4.7% of invoices had data entry mistakes discovered during audit
- **Processing time**: Average **18 minutes per invoice** (open, read, key, verify, file)
- **Approval bottleneck**: Paper-based approval routing took 3-7 business days
- **Lost invoices**: ~2% of invoices "disappeared" between email and filing
- **Duplicate payments**: 0.8% duplicate payment rate due to re-submitted invoices not being caught
- **Late payment penalties**: R$ 8,200/month average in late fees due to processing delays

### Business Impact
- **R$ 72,000/month** in AP clerk salaries
- **R$ 8,200/month** in late payment penalties
- **R$ 15,000/month** estimated duplicate payment losses
- **Vendor relationship damage**: 23% of vendors reported payment-related complaints

---

## 🎯 Task

Build an end-to-end invoice processing pipeline that:

1. **Captures** invoices from email, scans, and portal downloads automatically
2. **Extracts** key fields using AI-powered OCR
3. **Validates** against purchase orders and vendor master data
4. **Routes** for approval based on business rules
5. **Archives** with full audit trail

### Constraints
- Must support PDF invoices in Portuguese (NF-e, NFS-e, and standard invoices)
- Must integrate with SAP B1 ERP (no direct API — only UI automation available)
- Approval thresholds: < R$ 5,000 (auto), R$ 5K-50K (manager), > R$ 50K (director)
- Must maintain 99%+ capture rate (no lost invoices)
- Budget: R$ 50,000 for implementation

---

## ⚙️ Action

### Architecture

```
┌──────────────┐   ┌──────────────┐   ┌──────────────────────┐
│  Email       │──▶│              │──▶│  AI Builder          │
│  (Outlook)   │   │  Power       │   │  Document Processing │
├──────────────┤   │  Automate    │   │  - Invoice model     │
│  Scanned PDF │──▶│  Cloud Flow  │   │  - Field extraction  │
│  (SharePoint)│   │              │   └──────────┬───────────┘
├──────────────┤   │  Orchestrator│              │
│  Supplier    │──▶│              │   ┌──────────▼───────────┐
│  Portal      │   └──────┬───────┘   │  Validation Engine   │
└──────────────┘          │           │  - PO matching       │
                          │           │  - Duplicate check   │
                 ┌────────▼────────┐  │  - Vendor validation │
                 │  Power Automate │  └──────────┬───────────┘
                 │  Desktop        │             │
                 │  - SAP B1 entry │  ┌──────────▼───────────┐
                 │  - Portal scrape│  │  Approval Workflow   │
                 └─────────────────┘  │  - Teams adaptive    │
                                      │    cards             │
                                      │  - Escalation rules  │
                                      └──────────────────────┘
```

### Phase 1: Intake Automation (Week 1-2)

**Email Capture (Cloud Flow)**:
- Trigger: When new email arrives in `ap@company.com` with PDF attachment
- Action: Save attachment to SharePoint `Invoices/Inbox/{date}/` folder
- Metadata: Capture sender email, subject, received date as SharePoint columns

**Scan Capture**:
- Shared scanner output folder monitored by Cloud Flow
- Auto-move to SharePoint with OCR filename extraction

**Supplier Portal**:
- Power Automate Desktop flow runs daily at 6 AM
- Logs into 5 supplier portals, downloads new invoices
- Uses Playwright-based actions for JavaScript-heavy portals

### Phase 2: AI-Powered Extraction (Week 2-4)

**AI Builder Document Processing Model**:
- Trained custom model on 150 sample invoices (50 NF-e, 50 NFS-e, 50 standard)
- Fields extracted:
  - Invoice number, Issue date, Due date
  - Vendor name, Vendor CNPJ
  - Line items (description, quantity, unit price, total)
  - Tax amounts (ICMS, IPI, ISS, PIS, COFINS)
  - Grand total
- Achieved **94.2% extraction accuracy** after training with corrections
- Built confidence threshold: > 85% auto-process, < 85% → human review queue

### Phase 3: Validation & PO Matching (Week 4-5)

**Validation Rules** (Cloud Flow):
1. **CNPJ validation**: Check against vendor master (SharePoint list with 340+ vendors)
2. **Duplicate check**: Hash of (vendor CNPJ + invoice number + total amount) compared against processed invoices
3. **PO matching**: Compare extracted line items against open POs exported from SAP (daily CSV export)
4. **Amount tolerance**: Allow ±2% variance between invoice and PO (to account for taxes/shipping)
5. **Date validation**: Invoice date cannot be future; due date must be ≥ invoice date

**Exception Handling Matrix**:

| Exception | Action |
|-----------|--------|
| Low confidence extraction | → Human review queue |
| No matching PO | → Buyer notification |
| Duplicate detected | → Auto-reject with alert |
| CNPJ not in vendor master | → New vendor onboarding flow |
| Amount variance > 2% | → Manager review |

### Phase 4: Approval Workflow (Week 5-6)

**Teams Adaptive Cards**:
- Beautiful card showing invoice summary, extracted image, PO comparison
- Inline **Approve/Reject/Request Info** buttons
- 48-hour escalation: if no response, escalate to next level
- Auto-approve for recurring invoices from trusted vendors < R$ 5,000

### Phase 5: SAP Entry & Archival (Week 6-8)

**Power Automate Desktop — SAP B1 Entry**:
- Opens SAP B1 client, navigates to AP Invoice entry
- Fills header fields (vendor, dates, payment terms)
- Enters line items with cost center allocation
- Posts document and captures SAP document number
- Screenshots each step for audit trail

**Archival**:
- Original PDF + extracted data + SAP document number stored in SharePoint
- Retention policy: 7 years (Brazilian legal requirement)
- Full-text search enabled via SharePoint content indexing

---

## ✅ Result

### Quantified Outcomes

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Processing time/invoice | 18 minutes | 2.3 minutes | **87% reduction** |
| Monthly invoice capacity | 800 | 5,000+ | **6.25x increase** |
| Data entry errors | 4.7% | 0.3% | **93.6% reduction** |
| Duplicate payments | 0.8% | 0.01% | **98.7% reduction** |
| Approval cycle time | 3-7 days | 4 hours avg | **95% faster** |
| Lost invoices | 2% | 0% | **100% elimination** |
| Late payment penalties | R$ 8,200/mo | R$ 200/mo | **97.6% reduction** |

### Financial Impact

- **Annual savings**: R$ 504,000 (labor: 4 clerks reassigned) + R$ 98,400 (penalties) + R$ 180,000 (duplicates) = **R$ 782,400/year**
- **Implementation cost**: R$ 48,000 (8 weeks) + R$ 12,000/year (AI Builder license)
- **ROI**: **1,530%** (first year)
- **Payback period**: 23 days

### Qualitative Outcomes

- AP team reduced from **6 to 2** clerks (4 reassigned to financial analysis and vendor negotiation)
- Vendor satisfaction surveys improved from **67% to 94%** positive
- Finance director: _"We went from dreading month-end to barely noticing it"_
- Successfully handled **35% invoice volume increase** during peak season with zero additional headcount

---

## 💡 Lessons Learned

1. **AI Builder needs quality training data**: First model trained on 50 samples had 78% accuracy — increasing to 150 samples with corrections pushed it to 94%
2. **Desktop flows for SAP are fragile**: Screen resolution changes and SAP updates broke the flow 3 times in the first month. Solution: added pixel-tolerance in element detection and version-check at flow start
3. **Approval fatigue is real**: Initially all invoices went for approval. After 2 weeks, managers started auto-approving everything. Solution: implemented smart auto-approve rules for routine invoices
4. **The exception handling is the product**: 80% of development effort went into handling the 20% of edge cases (partial deliveries, credit notes, multi-currency invoices)
