# Case Study 04: Legacy System Integration

## 📋 Overview

| Field | Detail |
|-------|--------|
| **Industry** | Manufacturing / Industrial |
| **Client Type** | Auto parts manufacturer (3,000+ employees, 4 plants) |
| **Duration** | 10 weeks (discovery to production) |
| **Stack** | Power Automate Desktop, Custom Connector, FastAPI, Python, PostgreSQL, Docker |

---

## 🔴 Situation

A major auto parts manufacturer operated a **legacy ERP system (Protheus/TOTVS)** that had been customized over 15 years. The system held critical production, inventory, and financial data but had:

- **No modern API**: Only a SOAP interface with limited endpoints (read-only for 3 modules)
- **Rich UI only**: Most data was accessible only through the desktop application
- **Critical business dependency**: 100% of production scheduling, inventory management, and financial reporting ran through this system

The company needed to integrate Protheus data with:
1. **Power BI dashboards** for real-time production KPIs
2. **Power Apps** for mobile inventory checks on the factory floor
3. **Power Automate** for automated purchase order approval

### Pain Points
- **Manual data extraction**: 2 analysts spent 4 hours daily exporting CSV reports from Protheus and formatting them for Power BI
- **Stale data**: Dashboards were always 24+ hours behind actual production
- **No mobile access**: Inventory checks required walking to a Protheus terminal
- **Approval delays**: Purchase orders printed on paper, walked to managers for signature, then manually entered back into Protheus
- **Integration failures**: Previous REST API project (outsourced) was abandoned after 6 months and R$ 180,000 invested due to Protheus SOAP complexity

### Business Impact
- **R$ 35,000/month** in manual data extraction labor
- **R$ 120,000/month** estimated production inefficiency from stale KPI data
- **R$ 25,000/month** in delayed purchase orders causing production line stoppages (2-3 incidents/month)
- **R$ 180,000** previously invested in failed integration project (sunk cost)

---

## 🎯 Task

Create a reliable integration layer between Protheus and the Microsoft Power Platform that:

1. **Exposes** Protheus data as a modern REST API consumable by Power Platform
2. **Enables** real-time production dashboard updates (< 15-minute data lag)
3. **Provides** mobile inventory lookup via Power Apps
4. **Automates** purchase order approval workflow end-to-end
5. **Handles** data entry back into Protheus for approved POs

### Constraints
- **Cannot modify Protheus**: No changes to the legacy system codebase or database schema
- Must support **concurrent access** (50+ Power Apps users on factory floor)
- Must work alongside existing Protheus desktop users without interference
- Data accuracy must be **99.9%+** (financial data subject to audit)
- Solution must be maintainable by internal IT team (no exotic tech stack)

---

## ⚙️ Action

### Architecture

```
┌─────────────────────────────────────────────────┐
│                Power Platform                    │
│  ┌───────────┐ ┌──────────┐ ┌────────────────┐ │
│  │ Power BI  │ │ Power    │ │ Power Automate │ │
│  │ Dashboard │ │ Apps     │ │ PO Approval    │ │
│  └─────┬─────┘ └────┬─────┘ └───────┬────────┘ │
│        │            │               │            │
│        └────────────┼───────────────┘            │
│                     │                            │
│         ┌───────────▼──────────┐                 │
│         │  Custom Connector    │                 │
│         │  (Swagger/OpenAPI)   │                 │
│         └───────────┬──────────┘                 │
└─────────────────────┼────────────────────────────┘
                      │ HTTPS
┌─────────────────────▼────────────────────────────┐
│           FastAPI Integration Layer               │
│  ┌────────────────────────────────────────────┐  │
│  │  /api/v1/production    → Production data   │  │
│  │  /api/v1/inventory     → Stock levels      │  │
│  │  /api/v1/purchase-orders → PO management   │  │
│  │  /api/v1/financial     → Financial reports  │  │
│  └────────────────────┬───────────────────────┘  │
│                       │                          │
│  ┌────────────────────▼───────────────────────┐  │
│  │  Cache Layer (Redis)                       │  │
│  │  - Production KPIs: TTL 5 min              │  │
│  │  - Inventory: TTL 15 min                   │  │
│  │  - Financial: TTL 60 min                   │  │
│  └────────────────────┬───────────────────────┘  │
│                       │                          │
│  ┌────────────────────▼───────────────────────┐  │
│  │  Data Sync Engine                          │  │
│  │  - SOAP client (limited modules)           │  │
│  │  - Desktop automation (PAD) for UI data    │  │
│  │  - Scheduled extraction (Celery)           │  │
│  └────────────────────┬───────────────────────┘  │
│                       │                          │
│  ┌────────────────────▼───────────────────────┐  │
│  │  PostgreSQL (Integration DB)               │  │
│  │  - Normalized Protheus data                │  │
│  │  - Sync logs & audit trail                 │  │
│  └────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
                      │
         ┌────────────▼────────────┐
         │  Protheus ERP           │
         │  - SOAP API (3 modules) │
         │  - Desktop UI (PAD)     │
         │  - SQL Server DB (RO)   │
         └─────────────────────────┘
```

