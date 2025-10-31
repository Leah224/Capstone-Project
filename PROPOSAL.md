# 🌌 Project Proposal: Solar System Explorer

## Stack
**Front-End:** React (with Vite), HTML, CSS, JavaScript  
**Back-End:** Node.js and Express  
**Database:** MongoDB (for storing user accounts, favorites, and cached planet data)  
**API/Data Sources:** NASA Open APIs (e.g., Solar System OpenData, Astronomy Picture of the Day)

---

## Focus
This project is an **evenly balanced full-stack application**.  
- **Front-End:** Clean UI, interactive planet cards, and responsive layout.  
- **Back-End:** API integration, user authentication, and database handling.

---

## Type
A **responsive web application** accessible on both desktop and mobile browsers.

---

## Goal
Create an **interactive educational app** that lets users explore the solar system.  
Users will be able to:
- Browse planets and moons  
- View NASA imagery and planetary facts  
- Save favorite planets  
- Learn about celestial bodies in an engaging way

---

## Users
**Target demographic:**
- Students and educators in science/astronomy  
- Space enthusiasts  
- Casual users interested in learning about planets  

---

## Data
The app will use **NASA Open APIs** for:
- Planetary facts (mass, radius, orbit, atmosphere, etc.)  
- High-quality images  
- Optional fun facts or historical info  

A **local JSON dataset** or custom API may be used for caching data and offline access.

---

## Database Schema

```js
// users collection
{
  _id: ObjectId,
  username: String,
  email: String,
  passwordHash: String,
  createdAt: Date
}

// planets collection
{
  _id: ObjectId,
  name: String,
  description: String,
  distanceFromSun: Number,
  radius: Number,
  gravity: Number,
  imageUrl: String
}

// favorites collection
{
  _id: ObjectId,
  userId: ObjectId,   // references users._id
  planetId: ObjectId, // references planets._id
  savedAt: Date
}

``` 

|**Task Name**                 | **Description**                                        | **Example**                           |
| ----------------------------- | ------------------------------------------------------ | ------------------------------------- |
| **Design Database Schema**    | Define `users`, `planets`, and `favorites` models.     | See schema above.                     |
| **Source Your Data**          | Fetch from NASA API or use local JSON dataset.         | Example: Mars facts and images.       |
| **User Flows**                | Map navigation from Home → Planet Details → Favorites. | Wireframes or flowcharts.             |
| **Set up Backend & Database** | Build Express routes and connect MongoDB.              | `/api/planets`, `/api/users`          |
| **Set up Frontend**           | Create React components for UI.                        | `PlanetCard.jsx`, `PlanetDetails.jsx` |
| **User Authentication**       | Implement login/signup with JWT or sessions.           | Store tokens in localStorage          |


| **Label Type**    | **Description**               | **Example**                                    |
| ----------------- | ----------------------------- | ---------------------------------------------- |
| **Difficulty**    | Estimate task complexity.     | Frontend design = Easy, API integration = Hard |
| **Type**          | Categorize task type.         | Frontend, Backend, Fullstack                   |
| **Stretch Goals** | Optional features beyond MVP. | 3D planets, comparison tool, dark mode         |

### Functionality
-Home page with solar system overview
-Planet detail pages with facts and images
-User login/sign-up
-Ability to save favorite planets
-Mobile-friendly design


### Stretch Features
-3D rotating solar system (Three.js or CSS animation)
-Planet comparison feature
-“Daily Space Fact” widget from NASA’s APOD API
-Light/dark mode toggle