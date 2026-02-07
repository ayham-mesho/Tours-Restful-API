# \# Tours RESTful API

# 

# A comprehensive RESTful API for managing tour packages, built with Node.js, Express, and MongoDB. This project demonstrates backend development fundamentals including CRUD operations, data modeling, aggregation pipelines, and API feature implementation.

# 

# > \*\*Note:\*\* This is a learning project built while studying Node.js and MongoDB fundamentals. It demonstrates my understanding of backend architecture and RESTful API design patterns.

# 

# \## 🔗 Links

# 

# \*\*GitHub:\*\* \[ayham-mesho](https://github.com/ayham-mesho)  

# \*\*Portfolio:\*\* \[ayhammesho.com](https://www.ayhammesho.com)

# 

# \## 📋 Overview

# 

# Tours API is a backend service for managing tour packages with features like filtering, sorting, pagination, and statistical aggregations. The API follows REST principles and implements MongoDB best practices for data modeling and querying.

# 

# \## ✨ Key Features

# 

# \### Core Functionality

# \- \*\*CRUD Operations:\*\* Complete Create, Read, Update, Delete functionality for tours

# \- \*\*Advanced Filtering:\*\* Query tours by price, duration, difficulty, and ratings

# \- \*\*Sorting \& Pagination:\*\* Sort results by multiple fields with paginated responses

# \- \*\*Field Limiting:\*\* Return only requested fields to optimize response size

# \- \*\*Aggregation Pipeline:\*\* Statistical analysis and monthly planning features

# 

# \### API Features

# \- \*\*Top Tours Alias:\*\* Pre-configured route for top 5 cheapest tours

# \- \*\*Tour Statistics:\*\* Aggregate data by difficulty level (avg price, ratings, count)

# \- \*\*Monthly Planning:\*\* Calculate tour availability by month for given year

# \- \*\*Virtual Properties:\*\* Calculate duration in weeks from days

# 

# \### Data Modeling

# \- \*\*Schema Validation:\*\* Mongoose schema with built-in validators

# \- \*\*Custom Validators:\*\* Min/max length, enum restrictions for difficulty levels

# \- \*\*Middleware Hooks:\*\* Pre/post save and query middleware for data manipulation

# \- \*\*Slug Generation:\*\* Automatic URL-friendly slug creation from tour names

# 

# \## 🛠️ Tech Stack

# 

# \*\*Backend Framework:\*\*

# \- Node.js

# \- Express.js

# 

# \*\*Database:\*\*

# \- MongoDB

# \- Mongoose (ODM)

# 

# \*\*Development Tools:\*\*

# \- Nodemon (auto-restart)

# \- Morgan (HTTP request logger)

# \- ESLint + Prettier (code quality)

# \- Dotenv (environment variables)

# 

# \*\*Code Quality:\*\*

# \- Airbnb style guide

# \- ESLint configuration

# \- Prettier formatting

# 

# \## 📁 Project Structure

# 

# ```

# tours-api/

# ├── controllers/

# │   ├── tourController.js    # Tour business logic

# │   └── userController.js    # User operations

# ├── models/

# │   └── tourModels.js        # Mongoose tour schema

# ├── routes/

# │   ├── tourRoutes.js        # Tour API endpoints

# │   └── userRoutes.js        # User API endpoints

# ├── utils/

# │   └── apiFeatures.js       # Reusable API utilities

# ├── dev-data/

# │   └── data/                # Sample data for development

# ├── app.js                   # Express app configuration

# ├── server.js                # Server entry point

# └── package.json

# ```

# 

# \## 🚀 Getting Started

# 

# \### Prerequisites

# 

# \- Node.js (v14 or higher)

# \- MongoDB (local installation or MongoDB Atlas account)

# \- npm or yarn

# 

# \### Installation

# 

# 1\. Clone the repository

# ```bash

# git clone https://github.com/yourusername/tours-api

# cd tours-api

# ```

# 

# 2\. Install dependencies

# ```bash

# npm install

# ```

# 

# 3\. Configure environment variables

# 

# Create a `config.env` file in the root directory:

# 

# ```env

# NODE\_ENV=development

# PORT=3000

# DATABASE=mongodb+srv://<username>:<password>@cluster.mongodb.net/tours?retryWrites=true\&w=majority

# DATABASE\_PASSWORD=your\_password\_here

# ```

# 

# 4\. Import sample data (optional)

# ```bash

# node dev-data/data/import-dev-data.js --import

# ```

# 

# 5\. Start the development server

# ```bash

# npm start

# ```

# 

# The API will be available at `http://localhost:3000`

# 

# \## 📚 API Documentation

# 

# \### Base URL

# ```

# http://localhost:3000/api/v1

# ```

# 

# \### Tours Endpoints

# 

# \#### Get All Tours

# ```http

# GET /api/v1/tours

# ```

# 

# \*\*Query Parameters:\*\*

# \- `page` - Page number (default: 1)

# \- `limit` - Results per page (default: 100)

# \- `sort` - Sort by field(s) (comma-separated)

