# QuickBooks Desktop (QBD) ⇄ OneForce — End-to-End Integration Plan

*(replaces the earlier PoC-only spike; this is the full build through production cut-over)*

---

## 1 | Target Architecture

```
 OneForce Rails 8  ──►  Integration Façade  ──►  QuickBooksDesktopAdapter  ──►  qbXML  ──►  Intuit Web Connector ──►  QBD Company File
                          (service bus)                (new)                     (SOAP)        (15-min poll)
```

* **Façade**: existing REST/GraphQL layer already normalises outbound calls.
* **QuickBooksDesktopAdapter** (new): builds/queues qbXML, parses responses, handles retries.
* **Event-driven approach**: domain events (`product.created`, `order.invoiced` …) publish to the adapter queue.

---

## 2 | Work-Stream at a Glance

| Phase                 | Sprint(s) | Major Outputs                                                          |
| --------------------- | --------- | ---------------------------------------------------------------------- |
| *Analysis & Mapping*  | 1         | Data-mapping workbook, field-level specs, adapter skeleton             |
| *Core CRUD Build*     | 2–3       | Item, Customer, Vendor, Invoice, Payment, PO sync (Add/Mod/Query)      |
| *Advanced Objects*    | 4         | Sales Orders, Estimates, Credit Memos, Inventory Adjustments           |
| *Edge-Cases & Ops*    | 5         | Taxes, Multi-currency, Serial/Lot fields, Bulk-import, Error UI        |
| *QA & Perf Hardening* | 6         | 500-txn load test, fail-over drills, security scan, run-book finalised |
| *UAT & Cut-over*      | 7         | Parallel-run, recon reports, user training, go-live checklist          |
| *Hyper-care*          | 8         | Defect triage, metrics hand-off, SLA baseline                          |

*(2-week sprints → ≈ 16 weeks total; resource plan assumes 2 Rails engineers + 1 QA + 0.5 DevOps)*

---

## 3 | Step-by-Step Implementation Detail

| Seq   | Area                      | Task                                                                                                                                                                         | Owner          | Acceptance                                   |
| ----- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | -------------------------------------------- |
| **A** | **Foundation**            | • Fork `qbwc`, `qbxml`, `qbwc_requests`<br>• Patch for Rails 8, Ruby 3.3<br>• Add feature flag `QB_MODE=desktop`                                                             | Dev Lead       | Unit specs green, CI runner (Windows) passes |
| **B** | **Field Mapping**         | • Build Google-sheet workbook per object:<br>  OneForce field → QBD XML element → Data-type → Rules                                                                          | BA + Architect | Approved by Finance                          |
| **C** | **Adapter Services**      | • `XmlBuilder::Qbd` (hash → qbXML)<br>• `XmlParser::Qbd` (qbXML → hash)<br>• `QueueDispatcher` (splits >100 txn)                                                             | Devs           | 90 % unit-test coverage                      |
| **D** | **Event Hooks**           | • Subscribe to domain events:<br>  `ProductCreated`→`ItemAddRq`<br>  `PriceBookUpdated`→`ItemModRq`<br>  `OrderPlaced`→`SalesOrderAddRq`<br>  `OrderInvoiced`→`InvoiceAddRq` | Devs           | New event publishes → XML job queued in <1 s |
| **E** | **Retry & Error UI**      | • Table `failed_qbd_requests`<br>• Admin screen with "Retry", "Discard", log detail                                                                                          | Dev + UX       | QA can force retry; events reconciled        |
| **F** | **Batch & Performance**   | • Nightly 1 000-txn push test<br>• Ensure QBWC timeout (2 min) not exceeded (chunking)                                                                                       | QA Lead        | ≤ 5 % failure; automatic resume              |
| **G** | **Security & Ops**        | • HTTPS only; IP allow-list<br>• MFA on RDP/VPN<br>• Backup `.QBW` nightly<br>• Health-check endpoint `/qbd/status`                                                          | DevOps         | Run-book signed off by Security              |
| **H** | **UAT / Parallel Books**  | • Dual-entry fortnight: QBO (read-only) vs QBD<br>• Reconciliation report (differences = 0)                                                                                  | Finance + QA   | Signed "Data Match" report                   |
| **I** | **Cut-over & Hyper-care** | • Disable QBO adapter flag<br>• Monitor sync lag metric (<15 min) for 2 weeks<br>• SLA & alerting dashboard live                                                             | DevOps         | Sign-off by Steering Committee               |

