# CampusShield

## Overview

**CampusShield** is an emergency campus navigation and response system designed to help students, faculty, and visitors quickly find the right emergency resource and reach it through clear guidance.

In an emergency, campus resources may exist but can be difficult to locate quickly because information is spread across maps, notice boards, offices, and departments. CampusShield brings this information into one platform.

> **Find the right help. Take the safest route. Get there faster.**

CampusShield connects user location, emergency requirements, campus resources, route guidance, emergency contacts, AI assistance, and admin-managed information.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React / React Native or Flutter |
| Backend | Node.js + Express or Python + FastAPI |
| Database | PostgreSQL or Firebase |
| Maps & Location | OpenStreetMap + Leaflet or Mapbox |
| Routing | Graph-based routing / routing engine |
| AI | AI-powered emergency assistant |
| Admin | Web-based management dashboard |

> Exact implementation choices can be finalized according to the working prototype.

## Setup

### 1. Clone

```bash
git clone https://github.com/<your-username>/campusshield.git
cd campusshield
```

### 2. Install dependencies

```bash
npm install
```

For separate frontend and backend folders:

```bash
cd frontend
npm install
cd ../backend
npm install
```

### 3. Environment variables

Create a `.env` file:

```env
PORT=5000
DATABASE_URL=your_database_url
MAP_API_KEY=your_map_api_key
AI_API_KEY=your_ai_api_key
```

Never commit real API keys or secrets.

### 4. Run

```bash
npm run dev
```

## Features

### 🗺️ Interactive Campus Map
Displays campus buildings and emergency resources for quick visual discovery.

### 🚑 Emergency Resource Discovery
Helps users locate medical facilities, security/help desks, emergency exits, and other registered campus resources.

### 📍 Location-Based Guidance
Uses the user's location to identify relevant emergency resources.

### 🤖 AI Emergency Bot
The AI Bot is a quick emergency assistant that:
- Understands the type of help the user needs.
- Identifies the most relevant campus resource.
- Answers quick campus-safety questions.
- Provides clear next-step guidance.
- Directs users toward appropriate resource information.

The AI Bot assists with navigation and resource discovery; it does not replace campus emergency personnel.

### 📞 Emergency Contacts
Provides quick access to important campus emergency contacts.

### 👨‍💼 Admin Dashboard
Authorized campus personnel can update emergency resources, contacts, campus information, and route/resource data.

### 🔄 Centralized Information
Combines campus locations, resources, routes, and contacts in one platform.

## Technical Workflow

```text
USER
  │
  ▼
Current Location + Help Needed
  │
  ▼
CampusShield Interface
  │
  ├──────────────► AI Emergency Bot
  │                    │
  │                    ▼
  │              Understand Need
  │                    │
  │                    ▼
  │              Identify Resource
  │
  ▼
Resource Discovery
  │
  ▼
Campus Resource Database
  │
  ▼
Route / Location Processing
  │
  ▼
Recommended Route
  │
  ▼
User Navigates to Help
```

### Admin update flow

```text
ADMIN → DASHBOARD → DATABASE → APPLICATION → USERS
```

### System architecture

```text
┌─────────────────────────────┐
│        USER LAYER           │
│ Students • Faculty • Guests │
└──────────────┬──────────────┘
               │
┌──────────────▼──────────────┐
│      APPLICATION LAYER      │
│ CampusShield Web / Mobile   │
└──────────────┬──────────────┘
               │
┌──────────────▼──────────────┐
│        CORE SERVICES        │
│ Location • Map • Resource   │
│ Routing • Contacts • AI Bot │
└──────────────┬──────────────┘
               │
┌──────────────▼──────────────┐
│         DATA LAYER          │
│ Campus • Resources • Routes │
│ Contacts • Admin Data       │
└──────────────┬──────────────┘
               │
┌──────────────▼──────────────┐
│        ADMIN LAYER          │
│ Authorized Campus Personnel │
└─────────────────────────────┘
```

## Project Structure

```text
campusshield/
├── frontend/
├── backend/
├── admin/
├── docs/
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## Team

**Neural Nexus**

- Muskan Gupta
- Jeewansh Aggarwal
- Aayaan Rana
- Arnab Banerjee

## Future Scope

- Indoor positioning
- IoT integration
- Emergency alerts
- Smart-campus integration
- Multi-campus deployment
- More advanced AI-assisted emergency support

## License

Add the project's chosen license before publishing the repository.
