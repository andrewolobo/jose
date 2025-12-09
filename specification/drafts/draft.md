digital household assistant

- Covers daily-life essentials like food, finances, schedules, and subscription tracking.
  adds items/subscriptions/bills to your list
  marks items purchase
  keeps track of home use items, their depletion and expenditures
  drafts order messages to grocery vendors and supermarkets when items are due
  shares weekly purchase summaries
  converts all items to base currency - Uganda Shilling

Technical Implementation

User registration interface via web portal
Telegram chat interface for primary interface
web portal for backend management of users
Telegram as primary interface to users
Web UI available for tracking and management
Web UI for Platform administration
LLM in backend to craft responses and provide agentic functionality

- Consists of Lightweight UI - Svelte
- Node JS API - Express
- AI Agent - Google ADK
- LLM - Azure Hosted
- SQL Server Database

Example prompts;
Organize my grocery list, draft a message to this vendor and schedule a delivery
Organize my supermarket grocery list and share it here
Mark Coffee as purchased
Mark Rice, Harpic and Vim as purchased
Add a Dropbox subscription of 11.99 a month
Mark the Kamatera VPS subscription as paid
How much will I need in groceries this month

Item Schema

- ID
- Item
- Category
- Priority
- Price

Items Purchased

- ItemID
- Client ID
- Quantity
- Total Amount
- Date of Purchase

Purchase History

- ItemID
- Client ID
- Previous Purchase
- Last Purchase
- Interval
- Next Due Purchase

Vendors

- ID
- Vendor Name
- Vendor Phone Number
- Vendor Email - Optional

Client

- Client ID
- Client Name
- Client Nickname - Optional
- Telegram ID
- Contact Number
- Email Address - Optional
- Status - Active, Pending, Inactive

Client Vendors

- ID
- Client ID
- Vendor ID

Chat interface
User Prompt - Add Banana's to the grocery list
Bot Response - What is the category?
User Response - User selection or input
Bot Response - How much does this item cost?
User Input - 20000 for 1 KG
Bot Response - How important is this item?
User Response - Very Important - Flagged as High, Low or Medium
