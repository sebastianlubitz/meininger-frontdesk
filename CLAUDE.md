# MEININGER Front Desk Tool

Web app for hotel staff (front desk / housekeeping). Single file: `index.html` (vanilla HTML/CSS/JS, no build step). UI language: **English**. Chat language with the owner (Sebastian): German.

Live prototype (Claude artifact, private): https://claude.ai/artifact/FxGnScBdYmSviSYqco6Wj5

## Status
Prototype with generated demo data (70 rooms, seeded random, tied to today's date). State is saved only in the browser (`localStorage`, key `frontdesk.v1`). No backend, no SIHOT connection yet.

## Rooms
- 7 floors, 10 rooms per floor: 101–110 … 701–710. First digit = floor.
- Category by last digit: 01–02 Single Room, 03–06 Twin Room, 07–09 Quad Room, 10 Six-Bedded Room.

## Function 1 – Breakfast Control
List of all rooms: room, guest name, breakfast today (Yes/No), persons, arrival → departure. Search by room number, filter by floor (plus breakfast yes/no filter). Summary tiles: rooms/guests with breakfast today, occupied rooms.

## Function 2 – Breakfast Ordering
Enter a room number → see guest, persons, arrival/departure and the breakfast days. Sell breakfast **for today only** or **for all upcoming days**. Also: cancel upcoming breakfast.
Rule used: breakfast days = morning after arrival up to and including departure day. Checked-out guests cannot be sold breakfast.

## Function 3 – Housekeeping
List with: room, category, floor, housekeeping status, guest name, room-status icon. Search, floor filter, status filter.
- Housekeeping statuses: `Dirty`, `Arrival not clean`, `Room OK`.
- Empty room: guest field empty, usually `Arrival not clean`.
- Button "Room OK" per row; multi-select with checkboxes + "Mark as Room OK" for several rooms.
- Room-status icon (only rooms with a guest): ✓ check = guest in house, room dirty; hand with cleaning cloth = in house, cleaned (stay-over cleaning); circle with plane = guest checked out (checkout cleaning needed).
- Setting a checked-out room to Room OK empties the room (guest removed).

## Function 4 – Dinner Calculation (tab label "Dinner Calculation")
Inspired by meininger-menu-demo.netlify.app. Choose one of 5 demo menus, set guests (PAX, steps of 5) and service time. Result view: lines grouped Starter/Main/Dessert/Bread/Drink with quantity per PAX count and allergen chips. Order list view: need vs. (simulated) stock → "order n" or "take out n". Restriction chips highlight lines with selected allergens. "Save service" stores up to 8 services (localStorage key `frontdesk.dinner.v1`), "Print" uses a print stylesheet. Menu/stock data is demo data inside index.html (MENUS, davail()).

## Design (own dark "cockpit" style, Tesla-inspired but deliberately NOT a copy of meininger-menu-demo.netlify.app)
Graphite background (#0b0d10 → #10141a), flat panels with hairline borders (10px radius, no glow, no dot grid), electric blue accent (#3e6ae1) with ice-cyan highlights (#5ad1ff), Barlow font (Google Fonts, system fallback), thin large numerals, uppercase wide-tracked labels. Navigation: left icon rail on desktop (>=900px), flat full-width bottom bar on phones, active tab marked by a thin blue line. Square-ish 6px buttons/chips. No splash screen, no emoji; dinner menus are own demo menus numbered 01-05. Logo: logo.png (red, transparent) embedded as base64 in the header.

## Open points / next steps
1. Replace demo data with real data (SIHOT PMS interface) – need data source and API/export details.
2. Shared state for all staff (database/backend) instead of per-browser localStorage; user login/roles; audit of who changed what.
3. Swap logo for the official SVG; embed Nort font if licensed.
4. Real-time refresh, per-hotel selection (multi-hotel), maybe breakfast pricing/payment.