# \- `fields` - Return specific fields only (comma-separated)

# \- `difficulty` - Filter by difficulty (easy, medium, difficult)

# \- `duration\[gte]` - Filter by duration greater than or equal to

# \- `price\[lte]` - Filter by price less than or equal to

# 

# \*\*Example:\*\*

# ```http

# GET /api/v1/tours?difficulty=easy\&duration\[gte]=5\&sort=-price\&fields=name,duration,price

# ```

# 

# \*\*Response:\*\*

# ```json

# {

# &nbsp; "status": "success",

# &nbsp; "results": 3,

# &nbsp; "data": {

# &nbsp;   "tours": \[

# &nbsp;     {

# &nbsp;       "name": "The Forest Hiker",

# &nbsp;       "duration": 5,

# &nbsp;       "price": 397

# &nbsp;     }

# &nbsp;   ]

# &nbsp; }

# }

# ```

# 

# \#### Get Top 5 Cheapest Tours

# ```http

# GET /api/v1/tours/top-5-cheap

# ```

# 

# Pre-configured alias that returns top 5 tours sorted by rating and price.

# 

# \#### Get Tour by ID

# ```http

# GET /api/v1/tours/:id

# ```

# 

# \*\*Response:\*\*

# ```json

# {

# &nbsp; "status": "success",

# &nbsp; "data": {

# &nbsp;   "tour": {

# &nbsp;     "\_id": "5c88fa8cf4afda39709c2955",

# &nbsp;     "name": "The Forest Hiker",

# &nbsp;     "duration": 5,

# &nbsp;     "maxGroupSize": 25,

# &nbsp;     "difficulty": "easy",

# &nbsp;     "ratingsAverage": 4.7,

# &nbsp;     "price": 397,

# &nbsp;     "summary": "Breathtaking hike through the Canadian Banff National Park"

# &nbsp;   }

# &nbsp; }

# }

# ```

# 

# \#### Create New Tour

# ```http

# POST /api/v1/tours

# Content-Type: application/json

# 

# {

# &nbsp; "name": "Test Tour",

# &nbsp; "duration": 7,

# &nbsp; "maxGroupSize": 15,

# &nbsp; "difficulty": "medium",

# &nbsp; "price": 497,

# &nbsp; "summary": "Amazing tour description",

# &nbsp; "imageCover": "tour-cover.jpg"

# }

# ```

# 

# \#### Update Tour

# ```http

# PATCH /api/v1/tours/:id

# Content-Type: application/json

# 

# {

# &nbsp; "price": 597

# }

# ```

# 

# \#### Delete Tour

# ```http

# DELETE /api/v1/tours/:id

# ```

# 

# \### Statistics Endpoints

# 

# \#### Get Tour Statistics

# ```http

# GET /api/v1/tours/tour-stats

# ```

# 

# Returns aggregated statistics by difficulty level:

# ```json

# {

# &nbsp; "status": "success",

# &nbsp; "data": \[

# &nbsp;   {

# &nbsp;     "\_id": "EASY",

# &nbsp;     "numTours": 5,

# &nbsp;     "numRatings": 345,

# &nbsp;     "avgRatings": 4.7,

# &nbsp;     "avgPrice": 375.5,

# &nbsp;     "minPrice": 297,

# &nbsp;     "maxPrice": 497

# &nbsp;   }

# &nbsp; ]

# }

# ```

# 

# \#### Get Monthly Plan

# ```http

# GET /api/v1/tours/monthly-plan/:year

# ```

# 

# Example: `GET /api/v1/tours/monthly-plan/2024`

# 

# Returns tour count by month for the specified year.

# 

# \## 🎯 API Features Implementation

# 

# \### Filtering

# ```javascript

# // Filter tours by multiple criteria

# GET /api/v1/tours?difficulty=easy\&price\[lte]=500

# ```

# 

# \### Sorting

# ```javascript

# // Sort by multiple fields (- for descending)

# GET /api/v1/tours?sort=-ratingsAverage,price

# ```

# 

# \### Field Limiting

# ```javascript

# // Return only specific fields

# GET /api/v1/tours?fields=name,duration,price,difficulty

# ```

# 

# \### Pagination

# ```javascript

# // Page 2, 10 results per page

# GET /api/v1/tours?page=2\&limit=10

# ```

# 

# \### Advanced Filtering

# ```javascript

# // Greater than, less than, equal comparisons

# GET /api/v1/tours?duration\[gte]=5\&price\[lt]=1000\&ratingsAverage\[gte]=4.5

# ```

# 

# \## 🧩 Key Implementations

# 

# \### APIFeatures Utility Class

# 

# Reusable class for common API operations:

# 

# ```javascript

# class APIFeatures {

# &nbsp; constructor(query, queryString) {

# &nbsp;   this.query = query;

# &nbsp;   this.queryString = queryString;

# &nbsp; }

# 

# &nbsp; filter() { /\* Advanced filtering logic \*/ }

# &nbsp; sort() { /\* Sorting logic \*/ }

