# SEEMANCHAL MART (starter demo)

## Run
Open `index.html` in a browser. For PWA install/offline support, serve this folder over HTTPS or localhost.

## Included
- Responsive shopping storefront
- Category filters and product search
- Sample products
- Cart saved in browser localStorage
- Basic PWA manifest and service worker

## Important limitations
This is a front-end demo, not a live store. It has no admin database, seller accounts, inventory sync, shipping, real checkout, payment gateway, authentication, or order tracking. Do not collect customer payment or personal information with this demo.

## Free next steps
1. Add your real product catalogue and product photos.
2. Add a secure backend/database and admin login.
3. Integrate a payment provider after eligibility and compliance checks.
4. Publish the PWA on a free HTTPS host. Android users can install it from the browser.
5. A Play Store release may have a developer registration fee.

## Location feature (prototype)
- "Use my location" asks the customer for browser location permission.
- Customer can also save a 6-digit PIN code.
- Coordinates/PIN are saved only in that browser's localStorage in this demo.
- Real nearby-product sorting and delivery estimates require registered seller addresses, product inventory, serviceable PIN codes, and a backend. The demo does not yet claim actual nearby availability.
- Browser geolocation generally requires HTTPS and explicit user permission.

## Admin Dashboard (local demo)
Open `admin.html` in the same browser as `index.html`. Add, edit, and delete products. The storefront reads the same browser localStorage key, so product changes appear in the storefront in that browser. This is not a secure production admin system and does not sync between different phones or customers.

## Nearby Shops page (local demo)
Open `nearby.html` in the same browser/device where Seller Centre shops were saved. It can filter by exact PIN code or calculate distance from saved seller coordinates. It does not discover shops from other devices or the internet; a shared backend is required for live customer-facing nearby search.
