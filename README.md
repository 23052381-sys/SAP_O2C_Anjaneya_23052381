# SAP Capstone Project — Order-to-Cash (O2C) Complete Sales Cycle

**Student:** Anjaneya Mohapatra  
**Roll Number:** 23052381  
**Batch / Program:** SAP SD — KIIT  
**Submission Date:** April 21, 2026  

---

## Project Topic

**Order-to-Cash (O2C) — Complete Sales Cycle in SAP SD**

The Order-to-Cash process covers the complete lifecycle of a customer sale in SAP — from customer inquiry to final payment receipt. This project implements O2C end-to-end for a fictitious company **KIIT Electronics Ltd.** using SAP Sales & Distribution (SD).

---

## Repository Contents

| File | Description |
|------|-------------|
| `SAP_O2C_Project_Report.pdf` | Final project report (4-5 pages, A4 format) with problem statement, solution, steps, tech stack, and future improvements |
| `SAP_O2C_Process_Flow.docx` | Detailed step-by-step process document with all transaction codes, tables, and configuration details |
| `SAP_O2C_Checklist.md` | Quick-reference checklist of all O2C steps, T-codes, and documents |
| `README.md` | This file |

---

## O2C Process Overview

The following 7 steps make up the complete Order-to-Cash cycle implemented in this project:

| Step | Activity | T-Code | Document |
|------|----------|--------|----------|
| 1 | Customer Master Setup | XD01 | Customer Master |
| 2 | Customer Inquiry | VA11 | Inquiry (IN) |
| 3 | Quotation | VA21 | Quotation (QT) |
| 4 | Sales Order | VA01 | Sales Order (OR) |
| 5 | Outbound Delivery + Goods Issue | VL01N / VL02N | Delivery (LF) |
| 6 | Billing / Invoice | VF01 | Invoice (F2) |
| 7 | Incoming Payment & Clearing | F-28 | Payment Document |

---

## Business Scenario

- **Company:** KIIT Electronics Ltd.
- **Customer:** Tech Solutions Pvt. Ltd. (Customer No. 10001)
- **Product:** Laptop XZ-500 (Material: MAT-1001)
- **Quantity:** 50 Units
- **Value:** INR 3,00,000 + 18% GST = **INR 3,54,000**
- **SAP System:** SAP ECC 6.0 / S/4HANA
- **Pricing Procedure:** RVAA01
- **Tax Procedure:** TAXINN (GST 18%)

---

## Key Transaction Codes

| T-Code | Description |
|--------|-------------|
| XD01 | Create Customer Master |
| VA11 | Create Inquiry |
| VA21 | Create Quotation |
| VA01 | Create Sales Order |
| VL01N | Create Outbound Delivery |
| LT0A | Create Transfer Order (Picking) |
| VL02N | Change Delivery / Post Goods Issue |
| VF01 | Create Billing Document |
| F-28 | Post Incoming Payment |
| FD32 | Customer Credit Management |
| VA05 | List of Sales Orders |
| VF04 | Billing Due List |

---

## Integration Points

- **SD → MM:** Post Goods Issue reduces inventory stock
- **SD → FI:** Billing creates Accounts Receivable and Revenue postings automatically
- **SD → CO:** Sales order assigned to profitability segment for margin analysis
- **FI → SD:** Credit Management checks customer credit limit before order confirmation

---

## Unique Features Implemented

1. End-to-end document flow with full audit trail
2. Automatic pricing with GST (TAXINN) via RVAA01 pricing procedure
3. Credit Management (FD32) with INR 10,00,000 credit limit
4. ATP (Availability-to-Promise) check on sales order
5. Automatic FI account determination via VKOA table

---

*Submitted as part of KIIT SAP Capstone Project — April 2026*
