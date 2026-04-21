# SAP O2C Quick Reference Checklist
**Anjaneya Mohapatra | Roll: 23052381 | SAP SD — KIIT**

---

## Pre-requisites Checklist

- [ ] Company Code 1000 created and activated
- [ ] Sales Organization 1000 defined and assigned to Company Code
- [ ] Distribution Channel 10 and Division 00 configured
- [ ] Plant 1000 created and assigned
- [ ] Shipping Point SP01 configured
- [ ] Pricing Procedure RVAA01 configured and assigned
- [ ] Tax Procedure TAXINN with JGST (18%) configured
- [ ] Account Determination (VKOA) set up for Revenue (GL 800000) and Tax (GL 220100)
- [ ] Number ranges defined for all document types

---

## Step 1 — Customer Master (XD01)

- [ ] Account Group selected (ZSD1)
- [ ] General Data: Name, Address, Country (IN) entered
- [ ] Company Code Data: Reconciliation Acct (140000), Payment Terms (ZB30)
- [ ] Sales Area Data: Shipping conditions, pricing procedure assigned
- [ ] Customer saved → Customer No. **10001**

---

## Step 2 — Inquiry (VA11)

- [ ] Inquiry type: IN
- [ ] Sold-to Party: 10001
- [ ] Material: MAT-1001, Qty: 50
- [ ] Validity dates set
- [ ] Inquiry saved → **IN-20001**

---

## Step 3 — Quotation (VA21)

- [ ] Created with reference to Inquiry IN-20001
- [ ] Pricing verified: PR00 + JGST = INR 3,54,000
- [ ] Delivery date confirmed: May 1, 2026
- [ ] Quotation saved → **QT-20123**

---

## Step 4 — Sales Order (VA01)

- [ ] Order Type: OR
- [ ] Created with reference to Quotation QT-20123
- [ ] ATP Check passed (stock: 200 units at Plant 1000)
- [ ] Credit Check passed (within INR 10,00,000 limit)
- [ ] Net Value confirmed: INR 3,54,000
- [ ] Sales Order saved → **SO-12345**

---

## Step 5 — Delivery & Goods Issue (VL01N / VL02N)

- [ ] Outbound Delivery created (VL01N) ref. SO-12345
- [ ] Picking completed (LT0A) — 50 units from Bin A-01-01
- [ ] Transfer Order confirmed
- [ ] Packing done — 5 cartons x 10 units
- [ ] Post Goods Issue executed (VL02N)
- [ ] Stock reduced: 200 → 150 units
- [ ] COGS posted to FI: DR 400000 / CR 300000
- [ ] Delivery saved → **DEL-80123**

---

## Step 6 — Billing (VF01)

- [ ] Billing Type: F2
- [ ] Created with reference to Delivery DEL-80123
- [ ] Invoice amount: INR 3,54,000
- [ ] FI posting verified:
  - [ ] DR Customer (140000): 3,54,000
  - [ ] CR Revenue (800000): 3,00,000
  - [ ] CR GST Output (220100): 54,000
- [ ] Invoice saved → **INV-90001**
- [ ] Invoice sent to customer

---

## Step 7 — Incoming Payment (F-28)

- [ ] Payment received: INR 3,54,000
- [ ] House Bank: HDFC
- [ ] Open item INV-90001 selected and cleared
- [ ] FI posting verified:
  - [ ] DR Bank (113100): 3,54,000
  - [ ] CR Customer (140000): 3,54,000
- [ ] Payment Document saved → **PY-55001**
- [ ] Customer balance: **INR 0 — O2C Cycle Complete**

---

## Document Flow Summary

```
IN-20001 (Inquiry)
    └── QT-20123 (Quotation)
            └── SO-12345 (Sales Order)
                    └── DEL-80123 (Outbound Delivery)
                            └── INV-90001 (Invoice / Billing)
                                    └── PY-55001 (Payment Document)
```

---

*KIIT SAP Capstone Project — April 2026*