### Phase 1: Data Layer & SOAP Integration (Week 1-3)

**PostgreSQL Integration Database**:
- Designed normalized schema mirroring key Protheus entities:
  - `products` (45,000+ SKUs)
  - `inventory_levels` (by plant, warehouse, location)
  - `production_orders` (with BOM explosion)
  - `purchase_orders` (header + line items + approvals)
  - `financial_entries` (GL postings, payment schedules)
- Added `_sync_metadata` columns: `synced_at`, `source`, `checksum`

**SOAP Client**:
- Reverse-engineered Protheus WSDL for 3 available modules
- Built Python SOAP client using `zeep` library
- Extracted: product master, open production orders, financial summaries
- Scheduled sync: every 5 minutes for production, every 15 minutes for inventory

**Challenge**: SOAP endpoints returned data in a proprietary XML schema with Portuguese field names and nested custom types. Solution: built XPath-based parser with field mapping configuration file.

### Phase 2: Desktop Automation for Missing Data (Week 3-5)

For data NOT available through SOAP (inventory levels, purchase order details, production metrics):

**Power Automate Desktop Flows**:
- **Inventory Extractor**: Opens Protheus → navigates to Inventory Control → executes saved query → exports to CSV → uploads to SharePoint → Python ingestion job picks up file
- **PO Detail Extractor**: Opens PO module → iterates through open POs → captures line items, approval status, delivery dates
- **Production Dashboard Extractor**: Opens Production module → captures OEE metrics, planned vs actual output, downtime codes

**Reliability Engineering**:
- **Element detection**: Used multiple fallback selectors (ID → Name → XPath → Image) for each UI element
- **State machine**: Each Desktop flow implemented as a state machine (INIT → LOGIN → NAVIGATE → EXTRACT → VALIDATE → UPLOAD → CLEANUP)
- **Error recovery**: On failure, captures screenshot, logs state, attempts recovery (close dialog → retry navigation → restart Protheus if frozen)
- **Scheduling**: Staggered execution to avoid conflicts with human users (extraction runs at :05, :20, :35, :50 of each hour during business hours)

### Phase 3: FastAPI REST Layer (Week 5-7)

**API Design**:
```
GET  /api/v1/production/orders          → List production orders (filterable)
GET  /api/v1/production/orders/{id}     → Single PO detail
GET  /api/v1/production/kpis            → Real-time production KPIs
GET  /api/v1/inventory/levels           → Current stock levels
GET  /api/v1/inventory/search?sku=XXX   → Search by SKU/description
GET  /api/v1/purchase-orders            → List purchase orders
POST /api/v1/purchase-orders/{id}/approve → Approve PO (triggers PAD flow)
GET  /api/v1/financial/summary          → Financial summary by period
```

**Key Features**:
- **Redis caching**: Production KPIs cached 5 min, inventory 15 min, financials 60 min
- **Pagination**: All list endpoints support `page`, `page_size`, `sort_by`, `order`
- **Filtering**: Query params for date range, plant, warehouse, status
- **Rate limiting**: 100 req/min per user to prevent API abuse
- **API Key auth**: Each Power Platform connection gets unique API key
- **Swagger/OpenAPI**: Auto-generated spec importable as Custom Connector

### Phase 4: Custom Connector & Power Platform Integration (Week 7-9)

