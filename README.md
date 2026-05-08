# 🏫 School Management API

A powerful RESTful API built using **Node.js**, **Express.js**, and **MySQL** to manage school data efficiently. The system allows users to add schools and retrieve schools sorted by proximity based on geographical coordinates.

---

## ✨ Features

- ✅ Add new schools with location details
- 📍 Retrieve schools sorted by distance from user's location
- 🔒 Input validation for all endpoints
- ⚡ Fast distance calculation using Haversine formula
- 🌐 CORS enabled for cross-origin requests
- 🔌 RESTful API design

---

## 🌍 Live API

**Base URL:** https://school-management-api-rkuo.onrender.com

---

## 🚀 Installation & Setup

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MySQL database
- Git

### 1. Clone the Repository

```bash
git clone <repository-url>
cd school-management-api
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Create `.env` File

Create a `.env` file in the root directory and add your configuration:

```env
PORT=3000
DB_HOST=your_mysql_host
DB_USER=your_mysql_user
DB_PASSWORD=your_mysql_password
DB_NAME=your_database_name
```

### 4. Set Up Database

Create the `schools` table in your MySQL database:

```sql
CREATE TABLE schools (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  address VARCHAR(255) NOT NULL,
  latitude DECIMAL(10, 8) NOT NULL,
  longitude DECIMAL(11, 8) NOT NULL,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 5. Start the Server

**Development mode (with auto-reload):**
```bash
npm run dev
```

**Production mode:**
```bash
npm start
```

The server will run on `http://localhost:3000`

---

## 📚 API Endpoints

### 1. Add School

**Endpoint:** `POST /api/schools/addSchool`

**Description:** Add a new school to the database

**Request Body:**
```json
{
  "name": "DPS School",
  "address": "Bhopal",
  "latitude": 23.2599,
  "longitude": 77.4126
}
```

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| name | String | Yes | Name of the school |
| address | String | Yes | Address of the school |
| latitude | Number | Yes | Latitude coordinate (e.g., 23.2599) |
| longitude | Number | Yes | Longitude coordinate (e.g., 77.4126) |

**Success Response (201):**
```json
{
  "success": true,
  "message": "School added successfully"
}
```

**Error Response (400):**
```json
{
  "success": false,
  "message": "All fields are required"
}
```

---

### 2. List Schools by Proximity

**Endpoint:** `GET /api/schools/listSchools`

**Description:** Retrieve all schools sorted by distance from user's location

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| latitude | Number | Yes | User's latitude coordinate |
| longitude | Number | Yes | User's longitude coordinate |

**Request Example:**
```
GET /api/schools/listSchools?latitude=23.2599&longitude=77.4126
```

**Success Response (200):**
```json
{
  "success": true,
  "schools": [
    {
      "id": 1,
      "name": "DPS School",
      "address": "Bhopal",
      "latitude": 23.2599,
      "longitude": 77.4126,
      "distance": 0,
      "createdAt": "2026-05-08T10:30:00.000Z"
    },
    {
      "id": 2,
      "name": "St. Xavier's School",
      "address": "Indore",
      "latitude": 22.7196,
      "longitude": 75.8577,
      "distance": 125.45,
      "createdAt": "2026-05-08T11:15:00.000Z"
    }
  ]
}
```

**Error Response (400):**
```json
{
  "success": false,
  "message": "Latitude and longitude are required"
}
```

---

## 💻 Technology Stack

| Technology | Version | Purpose |
|-----------|---------|---------|
| Node.js | Latest | Runtime environment |
| Express.js | ^5.2.1 | Web framework |
| MySQL2 | ^3.20.0 | Database driver |
| CORS | ^2.8.5 | Cross-origin requests |
| dotenv | ^17.4.1 | Environment variables |
| Nodemon | ^3.1.14 | Development auto-reload |

---

## 📁 Project Structure

```
school-management-api/
├── app.js                 # Main application entry point
├── package.json          # Project dependencies and scripts
├── .env                  # Environment variables
├── README.md            # Project documentation
├── configs/
│   └── db.js            # Database connection configuration
├── controllers/
│   └── schoolController.js   # Business logic for school endpoints
├── routes/
│   └── schoolRoutes.js      # API route definitions
└── utils/
    └── distance.js          # Haversine distance calculation utility
```

---

## 🧮 Distance Calculation

The API uses the **Haversine formula** to calculate the distance between two geographical points. This provides accurate distance calculations on Earth's surface.

**Formula:**
```
d = 2 * R * asin(sqrt(sin²((lat2-lat1)/2) + cos(lat1) * cos(lat2) * sin²((lon2-lon1)/2)))
```

Where `R` is Earth's radius (6371 km)

---

## 📝 Usage Examples

### Example 1: Add a School Using cURL

```bash
curl -X POST https://school-management-api-rkuo.onrender.com/api/schools/addSchool \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Delhi Public School",
    "address": "New Delhi",
    "latitude": 28.6139,
    "longitude": 77.2090
  }'
```

### Example 2: Find Schools Near a Location

```bash
curl -X GET "https://school-management-api-rkuo.onrender.com/api/schools/listSchools?latitude=28.6139&longitude=77.2090"
```

### Example 3: Using JavaScript/Axios

```javascript
import axios from 'axios';

const baseURL = 'https://school-management-api-rkuo.onrender.com/api/schools';

// Add a school
const addSchool = async () => {
  try {
    const response = await axios.post(`${baseURL}/addSchool`, {
      name: "Ryan International School",
      address: "Mumbai",
      latitude: 19.0760,
      longitude: 72.8777
    });
    console.log(response.data);
  } catch (error) {
    console.error('Error:', error.response.data);
  }
};

// Get schools by proximity
const getNearbySchools = async () => {
  try {
    const response = await axios.get(`${baseURL}/listSchools`, {
      params: {
        latitude: 19.0760,
        longitude: 72.8777
      }
    });
    console.log(response.data.schools);
  } catch (error) {
    console.error('Error:', error.response.data);
  }
};
```

---

## 🔍 Health Check

**Endpoint:** `GET /`

**Response:**
```json
{
  "success": true,
  "message": "School Management API running successfully"
}
```

---

## 🐛 Error Handling

The API implements comprehensive error handling with appropriate HTTP status codes:

| Status Code | Meaning |
|-----------|---------|
| 200 | ✅ Request successful |
| 201 | ✅ Resource created successfully |
| 400 | ❌ Bad request / Missing required fields |
| 500 | ❌ Internal server error |

---

## 🚀 Deployment

The API is deployed on **Render.com** and is live at:
```
https://school-management-api-rkuo.onrender.com
```

### Deploy Your Own Version:

1. Push your code to GitHub
2. Create a Render account
3. Connect your GitHub repository
4. Set environment variables in Render dashboard
5. Deploy!

---

## 📋 Environment Variables Reference

```env
# Server Configuration
PORT=3000                    # Server port (default: 3000)

# Database Configuration
DB_HOST=localhost           # MySQL host
DB_USER=root               # MySQL username
DB_PASSWORD=password       # MySQL password
DB_NAME=school_management  # Database name
```

---

**Happy coding! 🎉**