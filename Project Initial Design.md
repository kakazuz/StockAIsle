# StockAIsle: Project Initial Design

**Team members:** Mason Pace, Zachary Kakazu

## Purpose

StockAIsle is a mobile app that helps families and college roommates keep track of the food they have at home and the groceries they need to buy. Each household shares one inventory, grouped by storage location (fridge, freezer, pantry), and shared shopping lists. When a shopping trip is finished, the list is completed and the bought items move straight into the inventory, so the grocery list stays connected to the kitchen. The goal is to stop forgetting things at the store and keep food from going to waste. The app also works offline, since people often use shopping lists inside stores with bad signal.

Things to add or consider from Andrew:
how to delete items with 0 quantity
the goal is making things easy

## ERD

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

## System Diagram

```mermaid
flowchart LR
    subgraph Client["Mobile app (Expo / React Native, TypeScript)"]
        UI["Screens: auth, household, inventory, shopping lists, settings"]
        Cache["Offline read cache"]
        Queue["Offline mutation queue"]
    end

    subgraph Server["Backend API (Python FastAPI)"]
        Auth["Auth: register, login, token refresh, email verify, reset password"]
        HH["Households, members, invites"]
        Inv["Inventory: locations, food types, food items, search"]
        SL["Shopping lists, list items, complete list"]
        Sync["Sync: updated_since endpoints, last-write-wins"]
    end

    DB[("Supabase Postgres with RLS")]
    Email["Email provider"]

    UI --> Cache
    UI --> Queue
    UI -- "HTTPS / JSON" --> Auth
    UI -- "HTTPS / JSON" --> HH
    UI -- "HTTPS / JSON" --> Inv
    UI -- "HTTPS / JSON" --> SL
    Queue -- "replay on reconnect" --> Sync
    Sync --> Cache
    Auth --> DB
    HH --> DB
    Inv --> DB
    SL --> DB
    Sync --> DB
    Auth --> Email
    Email -- "deep link" --> UI
```

## Tech Stack

| Layer | Choice |
|---|---|
| Mobile app | Expo (React Native) with TypeScript |
| Backend | Python FastAPI with Alembic migrations |
| Database | Supabase Postgres with Row Level Security |
| Offline | Persisted cache + mutation queue |
| Hosting/Pages | Netlify for policy and support pages |

## Daily Goals

- [x] Set up repos, CI, and environment config
- [ ] Scaffold the Expo app and FastAPI project; run database migrations and enable RLS
- [ ] Auth: register/login endpoints, token refresh, email verification, password reset, and app screens
- [ ] Households: create household on signup, invite codes, members list, admin roles
- [ ] Inventory: locations, food types, food items CRUD, quantity +/-, search, inventory screen
- [ ] Shopping lists: list CRUD, add/check off items, complete list into inventory
- [ ] Offline support: read cache, mutation queue, sync endpoints, offline banner
- [ ] Settings and polish: household settings, account management, loading/error states, accessibility
- [ ] Release: production hosting, backups, monitoring, security review, TestFlight testing, store submission

