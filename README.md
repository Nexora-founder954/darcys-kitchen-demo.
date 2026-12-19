# D’Arcy’s Kitchen — image-rich website proposal (V3)

Independent prospecting demo, not an official restaurant website.

## Food photos
Each of the 23 menu cards now has its own image URL sourced from public D’Arcy’s Kitchen listing/photo pages (Talabat, Tripadvisor and a restaurant photo aggregator). The website needs internet access to load those remote images. If a remote image is blocked, a bundled screenshot crop supplied by the user is used as a fallback. Some listing photos are customer-submitted and may not correspond exactly to the named dish; do not represent them as official menu photography. Get written permission from the restaurant and/or rights holders before using photos commercially or on a public production site.

## Menu and prices
Menu items and prices currently displayed are from the menu image supplied in this conversation, not a verified current menu. A separate Talabat listing shows some updated item names/prices; reconcile these with restaurant management before launch.

## Android + GitHub Pages
1. Extract this ZIP.
2. Upload `index.html` and the entire `images` folder into the same GitHub repository root.
3. Commit.
4. Settings → Pages → Deploy from branch → `main` → `/(root)` → Save.

## Prototype limitations
WhatsApp order/reservation links are request demos. The admin dashboard uses localStorage in the current browser only; it is not secured or shared. No live order backend, online payment, or real-time availability is connected.
