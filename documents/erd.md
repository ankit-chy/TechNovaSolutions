# TechNova Quote-to-Cash data model

How to read it:

- **Solid line** = master-detail. **Dotted line** = lookup.
- `||` = exactly one, `|o` = zero or one, `o{` = zero or many.
- This is the target design. Objects are added story by story.

```mermaid
erDiagram
    Partner_Program__c |o..o{ Account : "sets tier of"
    Account |o..o{ Partner_Registration__c : "created from"
    Account ||..o{ Deal_Registration__c : "partner registers"
    Account ||..o{ Opportunity : "customer of"
    Account |o..o{ Opportunity : "partner on"
    Deal_Registration__c |o..o{ Opportunity : "source of"
    Opportunity |o..o{ Deal_Registration__c : "linked back to"
    Opportunity ||--o{ Quote : "has"
    Quote ||--o{ QuoteLineItem : "has"
    Product2 ||..o{ QuoteLineItem : "priced on"
    Quote |o..o{ Order : "becomes"
    Account ||..o{ Order : "places"
    Contract |o..o{ Order : "covers"
    Account ||..o{ Contract : "signs"
    Opportunity |o..o{ Contract : "renews"
    Order ||--o{ OrderItem : "has"
    Product2 ||..o{ OrderItem : "sold on"
    Order ||..o{ Invoice__c : "billed by"
    Account ||..o{ Invoice__c : "owes"
    Invoice__c ||--o{ Invoice_Line__c : "has"
    OrderItem |o..o{ Invoice_Line__c : "billed as"
    Invoice__c |o..o{ Payment__c : "paid by"
    Opportunity ||--o{ Partner_Commission__c : "earns (backlog)"

    Partner_Program__c {
        picklist Tier__c
        percent Commission_Rate__c
        percent Max_Discount__c
    }
    Partner_Registration__c {
        lookup Account__c
        picklist Status__c
    }
    Deal_Registration__c {
        lookup Partner_Account__c
        lookup Opportunity__c
        text Normalized_Key__c UK
        picklist Status__c
    }
    Account {
        lookup Partner_Program__c
    }
    Opportunity {
        lookup Partner_Account__c
        lookup Deal_Registration__c
        picklist Source__c
    }
    Order {
        text Quote_Key__c UK
        picklist ERP_Sync_Status__c
    }
    Contract {
        lookup Renewal_Opportunity__c
    }
    Invoice__c {
        lookup Order__c
        lookup Account__c
        text Billing_Key__c UK
        picklist Status__c
    }
    Payment__c {
        lookup Invoice__c
        text Gateway_Event_Id__c UK
        currency Amount__c
    }
    Integration_Log__c {
        text Record_Id__c
        picklist Status__c
    }
```

`Integration_Log__c` has no line on purpose. It stores the record ID as text, so it can log any object.

## Why each relationship is this type

| Child | Parent | Type | Why |
| --- | --- | --- | --- |
| Account | Partner_Program__c | Lookup | Tier rates live in one place, and most accounts are not partners |
| Partner_Registration__c | Account | Lookup | The Account exists only after approval |
| Deal_Registration__c | Account (partner) | Lookup | Deals need their own owner and private sharing |
| Deal_Registration__c | Opportunity | Lookup | The Opportunity exists only after approval |
| Opportunity | Account (customer) | Standard | Standard Salesforce link to the customer |
| Opportunity | Account (partner) | Lookup | Direct deals have no partner |
| Opportunity | Deal_Registration__c | Lookup | Shows where the deal came from |
| Quote | Opportunity | Standard, behaves like master-detail | A quote belongs to one deal |
| QuoteLineItem | Quote | Standard, behaves like master-detail | Lines mean nothing without the quote |
| QuoteLineItem, OrderItem | Product2 | Standard | Products and prices come from one catalog |
| Order | Quote | Standard lookup | Traces the order to the accepted quote |
| Order | Account | Standard | Identifies the customer |
| Order | Contract | Standard lookup | One contract can cover several orders |
| OrderItem | Order | Standard, behaves like master-detail | Lines mean nothing without the order |
| Contract | Account | Standard | Identifies who signed |
| Contract | Opportunity (renewal) | Lookup | The renewal deal is created later |
| Invoice__c | Order, Account | Lookup | Finance needs its own access |
| Invoice_Line__c | Invoice__c | Master-detail | Lines mean nothing without the invoice, and need roll-ups |
| Invoice_Line__c | OrderItem | Lookup | Shows which sold item was billed |
| Payment__c | Invoice__c | Lookup | A payment can arrive before it is matched |
| Partner_Commission__c (backlog) | Opportunity | Master-detail | Commission rolls up to the deal |
