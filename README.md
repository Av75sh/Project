# 🏫 Campus Companion Website (Interactive Map Project)

## 📌 Project Overview
The **Campus Companion Website** is a digital platform designed to provide 3 type of authorization Admin, User, Guest

students, faculty, and visitors with a seamless experience of navigating and exploring the university campus.  
It includes an **interactive 360° street-view map**, infrastructure complaint management, food court reviews/menus, and event management system — making it a one-stop solution for campus life.  

The goal is to enhance **accessibility, transparency, and convenience** on campus.  

---

## 🚀 Features
Main USP :-
1. Compalian management
2. Food reviews
3. Building 360 view
4. Staff cabin details

  -----

  
1. **Interactive Campus Map**
   - 360° street-view of campus.
   - Locate washrooms, floors, lifts, departments, libraries, gyms, and other facilities.  
   - Scalable and zoomable with images of buildings.

2. **Complaint Management System**
   - File infrastructure complaints (electricity, water, lift issues, etc.).  
   - Complaints tagged with images and location.  
   - Admin dashboard for tracking & resolving complaints.

3. **Food Court & Gym**
   - Food court reviews and ratings.  
   - Gym reviews and equipment details.  
   - Food court daily menus.

4. **User Roles**
   - **Admin**: Manages complaints, events, menus, staff details.  
   - **User**: Students/staff who browse, review, and submit complaints.

5. **Event Management**
   - View upcoming events with location and details.  
   - Event organizers can create/manage events.

6. **Basic Info Hub**
   - Total campus map including:
     - Washrooms, lifts, floors, interconnections.  
     - Shops, canteens, e-rickshaw/bus stand.  
     - Gym (indoor & stadium), library.  
     - Staff room details with faculty info.  

---

## 🏗️ System Design

### High-Level Architecture

      
      ┌───────────────────────────────┐
      │         Frontend (UI)          │
      │  React / Next.js + Tailwind    │
      └───────────────┬───────────────┘
                      │
      ┌───────────────▼───────────────┐
      │        Backend (API)           │
      │  Node.js (Express)             │
      │  Authentication (JWT + Cookie) │
      └───────────────┬───────────────┘
                      │
    ┌─────────────────▼──────────────────┐
    │             Database                │
    │  MongoDB (Users, Complaints, Events,│
    │  Menus, Reviews, Staff Info, Maps)  │
    └─────────────────┬──────────────────┘
                      │
    ┌─────────────────▼──────────────────┐
    │        Media Storage (Images)       │
    │  AWS S3 / Cloudinary / Firebase     │
    └─────────────────┬──────────────────┘
                      │
    ┌─────────────────▼──────────────────┐
    │       Map & Geo Service API         │
    │ Google Maps API / Mapbox / Leaflet  │
    └────────────────────────────────────┘

---

## ⚙️ Tech Stack

### Frontend
- **React.js** (SPA) or **Next.js** (SSR for SEO)  
- **Tailwind CSS** (modern UI styling)  
- **Mapbox / Google Maps API** (interactive map & street view)  

### Backend
- **Node.js + Express.js** (REST API)  
- **JWT Authentication** with **HTTP-only cookies**  
- **Multer** for file/image uploads  

### Database
- **MongoDB** (NoSQL, scalable, document-based)  

### Deployment
- **Frontend**: Vercel / Netlify  
- **Backend**: AWS EC2 / Render / Railway  
- **Database**: MongoDB Atlas  
- **Storage**: AWS S3 / Cloudinary  

### DevOps (Optional)
- **Docker** (containerized deployment)  
- **Nginx** (reverse proxy, load balancing)  
- **GitHub Actions** (CI/CD)  

### Optional Hardware Integration
- QR codes across campus for quick map access.  
- IoT sensors for lift/washroom availability.  
- Kiosk screens at entry gates with interactive maps.  

---

## 🔑 Modules & Flow

### 1. Authentication
- Signup/Login with roles (Admin/User).  
- JWT stored in HTTP-only cookies.  

### 2. Campus Map
- Fetch building/facility info from DB.  
- Display location & images with Map API.  

### 3. Complaints
- User submits complaint with image + location.  
- Admin views, updates status (pending, in-progress, resolved).  

### 4. Food Court & Gym
- Users add reviews & ratings.  
- Admin updates menus.  

### 5. Event Management
- Admin/Event Manager creates events.  
- Users view events with map integration.  

### 6. Staff Directory
- Search faculty by department/room.  
- Show details with map location.  

---

## 📈 Future Enhancements
- AI chatbot for quick navigation queries.  
- AR navigation inside campus buildings.  
- Integration with **IoT sensors** for live crowd/usage tracking.  
- Mobile app version (React Native).  

---

## 🛠️ Setup Instructions

1. Clone the repo:
   ```bash
   git clone https://github.com/your-username/campus-companion.git
   cd campus-companion
