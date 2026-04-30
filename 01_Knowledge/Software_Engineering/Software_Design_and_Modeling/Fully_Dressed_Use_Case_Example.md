---
tags:
aliases: eb49ea3b-b599-458b-9e88-c2b755696039
created: 2025-11-13 18:19:18
modified: 2025-11-13 18:19:18
visit-later: true
parent:
---
# `= this.file.name`

# **Use Case UC1: Process Sale**

**Scope:** NextGen POS application  
**Level:** user goal  
**Primary Actor:** Cashier  

## **Stakeholders and Interests**
- **Cashier:** Wants accurate, fast entry, and no payment errors, as cash drawer shortages are deducted from his/her salary.  
- **Salesperson:** Wants sales commissions updated.  
- **Customer:** Wants purchase and fast service with minimal effort. Wants easily visible display of entered items and prices. Wants proof of purchase to support returns.  
- **Company:** Wants to accurately record transactions and satisfy customer interests.  
  - Wants to ensure that Payment Authorization Service payment receivables are recorded.  
  - Wants fault tolerance to allow sales capture even if some services (e.g., remote credit validation) are unavailable.  
  - Wants automatic and fast update of accounting and inventory.  
- **Manager:** Wants to quickly perform override operations and debug cashier issues.  
- **Government Tax Agencies:** Want to collect tax from every sale.  
- **Payment Authorization Service:** Wants digital authorization requests in the correct format and protocol and accurate accounting.

## **Preconditions**
- Cashier is identified and authenticated.

## **Success Guarantee (Postconditions)**
- Sale saved.  
- Tax correctly calculated.  
- Accounting and Inventory updated.  
- Commissions recorded.  
- Receipt generated.  
- Payment authorization approvals recorded.

---

# **Main Success Scenario (Basic Flow)**

1. Customer arrives at POS checkout with goods/services.  
2. Cashier starts a new sale.  
3. Cashier enters item identifier.  
4. System records line item, displays description, price, running total.  
   - Price computed via price rules.  
   - **Cashier repeats steps 3–4 until finished.**  
5. System presents total with taxes.  
6. Cashier tells Customer total and asks for payment.  
7. Customer pays; System handles payment.  
8. System logs sale and sends updates to Accounting and Inventory systems.  
9. System presents receipt.  
10. Customer leaves with goods and receipt.

---

# **Extensions (Alternative Flows)**

### **a. Manager override (any time):**
1. System enters Manager-authorized mode.  
2. Manager/Cashier performs override operation (cash balance change, suspended sale resume, void, etc.).  
3. System returns to Cashier-authorized mode.

---

### **b. System failure (any time):**
1. Cashier restarts System, logs in, requests recovery.  
2. System reconstructs sale state.  
   2a. If anomalies prevent recovery:  
   - 1. System signals error, records error, enters clean state.  
   - 2. Cashier starts new sale.

---

### **1a. Resume suspended sale:**
1. Cashier enters suspended sale ID.  
2. System displays resumed sale.  
   2a. *If sale not found:*  
   - 1. System signals error.  
   - 2. Cashier starts new sale and re-enters items.  
3. Cashier continues sale.

---

### **2–4a. Customer has tax-exempt status:**
1. Cashier verifies and enters tax-exempt code.  
2. System records tax-exempt status.

---

### **3a. Invalid item ID (not found):**
1. System rejects entry and signals error.

### **3b. Cashier responds to invalid ID:**
2a. Human-readable ID available (e.g., UPC):  
   1. Cashier manually enters item ID.  
   2. System displays description and price.  
2b. Invalid item ID:  
   - System signals error. Cashier tries alternate method.  
2c. No item ID but price on tag:  
   1. Cashier requests Manager approval.  
   2. Manager approves.  
   3. Cashier enters manual price.  
2d. Otherwise: Cashier consults employee for ID or price.

---

### **3b. Multiple identical items:**
1. Cashier enters category ID and quantity.

---