# &nbsp; limitFields() { /\* Field projection \*/ }

# &nbsp; paginate() { /\* Pagination logic \*/ }

# }

# ```

# 

# Usage:

# ```javascript

# const features = new APIFeatures(Tour.find(), req.query)

# &nbsp; .filter()

# &nbsp; .sort()

# &nbsp; .limitFields()

# &nbsp; .paginate();

# 

# const tours = await features.query;

# ```

# 

# \### Mongoose Middleware

# 

# \*\*Document Middleware:\*\*

# ```javascript

# // Auto-generate slug before saving

# tourSchema.pre('save', function(next) {

# &nbsp; this.slug = slugify(this.name, { lower: true });

# &nbsp; next();

# });

# ```

# 

# \*\*Query Middleware:\*\*

# ```javascript

# // Filter out secret tours from all queries

# tourSchema.pre(/^find/, function(next) {

# &nbsp; this.find({ secretTour: { $ne: true } });

# &nbsp; next();

# });

# ```

# 

# \*\*Aggregation Middleware:\*\*

# ```javascript

# // Add filtering to aggregation pipeline

# tourSchema.pre('aggregate', function(next) {

# &nbsp; this.pipeline().unshift({ $match: { secretTour: { $ne: true } } });

# &nbsp; next();

# });

# ```

# 

# \### Virtual Properties

# 

# ```javascript

# // Calculate duration in weeks (not stored in DB)

# tourSchema.virtual('durationWeeks').get(function() {

# &nbsp; return (this.duration / 7).toFixed(2);

# });

# ```

# 

# \## 📊 Data Model

# 

# \### Tour Schema

# 

# ```javascript

# {

# &nbsp; name: String (required, unique, 10-40 chars),

# &nbsp; slug: String (auto-generated),

# &nbsp; duration: Number (required),

# &nbsp; maxGroupSize: Number (required),

# &nbsp; difficulty: String (enum: easy, medium, difficult),

# &nbsp; ratingsAverage: Number (1-5, default: 4.5),

# &nbsp; ratingsQuantity: Number (default: 0),

# &nbsp; price: Number (required),

# &nbsp; priceDiscount: Number,

# &nbsp; summary: String (required),

# &nbsp; description: String,

# &nbsp; imageCover: String (required),

# &nbsp; images: \[String],

# &nbsp; createdAt: Date (default: now),

# &nbsp; startDates: \[Date],

# &nbsp; secretTour: Boolean (default: false)

# }

# ```

# 

# \## 🧪 Development Scripts

# 

# ```bash

# \# Start development server with nodemon

# npm start

# 

# \# Start production server

# npm run start:prod

# ```

# 

# \## 🔐 Environment Variables

# 

# Required environment variables in `config.env`:

# 

# ```env

# NODE\_ENV=development

# PORT=3000

# DATABASE=your\_mongodb\_connection\_string

# DATABASE\_PASSWORD=your\_database\_password

# ```

# 

# \## 📝 What I Learned

# 

# Building this API helped me understand:

# 

# \- \*\*RESTful API Design:\*\* Proper endpoint structure and HTTP methods

# \- \*\*MongoDB \& Mongoose:\*\* Schema design, validation, and ODM patterns

# \- \*\*Express.js:\*\* Middleware, routing, and error handling

# \- \*\*Query Optimization:\*\* Filtering, sorting, pagination, and field projection

# \- \*\*Aggregation Framework:\*\* Complex data analysis with MongoDB aggregations

# \- \*\*Code Organization:\*\* MVC pattern and separation of concerns

# \- \*\*Middleware Patterns:\*\* Document, query, and aggregation middleware

# \- \*\*Development Best Practices:\*\* Environment variables, code linting, and formatting

# 

# \## 🔮 Potential Improvements

# 

# If expanded beyond learning scope, this API could include:

# 

# \- \[ ] User authentication with JWT

# \- \[ ] Authorization and role-based access control

# \- \[ ] File upload for tour images

# \- \[ ] Geospatial queries for tour locations

# \- \[ ] Reviews and ratings system

# \- \[ ] Booking functionality

# \- \[ ] Email notifications

# \- \[ ] Payment integration

# \- \[ ] Rate limiting and security headers

# \- \[ ] API documentation with Swagger

# \- \[ ] Unit and integration tests

# \- \[ ] Error logging and monitoring

# 

# \## 👤 Author

# 

# \*\*Ayham Mesho\*\*  

# Front-End Developer specializing in React.js and Next.js

# 

# \- Portfolio: \[ayhammesho.com](https://www.ayhammesho.com)

# \- LinkedIn: \[linkedin.com/in/ayhammesho](https://www.linkedin.com/in/ayhammesho/)

# \- Email: ayham.mesho.dev@gmail.com

# 

# \## 📄 License

# 

# This project is open source and available under the MIT License.

# 

# ---

# 

# \*\*Note:\*\* This is a learning project built to understand Node.js, Express, and MongoDB fundamentals. It demonstrates backend development concepts but is not intended for production use without additional security, testing, and feature implementations.

