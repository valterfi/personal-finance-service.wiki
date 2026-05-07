# Personal Finance Service — MVP Wiki

## Overview

**personal-finance-service** is a personal finance backend service focused on monitoring expenses and sending simple financial insights through WhatsApp.

The MVP will focus only on two features:

1. Send a WhatsApp message for every transaction found.
2. Run expense analysis twice per day: once in the afternoon and once at night.

---

## MVP Scope

### Feature 1 — WhatsApp Notification for Each Transaction

Whenever a new transaction is found, the service must send a WhatsApp message with the transaction details.

### Example Message

```text
💳 New transaction found

Amount: R$ 85,90
Description: Restaurant
Category: Food
Date: 07/05/2026 13:42
```

---

## Feature 2 — Expense Analysis Twice per Day

The service must run a spending analysis two times per day:

| Period | Suggested Time | Purpose |
|---|---:|---|
| Afternoon | 14:00 | Partial day spending summary |
| Night | 21:00 | Full day spending summary |

---

## Expense Analysis Content

Each analysis should include:

- Total amount spent
- Main spending categories
- Highest transactions
- Simple financial insight
- Warning for unusual or high spending

### Example Afternoon Analysis

```text
📊 Afternoon spending analysis

Total spent so far today: R$ 180,40

Top categories:
- Food: R$ 95,00
- Transport: R$ 45,40
- Other: R$ 40,00

💡 Insight:
Food is currently the highest spending category today.
```

### Example Night Analysis

```text
🌙 Daily spending summary

Total spent today: R$ 320,50

Top categories:
- Food: R$ 150,00
- Transport: R$ 90,00
- Other: R$ 80,50

⚠️ Highlight:
High restaurant expense detected: R$ 120,00

💡 Insight:
Today’s spending was higher than expected.
```

---

## MVP Architecture

```text
[Transaction Source]
        |
        v
[Transaction Listener]
        |
        v
[Transaction Storage]
        |
        +--------------------+
        |                    |
        v                    v
[WhatsApp Notification]  [Scheduled Analysis]
        |                    |
        v                    v
[WhatsApp Message]       [WhatsApp Summary]
```

---

## Main Components

### Transaction Listener

Responsible for finding new transactions.

Possible sources:

- Credit card API
- Bank API
- Manual file import
- Webhook
- Mock data for local MVP testing

---

### Transaction Storage

Responsible for storing transactions already processed.

For the MVP, this can be simple:

- PostgreSQL
- H2 database
- JSON file
- In-memory storage for testing

---

### WhatsApp Notification Service

Responsible for sending WhatsApp messages.

Possible integrations:

- Twilio WhatsApp API
- Meta WhatsApp Cloud API
- Local/manual integration for testing

---

### Expense Analysis Service

Responsible for grouping and analyzing expenses.

Basic calculations:

- Total spent today
- Total spent by category
- Highest transaction of the day
- Simple warning when spending is high

---

### Scheduler

Responsible for triggering the analysis twice per day.

Example using Spring Boot:

```java
@Scheduled(cron = "0 0 14 * * *")
public void runAfternoonAnalysis() {
    // Run afternoon analysis
}

@Scheduled(cron = "0 0 21 * * *")
public void runNightAnalysis() {
    // Run night analysis
}
```

---

## Suggested Package Structure

```text
com.valterfi.personalfinance
├── transaction
│   ├── Transaction.java
│   ├── TransactionService.java
│   ├── TransactionRepository.java
│   └── TransactionListener.java
├── notification
│   ├── WhatsAppNotificationService.java
│   └── WhatsAppMessageBuilder.java
├── analysis
│   ├── ExpenseAnalysisService.java
│   ├── ExpenseAnalysisScheduler.java
│   └── ExpenseAnalysisResult.java
└── config
    └── SchedulerConfig.java
```

---

## Transaction Model

```java
public class Transaction {

    private String id;
    private BigDecimal amount;
    private String description;
    private String category;
    private LocalDateTime transactionDate;
    private boolean notified;
}
```

---

## MVP Rules

### Transaction Notification Rules

- Send a WhatsApp message only once per transaction.
- Do not send duplicated notifications.
- Mark transaction as notified after successful WhatsApp delivery.
- If WhatsApp delivery fails, keep the transaction pending for retry.

---

### Analysis Rules

- Afternoon analysis should consider transactions from the start of the day until the afternoon execution time.
- Night analysis should consider all transactions from the current day.
- Analysis should be sent by WhatsApp.
- If no transactions are found, send a simple message saying there were no expenses.

---

## Example Message When No Transactions Exist

```text
✅ No expenses found so far today.
```

---

## Out of Scope for MVP

The following features are not part of the MVP:

- Web dashboard
- Mobile app
- User authentication
- Multi-user support
- Monthly reports
- Budget management
- Machine learning categorization
- Multiple bank integrations
- Advanced financial recommendations

---

## Future Enhancements

Possible future features:

- Monthly spending report
- Category budget alerts
- Integration with credit card APIs
- AI-based financial assistant
- Expense prediction
- Dashboard with charts
- Support for multiple users
- Support for multiple cards and accounts

---

## Success Criteria

The MVP is successful when:

- New transactions are detected.
- Each new transaction generates a WhatsApp notification.
- The service runs one afternoon analysis every day.
- The service runs one night analysis every day.
- The analysis summary is sent by WhatsApp.
- Duplicate transaction notifications are avoided.

---

## Project Name

```text
personal-finance-service
```

---

## Optional Assistant Name

```text
James
```

James can be used as the name of the personal finance assistant that sends the WhatsApp messages.