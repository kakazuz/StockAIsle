# StockAIsle: Final Project Report

**Team:** Mason Pace, Trey Parkinson, and Zachary Kakazu

**Repo's:** [Frontend Repo](https://github.com/devmodo1230/StockAIsle-Frontend/tree/main),  [Backend Repo](https://github.com/devmodo1230/StockAIsle-Backend)

## Project summary

StockAIsle is a mobile app that helps families and roommates track the food they have at home and the groceries they need to buy. Each household shares one inventory and its shopping lists, and finishing a shopping trip moves what was bought straight into the inventory.

**Status:** The design, the first seven database tables, and an interactive prototype are done. The mobile app and API are not built yet, so this report describes those parts as they are designed.

## Demo

![StockAIsle prototype: adding carrots to the shopping list, checking items off with no signal, and completing the trip](stockaisle-demo.gif)

**Watch the full demo video (2:21)**

https://github.com/user-attachments/assets/6e1d0675-a189-4fe8-a8e3-9e5ea1c0a8db



The demo is an interactive prototype with sample data. The phone shows what a user taps, and the panels beside it show the request or query we expect each tap to cause.

## Diagrams

### System diagram

Dashed lines mark the AI scan, which we added to the plan last.

```mermaid
flowchart LR
    subgraph Client["Mobile app (Expo / React Native)"]
        UI["Screens"]
        Cache["Offline read cache"]
        Queue["Offline change queue"]
    end

    subgraph Server["Backend API (Python FastAPI)"]
        Auth["Auth and households"]
        Inv["Inventory and search"]
        SL["Shopping lists"]
        Sync["Sync"]
        Scan["AI scan"]
    end

    DB[("Supabase Postgres with RLS")]
    Email["Email provider"]
    Vision["AI vision model"]

    UI --> Auth
    UI --> Inv
    UI --> SL
    UI --> Cache
    UI --> Queue
    Queue -- "replay on reconnect" --> Sync
    Sync --> Cache
    Auth --> DB
    Inv --> DB
    SL --> DB
    Sync --> DB
    Auth --> Email
    UI -. "photo" .-> Scan
    Scan -.-> Vision
    Scan -. "draft items to review" .-> UI
```

### What happens when you shop without signal

```mermaid
sequenceDiagram
    participant U as Shopper
    participant A as Phone app
    participant Q as Offline queue
    participant API as FastAPI
    participant DB as Postgres

    U->>A: Check off milk (no signal)
    A->>Q: Save the change on the phone
    A-->>U: Milk shows as bought
    Note over A,API: Signal returns
    Q->>API: Send queued changes
    API->>DB: Update list items (last write wins)
    API-->>A: Changes since last sync
    U->>A: Complete trip
    A->>API: Complete shopping list
    API->>DB: Add bought items to inventory
```

### Entity relationship diagram

```mermaid
erDiagram
    HOUSEHOLD ||--o{ USER : "has members"
    HOUSEHOLD ||--o{ INVITE : "issues"
    HOUSEHOLD ||--o{ LOCATION : "has"
    HOUSEHOLD ||--o{ FOOD_TYPE : "defines"
    HOUSEHOLD ||--o{ SHOPPING_LIST : "has"
    LOCATION ||--o{ FOOD_ITEM : "stores"
    FOOD_TYPE ||--o{ FOOD_ITEM : "categorizes"
    FOOD_TYPE }o--|| LOCATION : "default location"
    SHOPPING_LIST ||--o{ LIST_ITEM : "contains"
    FOOD_ITEM |o--o{ LIST_ITEM : "added from inventory"
    USER ||--o{ REFRESH_TOKEN : "has sessions"

    HOUSEHOLD {
        uuid id PK
        string name
    }
    USER {
        uuid id PK
        uuid household_id FK
        string email
        string password_hash
        bool is_household_admin
        bool email_verified
    }
    INVITE {
        uuid id PK
        uuid household_id FK
        string code
        bool revoked
    }
    LOCATION {
        uuid id PK
        uuid household_id FK
        string name
        timestamp deleted_at
    }
    FOOD_TYPE {
        uuid id PK
        uuid household_id FK
        uuid default_location_id FK
        string name
    }
    FOOD_ITEM {
        uuid id PK
        uuid household_id FK
        uuid location_id FK
        uuid food_type_id FK
        string name
        number quantity
        date expiration_date
        uuid owner_id FK
        uuid created_by FK
    }
    SHOPPING_LIST {
        uuid id PK
        uuid household_id FK
        string name
    }
    LIST_ITEM {
        uuid id PK
        uuid shopping_list_id FK
        uuid food_item_id FK
        string name
        number quantity
        bool is_purchased
    }
    REFRESH_TOKEN {
        uuid id PK
        uuid user_id FK
        bool revoked
    }
```

