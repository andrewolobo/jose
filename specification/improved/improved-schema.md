### **1. Payment Category**

_(Defines the category of each financial item)_

- **ID**
- **Type** (Bill, Grocery, Internet Subscription, Debt)
- **Description** (optional)

---

### **2. Payment Schedules**

_(Defines how often a recurring payment happens)_

- **ID**
- **Schedule** (Monthly, Bi-Weekly)
- **Interval Days** (e.g., 30, 14)

---

### **3. Payment Statuses**

_(Tracks the current state of a bill or subscription)_

- **ID**
- **Status** (Paid, Pending, Due)

---

### **4. Payment Priority**

_(Defines urgency)_

- **ID**
- **Priority** (High, Medium, Low)

---

### **5. Currency**

_(Supports conversion and reporting)_

- **ID**
- **Currency Code** (UGX, USD, EUR…)
- **Currency Name**
- **Symbol**
- **Base Exchange Rate** (Base exchange marker)

---

### **6. Items Table (Groceries & Home Supplies)**

Tracks every grocery or household item.

- ID
- Name
- CategoryID
- PriorityID
- Default Vendor (optional)
- Unit (kg, L, pack, etc.)

---

### **7. Purchases Table**

Records each purchase of an item.

- ID
- UserID
- ItemID
- Brand
- Quantity/Units
- Price
- CurrencyID
- DatePurchased

---

### **8. Item Tracking Table**

Tracks current stock and depletion.

- ID
- UserID
- ItemID
- PreviousPurchaseDate
- LastPurchaseDate
- PurchaseInterval - Difference Between Previous and Last Purchase dates
- ExpectedNextPurchaseDate
- LastUpdated

---

### \*\*9. Vendors Table

Needed for drafting messages to vendors.

- ID
- Name
- Contact Number / WhatsApp
- Email (optional)
- PreferredDeliveryTime (optional)

---

### **10. Order Messages Table**

Tracks drafted and sent vendor messages.

- ID
- VendorID
- MessageBody
- Message Channel - SMS, Email, Whatsapp, Manual(When Users asks for message to be drafted but not sent, as user will copy the message and send it themselves)
- DateCreated
- DateSent (nullable)
- Status (Pending / Sent)

---

### **11. Users**

- UserID
- Username
- NickName - Optional
- TelegramID
- ContactNumber
- EmailAddress - Optional
- Status - Active, Pending, Inactive

---

### **12. User Vendors**

- ID
- UserID
- VendorID

---
