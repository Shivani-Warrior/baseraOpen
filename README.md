# Basera — Student Accommodation Discovery (Frontend Prototype)

Basera is a React + Vite frontend prototype for discovering student accommodation such as PGs, flats, hostels and independent rooms.

## Run locally

Requirements: Node.js 18+ and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To create a production build:

```bash
npm run build
npm run preview
```

## Included in this enhanced prototype

- **25 sample property listings** across Muradnagar, Modinagar, Raj Nagar, Raj Nagar Extension, Vaishali, Indirapuram and Crossings Republik.
- Search and filters for area/property type, rent, room type, rating, food, Wi-Fi, AC and reviewed listing status.
- Favourites and up-to-four-property comparison, saved in browser `localStorage`.
- **TrueCost calculator:** editable monthly estimates for food, electricity, maintenance, transport and internet, added to rent.
- **Listing review / trust information:** demo verification checklist and clear caveat that reviewed status is not a safety guarantee.
- **Student reviews:** users can submit a rating and review on a property page; these are saved in browser `localStorage` for that browser only.
- **Availability labels:** illustrative statuses only; they are not connected to property owners or real-time inventory.
- **Safety information:** pre-visit checklist, emergency number 112, and property-level sample safety details.
- **Report suspicious listing:** report form saved locally in the browser; it does not notify an admin or moderation team.
- **Student enquiry flow:** Enquire Now opens a student details form; successful submission shows a confirmation overlay and stores the enquiry locally in the browser.
- **Owner access flow:** List Property opens owner registration with contact details and password confirmation; after successful submission, the owner can access the property listing form.
- **Owner property submissions:** listing details are stored locally with a Pending review status; uploaded media is previewed locally only.

## Important project scope note

This is still a **Semester 1 frontend prototype**. Property data, verification labels, availability, initial ratings and safety attributes are sample/demo data and must not be presented as live verified facts. Reviews, favourites and reports are stored only in the current browser using `localStorage`. Student and owner access are frontend-only demo flows, not secure authentication. Passwords are not stored, and profile/enquiry/listing details are stored in browser `localStorage`. There is no backend API, MongoDB database, admin moderation, real-time availability or real owner verification yet. These are suitable Semester 2 extensions using Node.js, Express and MongoDB.

## Main structure

- `src/App.jsx` — pages, routing, state and interactions
- `src/data/properties.js` — 25 sample property records
- `src/style2.css` — responsive styling and glassmorphism UI
- `src/main.jsx` — React entry point


## Role-based login and dashboards (frontend demo)

- Use the **Login** tab to choose Student or Owner and sign in with the email/password used during student enquiry submission or owner registration.
- A signed-in student sees **Your Enquiries**, listing enquiries submitted with that student's email.
- A signed-in owner sees **Your Listings**, listing properties submitted under that owner's email. Each listing has **View Enquiries**, which shows the matching enquiry's student name, email, phone, college and course.
- In this frontend-only prototype, accounts, sessions, enquiries and listings are stored in browser localStorage. Passwords are stored locally for this demonstration and are NOT secure. Do not use real passwords or personal data. Semester 2 should replace this with backend authentication, hashed passwords, database records and server-side authorization.
- The owner enquiry view currently matches enquiries to owner listings by property name. The next backend/database phase should use property IDs and enforce ownership on the server.
