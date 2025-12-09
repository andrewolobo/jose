##### Technical Requirements

1. **Telegram Bot** — your _primary interface_ to end users
2. **Web Portal (Svelte)** — user onboarding + user account management
3. **Admin Console (Svelte)** — staff-facing management and analytics

All backed by:

- **Node.js / Express API**
- **SQL Server database**
- **Azure-hosted LLM + Google ADK agent layer**

---

## 🤖 **User Journey Experience**

### **1. User starts on Telegram**

- A person sends **“Hi”** to your Telegram bot.
- Bot receives a webhook → Express API processes.
- API checks SQL Server:

  - **IF user doesn’t exist → create temporary ID**
  - **IF user exists → proceed normally**

The bot replies:

> “Welcome! Tap the link to complete your registration.”

### **2. User completes registration on Web UI (Svelte)**

- Link takes them to a secure Svelte-powered onboarding page.
- The page shows a prefilled Telegram ID and asks for:

  - Name
  - Email
  - Optional profile info

- Express API saves this to SQL Server.

When done, the bot messages them:

> “You're all set 🎉. How can I assist you today?”

---

## 🧠 **How the AI Works (LLM + Google ADK Agent)**

When a user asks a question in Telegram:

1. Express API receives the message.
2. Sends the user’s query + context to your **LLM hosted on Azure**.
3. **Google ADK agent layer** handles:

   - Tool usage
   - Reasoning and planning
   - API calls (if needed)
   - Multi-step task execution

Example:

> “Show me my payment history.”

LLM calls your internal **GET /user/payments** endpoint → retrieves → formats → sends result back to Telegram.

---

## 🖥️ **Admin + Management Views**

### **Admin Web Portal**

Svelte dashboard shows:

- User list
- Registration tracking
- Conversation logs
- AI activity logs (via ADK traces)
- Analytics & charts
- Buttons for disabling users, viewing profiles, etc.

### **User Management Portal**

This is a lighter UI for users themselves if necessary:

- Edit profile
- View notifications
- View activity

Both portals use the same Express API and SQL database.

---

## 🏗️ **System Architecture Visualization (Text)**

```
             ┌───────────────────────────┐
             │       Telegram User        │
             └──────────────┬────────────┘
                            │
                     Telegram Bot API
                            │
                    Webhook to Express
                            │
          ┌─────────────────┴──────────────────┐
          │                                    │
  Node.js / Express API                 Svelte Web Portal
          │                                    │
          └──────────────┬─────────────────────┘
                         │
                  SQL Server DB
                         │
                         ▼
                  Azure-hosted LLM
                         │
                         ▼
               Google ADK Agent Layer
```

---

## 🤯 The Experience in One Smooth Scenario

1. User messages the bot → bot sees they are new.
2. Bot sends them a link → they open the Svelte registration form.
3. Express saves user → bot welcomes them.
4. They ask something → LLM interprets → ADK agent triggers correct backend tools.
5. Admin logs into admin portal → sees user’s actions, analytics, logs.

---

## 👍 Want a full technical architecture blueprint?

I can generate:

- a clean system diagram
- event flow diagram
- database schema
- API endpoint suggestions
- recommended folder structure for Node + Svelte
- or even mock up the UI screens

Just tell me what you want next.
