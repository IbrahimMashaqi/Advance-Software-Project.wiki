# Advance-Software-Project

## Project Overview

HopeConnect is a backend API that makes it easier for people to give money, sponsor, and help orphaned children in Gaza after the war. The platform links donors, sponsors, and volunteers with orphanages and kids who need help. It makes sure that resources are managed in a way that is open, safe, and efficient.

## Technical Architecture

Node.js is used to build the project, and Express.js is used for the back end. MySQL is used to manage the database. The following components make up the architecture, which is based on the RESTful API design pattern:

- **Routes**
- **Controllers**
- **Database Management**
- **Middleware**
- **Environment Configuration**

## Core Features & Relations

1. Orphans' Profiles and Sponsorships
   - Maintaining orphan profiles with basic data - Sponsorship opportunities for orphans - Real-time updates on children's progress

2. **System for Managing Donations**
   - Support for different kinds of donations, like money, clothes, food, and school supplies. - Different types of donations, like the General Fund, Education Support, and Medical Aid.
   - Keeping track of donations and giving updates

3. **Matching Volunteers and Services**—Registering volunteers and offering services
   - Posting requests for specific help at an orphanage
   - A system that matches volunteers with opportunities

4. **Trust and Openness** 
   - A donor dashboard to keep track of how the money is being used - Verified orphanages and NGOs
   - System for reviews and ratings

5. **Emergency Support System**
   - donations to urgent relief campaigns and email alerts for urgent situations

6. **Distribution of Resources and Logistics**
   - Tracking deliveries and donations in real time - Coordinating pickups and deliveries

7. **Sustainability & Revenue Model** 
   - Transaction fees for running expenses
   Collaborations with humanitarian and non-governmental organisations

## Project Structure

```
Advance-Software-Project/
├── app.js                  
├── controllers/            
├── database_managment/     
├── middleware/             
├── routes/                 
├── .env                    
├── package.json            
└── package-lock.json       
```

## Technology Used

- **Backend Framework**: Node.js with Express.js
- **Database**: MySQL (mandatory as per project requirements)
- **Authentication**: JWT (JSON Web Tokens)
- **API Testing**: Postman

## Dependencies

The project relies on the following npm packages:

- **Core Dependencies**:
  - `express`: Node.js web framework
  - `mysql2`: Node.js MySQL client
  - `bcryptjs`: Password hashing library
  - `jsonwebtoken`: JSON Web Token Implementation
  - `dotenv`: Environment variable loading module
  - `cors`: CORS-enabling middleware
  - `helmet`: Sets different HTTP headers to help secure Express apps.
  - `nodemailer`: Email sending module

## Configuring the Database

1. Make a MySQL database called "hopeconnect": 
```
sql CREATE DATABASE hopeconnect;
```

2. The application will use the credentials in the `.env` file to connect to the database automatically.

3. The database management files in the `database_managment` directory of the application are used to manage the database schema.
## Error Handling

Consistent error handling is implemented by the API using the proper HTTP status codes:

- `200`: Success
- `201`: Resource created
- `400`: Bad request (client error)
- `401`: Unauthorized (missing or invalid token)
- `403`: Forbidden (insufficient permissions)
- `404`: Resource not found
- `409`: Conflict (e.g., duplicate resource)
- `500`: Internal server error

## Security Implementation

1. **Authentication**: access and refresh tokens combined with JWT-based authentication
2. **Authorization**: Access control based on roles (Admin, Volunteer, Donor, etc.)
3. **HTTP Security Headers**: Using Helmet middleware, passwords are hashed using bcryptjs.


## Conclusion

A strong backend for matching volunteers, sponsors, and donors with orphanages and underprivileged kids is offered by the HopeConnect API. A safe and effective platform for handling donations, sponsorships, and support services is guaranteed by the RESTful architecture, JWT authentication, and thorough error handling.
