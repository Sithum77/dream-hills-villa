# Dream Hills Villa – Luxury Boutique Villa & Hospitality Web Experience

A minimalist, responsive web platform built with **HTML5**, **CSS3**, and **Vanilla JavaScript** for **Dream Hills Villa**, a private hill-country sanctuary in **Nillambe, Kandy** overlooking the **Hanthana** and **Doluwa** mountain ranges.

Designed around an editorial white-themed aesthetic with emerald and gold accents, the site presents the villa's rooms, self-catering amenities, scenic gallery, verified guest feedback, and a commission-free WhatsApp reservation workflow.

---

## Key Features & UI/UX Highlights

- **Minimalist White Aesthetic & Responsive Design:** Clean editorial typography (`Playfair Display` & `Plus Jakarta Sans`), a sticky glassmorphic navigation bar with a mobile dropdown menu, and curated sections (`Home`, `The Villa`, `Amenities`, `Gallery`, `Guest Reviews`, `Location`).
- **Direct Availability & WhatsApp Booking Engine:** Interactive check-in/check-out date picker, guest count selector (1–5 guests), stay-type selector (`Entire Villa`, `Couple Getaway`, `Group Stay`), and a direct reservation modal that formats stay details into pre-filled WhatsApp inquiries for instant 0%-commission bookings.
- **Interactive Villa & Gallery Showcase:** Visual presentation of 360° mountain vistas, 2 en-suite minimalist bedrooms (1 Double + 1 Single), category-filtered amenities (`All Highlights`, `Rooms & Comfort`, `Kitchen & Dining`, `Views & Location`), a lightbox photo viewer with keyboard navigation, and verified guest testimonials.

---

## Interface Preview

### 1. Hero Section & Quick Availability Bar
Full-screen mountain panorama with the sticky navigation bar, 5.0★ Nillambe sanctuary badge, and quick-check availability bar.

![Hero Section and Quick Availability Bar](screenshots/Screenshot%202026-12-12%20012835.png)

### 2. The Villa & Minimalist Accommodations
Editorial showcase highlighting 360° Hanthana & Doluwa mountain views and 2 minimalist white en-suite bedrooms.

![The Villa Showcase](screenshots/Screenshot%202026-12-12%20012933.png)

### 3. Direct WhatsApp Reservation Modal
Commission-free booking modal capturing guest name, stay dates, guest count (1–5), stay type, and special requests before opening a pre-filled WhatsApp inquiry.

![Direct WhatsApp Reservation Modal](screenshots/Screenshot%202026-12-12%20013111.png)

---

## Project Structure

```text
dream-hills-villa/
├── index.html          # Complete HTML5, CSS3, and Vanilla JS application
├── images/             # Villa photography and panoramic mountain assets
├── screenshots/        # UI preview captures
├── .gitignore
└── README.md
```

---

## Local Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Sithum77/dream-hills-villa.git
   cd dream-hills-villa
   ```

2. **Open in browser:**
   - Double-click `index.html` to open it directly in any modern web browser, **or**
   - Serve via a local static server (for example, using Python):
     ```bash
     python -m http.server 8000
     ```
     Then visit `http://localhost:8000`.