---

## 4 | Data-Mapping Snapshot (excerpt)

| OneForce Module     | QBD List / Txn                     | Key Fields                                                                                |
| ------------------- | ---------------------------------- | ----------------------------------------------------------------------------------------- |
| **Products**        | `ItemInventoryAddRq` / `ItemModRq` | `Name`, `SalesDesc`, `SalesPrice`, `IncomeAccountRef`, `QuantityOnHand`, `COGSAccountRef` |
| **Customers**       | `CustomerAddRq` / `CustomerModRq`  | `Name`, `BillAddress`, `Email`, `Phone`                                                   |
| **Orders**          | `SalesOrderAddRq`                  | `TxnDate`, `CustomerRef`, `InventoryLineAdd` (SKU, Qty, Rate)                             |
| **Invoices**        | `InvoiceAddRq`                     | `ARAccountRef`, `DueDate`, `InvoiceLineAdd`                                               |
| **Purchase Orders** | `PurchaseOrderAddRq`               | `VendorRef`, `InventoryLineAdd`                                                           |
| **Payments**        | `ReceivePaymentAddRq`              | `CustomerRef`, `AppliedToTxnAdd`                                                          |

(Complete mapping workbook lives in Confluence ▸ *Integration ▸ QBD ▸ Field-Map v1.3*.)

---

## 5 | Environments & Deployment

| Env    | Purpose                  | QBD Host                                | Notes                           |
| ------ | ------------------------ | --------------------------------------- | ------------------------------- |
| *DEV*  | Unit & feature work      | Local Windows 11 VM                     | Test company file reset nightly |
| *QA*   | Integration & regression | Cloud host (Right Networks)             | Web Connector 15-min poll       |
| *UAT*  | Client verification      | Same cloud host, separate company file  | MFA-protected RDP               |
| *PROD* | Live accounting          | Enterprise cloud host, multi-user seats | Fail-over snapshot every 6 h    |

*CI/CD* – GitHub Actions builds adapter gem, runs Linux specs, then triggers Windows self-hosted runner for qbXML integration suite; artefacts include signed `.QWC` and deployment script.

---

## 6 | Testing Strategy

* **Unit tests** – 90 % coverage on builders/parsers.
* **Integration tests** – Windows runner spins QB in "no-UI" mode, emulates Web Connector.
* **Performance** – push 5 000 mixed txns, ensure <10 min full cycle.
* **Security** – OWASP ZAP against `/qbd/status`; RDP brute-force lockout 10 attempts.
* **UAT scripts** – finance team walks through real order-to-cash & procure-to-pay scenarios.

---

## 7 | Cut-over Checklist (condensed)

1. **Freeze QBO** to read-only.
2. **Final data sync** from QBO → QBD via Intuit migration tool.
3. **Flip feature flag** `QB_MODE=desktop` = true; verify Web Connector status green.
4. **Run Day-1 Reconciliation** (all OneForce totals = QBD GL totals).
5. **Send "go-live" notice** to end-users; archive QBO login details in vault.
6. **Start 14-day hyper-care** (24 h response SLA on integration issues).

---

## 8 | Governance & Reporting

* Risk register IDs **QBD-01 → QBD-13** owned, reviewed every sprint.
* Weekly burn-up chart for adapter epic.
* Sync lag metric surfaced on Ops dashboard (Prometheus exporter + Grafana).

---

## 9 | Key Resources

| Link                                              | Description                                        |
| ------------------------------------------------- | -------------------------------------------------- |
| Confluence ▸ *Integration ▸ QBD ▸ Field-Map.xlsx* | Authoritative mapping sheet                        |
| GitHub ▸ *oneforce-integration* repo              | Feature branch `feature/qbd-adapter`               |
| SharePoint ▸ *Installers*                         | Enterprise installer, Web Connector, signed `.QWC` |
| Loom folder ▸ *QBD Walk-throughs*                 | Demo videos per sprint                             | 