# School Management API

A simple REST API built with Node.js, Express.js, and MySQL to add schools and fetch them by proximity.

## Setup

```bash
git clone https://github.com/OmBilthere/school-management-api.git
cd school-management-api
npm install
```

Create a `.env` file:

```env
MYSQLHOST=your_mysql_host
MYSQLUSER=your_mysql_user
MYSQLPASSWORD=your_mysql_password
MYSQLDATABASE=your_mysql_database
MYSQLPORT=3306
PORT=3000
```

## API Endpoints

### GET /

Health check.

Response:

```json
{
  "success": true,
  "message": "School Management API running successfully"
}
```

## Base URL

https://school-management-api-rkuo.onrender.com

## /api/schools

### POST /api/schools/addSchool

Add a new school.

Request body:

```json
{
  "name": "DPS School",
  "address": "Bhopal",
  "latitude": 23.2599,
  "longitude": 77.4126
}
```

### GET /api/schools/listSchools?latitude=23.2599&longitude=77.4126

Get schools sorted by distance from the given location.

## Notes

- The API uses MySQL.
- Schools are sorted using geographical distance.
- Required fields are validated before insert and fetch.
