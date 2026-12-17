# Vertex Ridge End of Year Dinner: digital invitation

Boarding-pass style invitation for the Vertex Ridge Limited End of Year Dinner (Wed 23 December 2026, 4:30 PM, 12 Digya Lane, Airport Residential).

## How it works
- Static single page: `index.html` plus logo, favicon and link-preview image.
- Personal links: add `#firstname-lastname` to the URL to print the guest's name on the ticket.
- Seat reservations are posted to the n8n workflow **VR Dinner: Seat Reservations** (`https://n8n.anksgallery.online/webhook/vr-dinner-rsvp`), which checks each organisation's seat allocation and saves the reservation to the Google Sheet "Vertex Ridge End of Year Dinner - Registrations".
- The webhook only accepts requests from origins listed in the workflow's Seat Reservation node (Allowed Origins). Add any new hosting domain there.

## Deploy
No build step. Serve the folder as-is (GitHub Pages, Netlify, Vercel or any static host).
