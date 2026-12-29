<img src="assets/header.svg" alt="Seller. A small marketplace, built with Django." width="100%">

A marketplace web app where people can list things for sale, browse what others are selling and message a seller about an item.

## What you can do

* Sign up and log in
* List an item with a photo, price and category, then edit or delete it
* Search by keyword and filter by category
* See related items from the same category
* Message a seller about an item and follow the conversation in your inbox
* Manage your own listings from a dashboard

## Run it

```bash
git clone https://github.com/Jaideep0/seller.git
cd seller
pip install django pillow
python3 manage.py migrate
python3 manage.py runserver
```

Then open http://127.0.0.1:8000.

## How it is organised

| App | What it does |
| :-- | :-- |
| `core` | Home page, contact page, profile, sign up and login |
| `item` | Categories and listings |
| `conversation` | Messages between a buyer and a seller |
| `dashboard` | Your own listings |

```mermaid
erDiagram
    USER ||--o{ ITEM : lists
    CATEGORY ||--o{ ITEM : groups
    ITEM ||--o{ CONVERSATION : "is about"
    CONVERSATION ||--o{ MESSAGE : contains
    USER }o--o{ CONVERSATION : joins
```

## What I practised

* Splitting a Django project into focused apps
* Designing related tables for users, items and messages
* Image uploads, search and login protected pages

This is a learning project, so the settings are for development only.