## What we learned

1. **Collaboration difficulties** Trying to find time to meet and match up everyones schedule was one of the harder non coding problems we ran into. I learned that collaboration is so important but requires a lot of time in pre-development stages to lock down ideas and goals.
2. **Offline support has to be designed in from the start.** "It should work in a store with bad signal" sounded like one feature. It turned into a cache, a queue, sync endpoints, and a rule for what happens when two people edit the same item.
3. **We planned wider than we could build.** We spent our logged 11 hours on goals, design, and tables, and did not reach the app screens. Next time we would build one small feature all the way through, from screen to database, before designing the rest.

## Does the project integrate with AI?

Yes, in the design, but it is not built yet. Typing in every grocery is the most tedious part of an inventory app, so we plan an **AI scan**:

1. The user photographs a receipt, or an open fridge or pantry.
2. The API sends the photo to an AI vision model, which returns each food item with a quantity, a suggested location, and a typical shelf life.
3. The user reviews and fixes the list. Nothing is saved until they confirm, because the model can misread an item.

Scene 7 of the demo video shows this flow.

## How we used AI to build it

- **Prototype:** Claude turned our design document into the interactive prototype in the demo, including the sample data and the example requests and queries.
- **Report:** Claude drafted and recorded the demo video and GIF from the prototype.

## Why this project is interesting to us

Almost everyone has bought something they already had, forgotten the one thing they went to the store for, or thrown out food that went bad in the back of the fridge. It gets worse with college students, several people share a kitchen and nobody knows what the others bought. We like that the problem is ordinary but the solution is not trivial: several people need to share the same data, often from inside a store with no signal, and it has to be easier than not using an app at all.

## Failover, scaling, performance, authentication, and concurrency

### Failover

- **No signal, or the API is down:** the app shows the inventory and lists saved on the phone, and queues any changes to send later.
- **AI scan is down:** users can still add items by hand, so nothing else depends on it.
- **Database is down:** If Supabase is down, its game over.

### Scaling

- Nearly every row belongs to one household, so a query only touches a small amount of data no matter how many households sign up.
- The API keeps its data in Postgres, so we can run more copies of it behind a load balancer. The database would be the first bottleneck.

### Performance

- Screens load from the phone's cache first.
- Sync asks only for rows changed since the last update.
- Search runs as you type, so the app should wait for a short pause before each request.

### Authentication

- Users register with an email and password. We store only a hash of the password and verify the email address.
- Logins use refresh tokens that we can revoke, and roommates join a household with an invite code.
- Row Level Security limits each user to their own household. This only protects us if the API passes the user's identity to the database, so it needs its own tests.

### Concurrency

- When two people edit the same item, the last write wins. That is fine for checking a box, but risky for quantities: if two roommates each use one egg at the same time, one change could be lost. Sending "subtract 1" instead of the new total would fix that.
- A queued change could be sent twice if the signal drops partway. Giving each change its own ID lets the API ignore repeats, so a trip can't restock the kitchen twice.

## More

- [Initial design document](Project%20Initial%20Design.md)
- [Project log](projectlog.md)
