# EventBox 🎟️

> **EventBox** is a comprehensive, bilingual (English & Arabic) event booking application designed to seamlessly connect users with event service providers. Whether you're a user planning a special occasion or a vendor offering services, EventBox streamlines the entire process from discovery to booking.

---

## 🌟 Features

### For Users 🧑‍💻
* **Bilingual Support:** Full RTL (Right-to-Left) and LTR (Left-to-Right) support, allowing users to switch between Arabic and English effortlessly.
* **Discover & Search:** Browse through various event categories, discover tailored packages, and search for specific vendors or services.
* **Cart & Checkout:** Add multiple services to your cart and manage your bookings in one place.
* **Booking Management:** Track the status of your bookings (Pending, Approved, Completed) with intuitive status badges and progress trackers.
* **Ratings & Reviews:** Rate vendors and leave feedback after a service is successfully completed.
* **Geolocation Integration:** View vendor locations and map data using integrated geolocation services.

### For Vendors 🏢
* **Vendor Dashboard:** A dedicated interface for vendors to manage their profiles, services, and incoming booking requests.
* **Service Management:** Easily create and edit service forms, upload images via Cloudinary, and set pricing/details.
* **Booking Handling:** Accept or reject bookings and update the status of ongoing events to keep customers informed.

---

## 📸 Screenshots

### 🛍️ Customer App Experience
<p align="center">
  <img src="assets/screenshots/login.png" width="22%" />
  <img src="assets/screenshots/home_en.png" width="22%" />
  <img src="assets/screenshots/home_ar.png" width="22%" />
  <img src="assets/screenshots/categories.png" width="22%" />
</p>
<p align="center">
  <img src="assets/screenshots/vendor_profile.png" width="22%" />
  <img src="assets/screenshots/service_details.png" width="22%" />
  <img src="assets/screenshots/cart_checkout.png" width="22%" />
  <img src="assets/screenshots/user_bookings.png" width="22%" />
</p>

1. **Login & Auth** - Secure access to the platform.
2. **Home (EN)** - Modern UI with full English/LTR support.
3. **Home (AR)** - Full Arabic/RTL support for local users.
4. **Categories** - Browse different event types easily.
5. **Vendor Portfolio** - View vendor details, galleries, and offerings.
6. **Service Details** - Add notes and pick specific event dates.
7. **Checkout Flow** - Cart summary and Apple Pay integration.
8. **User Bookings** - Track order status and leave vendor ratings.

### 🏢 Vendor Dashboard & Management
<p align="center">
  <img src="assets/screenshots/vendor_dashboard.png" width="30%" />
  <img src="assets/screenshots/vendor_form.png" width="30%" />
  <img src="assets/screenshots/vendor_settings.png" width="30%" />
</p>

1. **Incoming Requests** - Dashboard to accept/reject new bookings.
2. **Service Management** - Form to add new packages or services.
3. **Profile Settings** - Vendor configuration and language toggling.

---

## 🛠️ Tech Stack & Architecture

This project was built with a modern, scalable architecture, focusing on clean UI/UX and robust state management.

* **Frontend:** [Flutter](https://flutter.dev/) (Dart)
* **Backend & Database:** [Firebase](https://firebase.google.com/) (Authentication & Cloud Firestore)
* **State Management:** [Riverpod](https://riverpod.dev/) (For predictable, testable, and robust state)
* **Routing:** [GoRouter](https://pub.dev/packages/go_router) (Declarative routing for deep linking and bottom navigation shell)
* **Image Hosting:** Cloudinary
* **Location Services:** Geolocator & Geocoding
* **Local Storage:** SharedPreferences (for persisting locale and theme preferences)

### Code Architecture
The project follows a **Feature-First (Domain-Driven)** directory structure, ensuring scalability and maintainability as the app grows:
```text
lib/
 ├── core/       # Core configurations, networking, and generic services (e.g., Cloudinary)
 ├── data/       # Data layer: Models and Repositories (Firestore integration)
 ├── features/   # Feature modules (auth, bookings, cart, catalog, event, home, profile, search, vendor)
 │    ├── screens/
 │    ├── widgets/
 │    └── providers/
 ├── shared/     # Reusable UI components (buttons, cards, progress bars)
 └── theme/      # App-wide styling, colors, and typography (Tajawal font)
```

---

## 🤝 My Role (Team Project)

This application was built by a **team of two developers**.
* **My Contribution:** I spearheaded the entire **Frontend Development** (UI/UX, Riverpod state management, GoRouter navigation, Bilingual implementation) and integrated approximately **50% of the Firebase backend**.
* **Teammate's Contribution:** Focused on the remaining 50% of the backend architecture, Firestore data modeling, and security rules.

---

## 🚀 Future Roadmap

* Local Saudi Payment Gateway Integration (Moyasar / PayTabs / Tap Payments)
* Push Notifications via Firebase Cloud Messaging (FCM)
* In-app Chat Support between Users and Vendors

---

> **Note:** The source code for this project is currently private. This repository serves as a portfolio piece to showcase the architecture, feature set, and design of the application.
