# KAI PRAKARA — React Jewellery Website

A premium multi-page React + Vite frontend using the supplied KAI PRAKARA product and campaign photography. Repeated exact image files are deduplicated; the site uses the supplied brand images rather than generated stock product photos.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Pages
- Home
- Shop all and category collection pages
- Product details
- Our Story
- 925 Silver guide
- Wishlist
- Cart
- Demo checkout
- Contact
- FAQ, Shipping, Returns, Privacy and Terms

## Notes before production
- Cart and wishlist use browser localStorage.
- Product names, prices and descriptions are demo content and should be replaced with approved catalogue information.
- Checkout is a frontend demonstration only. No payment is collected and no order is created.
- Contact and newsletter forms need a backend/email service.
- Add real shipping, return, warranty and certification details only after client confirmation.
- The brand logo wordmark is rendered as editable text (काई / PRAKARA); replace with the approved transparent logo asset if the client supplies one.