**Custom Connector**:
- Exported FastAPI's OpenAPI spec
- Imported into Power Platform as Custom Connector
- Added API key authentication policy
- Tested all operations in Connector test tab

**Power BI Dashboard**:
- Real-time production dashboard connected via Custom Connector
- KPI cards: OEE, planned vs actual output, scrap rate, downtime
- Inventory heatmap by warehouse location
- Financial summary with drill-through to transaction detail
- Auto-refresh: every 15 minutes

**Power Apps — Inventory Checker**:
- Mobile app for factory floor workers
- Barcode scanner → SKU lookup → shows stock level, location, last movement
- Offline capable (cached last sync for critical SKUs)
- Used by 50+ factory floor workers

**Power Automate — PO Approval**:
- Trigger: New PO created in Protheus (detected via sync engine)
- Teams adaptive card sent to approver with PO details, budget impact, vendor history
- Approval captured → API call to FastAPI → triggers Desktop flow to enter approval in Protheus
- Multi-level: < R$ 10K (supervisor), R$ 10K-100K (plant manager), > R$ 100K (director + CFO)

### Phase 5: Monitoring & Hardening (Week 9-10)

- **Health dashboard**: Grafana monitoring API latency, sync job success rate, cache hit ratio
- **Alerting**: Teams channel notifications for sync failures, API errors, Desktop flow crashes
- **Data validation**: Nightly reconciliation job comparing PostgreSQL totals against Protheus reports
- **Documentation**: Runbook for IT team covering common issues and recovery procedures

---

## ✅ Result

### Quantified Outcomes

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Data freshness (dashboard) | 24+ hours | < 15 minutes | **99% improvement** |
| Manual data extraction time | 8 hours/day (2 analysts) | 0 (automated) | **100% elimination** |
| PO approval cycle | 3-5 days (paper) | 2.4 hours average | **96% faster** |
| Production line stoppages (PO delays) | 2-3/month | 0.1/month | **96% reduction** |
| Inventory check time | 15 min (walk to terminal) | 30 seconds (mobile) | **97% faster** |
| API uptime | N/A | 99.8% | Production-grade |
| Data accuracy | Manual (error-prone) | 99.92% (automated validation) | **99.2% accuracy** |

### Financial Impact

- **Annual savings**: R$ 420,000 (labor) + R$ 1,440,000 (production efficiency from real-time KPIs) + R$ 300,000 (PO delay prevention) = **R$ 2,160,000/year**
- **Implementation cost**: R$ 72,000 (10 weeks development) + R$ 18,000/year (infrastructure)
- **ROI**: **2,900%** (first year)
- **Payback period**: 13 days
- **vs. failed previous project**: Delivered in 10 weeks for R$ 72,000 what the outsourced team couldn't deliver in 6 months for R$ 180,000

### Qualitative Outcomes

- **Plant managers became data-driven**: Daily stand-ups now start with the Power BI dashboard instead of printed reports
- **Factory floor adoption**: Inventory app became the most-used internal tool within 2 weeks
- **IT confidence restored**: After the failed outsourced project, internal IT team regained credibility by delivering a working solution
- **Template for other plants**: Architecture replicated to 3 additional manufacturing plants in the group
- **CFO quote**: _"For the first time in 15 years, I can see real-time production data on my phone"_

---

## 💡 Lessons Learned

1. **Hybrid integration (API + Desktop automation) is pragmatic**: Purists wanted API-only, but Desktop flows for data extraction solved 60% of the integration gap that SOAP couldn't cover
2. **Cache everything**: Without Redis caching, 50 concurrent Power Apps users would have overwhelmed both the API and the Protheus system. Cache hit ratio of 94% kept Protheus load minimal
3. **The failed project taught us what NOT to do**: Previous team tried to replace Protheus SOAP entirely with custom API — too ambitious. We built a thin integration layer that coexists with the legacy system
4. **Desktop flow scheduling matters**: Running extraction flows during peak Protheus usage caused UI freezes for human users. Staggered scheduling at off-peak minutes solved this
5. **Custom Connector is the secret unlock**: Once Protheus data was available as a Custom Connector, the business teams built their own Power Apps and flows — 12 additional automations were created by citizen developers in the first quarter