### **3c. Manual category + price entry (e.g., flowers):**
1. Cashier enters manual category code + price.

---

### **3–6a. Customer wants to void/remove item:**
1. Cashier enters item ID.  
2. System removes item, updates total.  
   2a. Item price exceeds cashier void limit:  
   - 1. System signals error, suggests Manager.  
   - 2. Cashier gets Manager override and repeats.

---

### **3–6b. Customer cancels sale:**
1. Cashier cancels sale.

---

### **3–6c. Cashier suspends sale:**
1. System records sale for retrieval.  
2. System prints “suspend receipt” with line items and sale ID.

---

### **4a. Customer disputes price:**
1. Cashier requests Manager approval.  
2. Manager performs override.  
3. Cashier enters new price.  
4. System updates sale.

---

### **5a. External tax service unreachable:**
1. System restarts tax service and continues.  
   1a. If not resolved:  
   - 1. System signals error.  
   - 2. Cashier manually computes tax or cancels sale.

---

### **5b. Customer eligible for discount:**
1. Cashier signals discount request.  
2. Cashier enters Customer ID.  
3. System computes discount.

---

### **5c. Customer uses store credit:**
1. Cashier signals credit request.  
2. Enters Customer ID.  
3. System applies credit and reduces price.

---

### **6a. Customer lacks enough cash:**
1. Cashier requests alternate payment.  
   1a. Customer cancels; Cashier cancels sale.

---

### **7a. Pay by cash:**
1. Cashier enters cash amount.  
2. System shows balance and opens cash drawer.  
3. Cashier deposits cash, returns change.  
4. System records cash payment.

---

### **7b. Pay by credit:**
1. Customer enters credit info.  
2. System displays for verification.  
3. Cashier confirms.  
   3a. If Cashier cancels payment:  
       - System returns to item entry.  
4. System sends external authorization request.  
   4a. External system fails:  
       - 1. System signals error.  
       - 2. Cashier requests alternate payment.  
5. System receives approval, signals Cashier, opens drawer.  
   5a. *If denied:*  
       - 1. System signals denial.  
       - 2. Cashier requests alternate payment.  
5b. *If timeout:*  
       - 1. System signals timeout.  
       - 2. Cashier retries or takes alternate payment.  
6. System records credit payment.  
7. System presents signature screen.  
8. Cashier requests signature; Customer signs.  
9. Cashier files signed receipt if paper-based.

---

### **7c. Pay by check**  
### **7d. Pay by debit**

*(Flows not fully shown in provided images.)*

---

### **7e. Cashier cancels payment:**
1. System returns to item entry mode.

---

### **7f. Customer presents coupons:**
1. Cashier records each coupon; System reduces prices.  
   1a. Coupon not valid for any purchased item:  
       - System signals error.

---

### **9a. Product rebates:**
1. System prints rebate forms and rebate receipts.

---

### **9b. Customer requests gift receipt:**
1. Cashier requests gift receipt.  
2. System prints gift receipt.

---

### **9c. Printer out of paper:**
1. System detects and signals fault.  
2. Cashier replaces paper.  
3. Cashier reprints receipt.

---

# **Special Requirements**
- Touch screen UI visible from 1 meter.  
- Credit authorization within 30 seconds 90% of the time.  
- Must support robust recovery even when remote services fail.  
- Internationalized UI text.  
- Pluggable business rules at steps 3 and 7.  
- ...

---

# **Technology and Data Variations**
- Manager override by card swipe or authorization code.  
- Item ID may be scanned or typed.  
- Item IDs may follow UPC, EAN, JAN, or SKU standards.  
- Credit account info via card reader or typed.  
- Paper signature capture still used; digital expected to become common.

---

# **Frequency of Occurrence**
- Nearly continuous.

---

# **Open Issues**
- What are the tax law variations?  
- Explore remote service recovery.  
- What customization is needed for businesses?  
- Must cashier remove cash drawer at logout?  
- Can customer swipe own card or must cashier do it?

