```mermaid
erDiagram

  Invoice {
    int InvoiceId PK
    int PersonId FK
  }

  InvoiceItem {
    int InvoiceItemId PK
    int InvoiceId FK
    decimal Amount "NULL"
  }

  InvoicePayment {
    int InvoicePaymentId PK
    int PaymentId FK
    int InvoiceId FK
    decimal Amount "NULL"
  }

  Payment {
    int PaymentId PK
    int PersonId FK
    char PaymentMethod "NULL"
    decimal PaymentAmount "NULL"
  }

  Person {
    int PersonId PK
    varchar LastName "NULL"
    varchar FirstName "NULL"
  }

Person ||--o{ Invoice : PersonId
Invoice ||--|{ InvoiceItem : InvoiceId
Invoice ||--o{ InvoicePayment : InvoiceId
InvoicePayment ||--|| Payment : InvoicePaymentId
Person ||--o{ Payment : PersonId





```