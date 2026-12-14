
# 🎬 CouchingTV – Multi-Profile Video Streaming Platform

> Fully responsive streaming web app featuring a real account and **multi-profile system (up to 5 profiles per account)**,
> integrated **YouTube API video search**, and a profile-specific **"My List" watchlist**.
> Built with **Next.js, TypeScript, and Firebase**.

🔗 **Live Demo:** [https://couchingtv.vercel.app](https://couchingtv.vercel.app)  

![CouchingTV Preview](./Example.jpeg)


---

## ✨ Key Features

* [x] **Account System & Multi-Profile Management:** Registration and login powered by Firebase. Each main account can create and manage up to **5 individual user profiles**—each with its own name, custom avatar selection, and separate watchlist.
* [x] **YouTube API Search & Playback:** Search for videos and fetch content dynamically via the **YouTube Data API v3**, including direct in-app playback.
* [x] **Profile-Specific "My List":** Add or remove discovered videos to/from each profile's personal watchlist, persistently stored in Firebase.
* [x] **Fully Responsive Design:** Optimized layout and navigation across desktop, tablet, and mobile devices.

---

## 🛠️ Tech Stack & Architecture

* **Framework & Language:** Next.js, React, TypeScript, HTML5 / CSS3
* **Backend & Database:** Firebase (Authentication & Cloud Database for accounts, sub-profiles, and watchlists)
* **External API:** YouTube Data API v3 (Video search & streaming integration)
* **Hosting & Deployment:** Vercel

### Architecture Overview
* **Full-Stack Structure with Next.js:** Combines frontend UI with server-side and API functionality within Next.js.
* **Hierarchical Data Model in Firebase:** Clean separation between authenticated main accounts (`User`) and up to five sub-profiles (`Profiles`), each persisting its own *"My List"*.
* **API Integration:** Asynchronous search queries against the **YouTube Data API v3** with dynamic result rendering.

---

## 💻 Local Installation

1. Clone the repository:
   git clone [https://github.com/Dumary75/couchingtv.git](https://github.com/Dumary75/couchingtv.git)
