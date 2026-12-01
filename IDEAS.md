# Akelny — Idea Backlog

## Pantry Wall Board (8-bit style)

_Captured: 2026-12-01 — status: idea, not started_

### The idea
A wall-mounted display with a retro 8-bit / pixel-art look that shows what's in the
food cupboard and fridge. It's linked to a phone app, so the grocery list updates
on its own. Purchase history from supermarket app receipts shows how fast each
product gets used.

### Core pieces
1. **Wall board display**
   - Pixel-art UI: cupboard and fridge drawn as shelves, items as sprites
   - Stock level per item (full / half / low / out), with a blinking sprite when low
   - Could run on a tablet, Raspberry Pi + screen, or e-ink panel

2. **Inventory**
   - Two zones at first: cupboard and fridge (freezer later?)
   - Each item has a quantity or level, a unit, a location, and an optional expiry date
   - Ways to update it: tap on the board, the phone app, a barcode scan, or receipt import

3. **Phone app / sync**
   - Shared backend so the board and phone stay in sync
   - Items that run low or out go onto the grocery list automatically
   - Push notifications ("milk running low", "yogurt expires tomorrow")
   - Option to sync to an existing list app instead of building one

4. **Receipt history → usage trends**
   - Bring in purchase history from supermarket apps / e-receipts
     (API if there is one, emailed receipts, PDF/photo OCR as a fallback)
   - Match receipt line items to a standard product catalog
   - Work out the usage rate per product (time between purchases, quantity per period)
   - Predict when each item runs out, so it goes on the list before it's empty
   - Trend charts per product (also in 8-bit style)

### Open questions
- Which supermarkets / apps are used? Do they expose receipts (API, email, export)?
- Display hardware: reuse an old tablet, or build a dedicated Pi/e-ink panel?
- How much manual input is acceptable vs. fully automatic?
- Single household or multi-user (family members updating from their phones)?
- Language/locale for product names (e.g. Arabic + English)?

### Possible first step (MVP)
Web app shown full-screen on a tablet: manual inventory + 8-bit UI + a shared
grocery list on the phone. Add receipt import and trend prediction after that.
