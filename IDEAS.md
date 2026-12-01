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

### Decisions so far
- **Display hardware, stage 1:** old Google Pixel 7a mounted on the wall.
  - Build it as a web app / PWA running full-screen (kiosk browser, screen kept on, on the charger).
  - Same code can then run on a Pi in Chromium kiosk mode, so moving is cheap.
- **Display hardware, stage 2 (only if worth it):** Raspberry Pi with either a
  touchscreen or a screen + physical buttons (buttons suit the 8-bit feel —
  keep the UI navigable with up/down/select so both input modes work).
- **Supermarkets:** Delhaize and Albert Heijn. Both show receipts in their phone apps.
- **Receipt import strategy:**
  1. Try automatic pull first (check whether either app's receipts can be fetched,
     e.g. via unofficial/community APIs — needs investigating, may be fragile).
  2. Fallback: manual upload — share a screenshot / PDF / photo of the receipt from
     the phone, parse it with OCR, then confirm the matched items.
  - Build the manual path first; it works for both stores no matter what.

### Open questions
- Can Delhaize / Albert Heijn receipts be fetched automatically? (to investigate)
- What format do the in-app receipts export as (PDF, image, share text)?
- How much manual input is acceptable vs. fully automatic?
- Single household or multi-user (family members updating from their phones)?
- Language/locale for product names (e.g. Arabic + English)?

### Possible first step (MVP)
1. Web app (PWA) shown full-screen on the Pixel 7a: manual inventory + 8-bit UI.
2. Shared grocery list on your own phone, synced through a small backend.
3. Manual receipt upload (Delhaize + AH) → OCR → item matching → purchase history.
4. Usage trends + "running out soon" predictions.
5. Investigate automatic receipt pulling; move to the Pi if the phone setup is limiting.
