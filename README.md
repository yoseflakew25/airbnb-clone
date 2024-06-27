# Full Stack Airbnb Clone

Welcome to the Full Stack Airbnb Clone project! This project is a comprehensive, full-stack web application inspired by Airbnb. It demonstrates the use of modern web development technologies and follows best practices for building scalable and maintainable applications.

## Table of Contents
- [Introduction](#introduction)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Introduction

In this project, we will build a full-stack Airbnb clone with a focus on utilizing the Next.js 13 App Router. The project leverages various modern technologies to create a feature-rich, responsive, and robust application.

## Features

- User Authentication (Sign Up, Login, Logout)
- Property Listings
- Property Reservations
- User Profiles
- Responsive Design
- Integration with MongoDB for data storage
- Server-side rendering with Next.js

## Technologies Used

- **Next.js 13**
- **React.js**
- **Tailwind CSS**
- **MongoDB**
- **Prisma ORM**
- **NextAuth.js** for authentication

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

Ensure you have the following installed:

- Node.js (v14.x or later)
- npm or yarn
- MongoDB

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yoseflakew25/airbnb-clone.git
   cd airbnb-clone
   ```
2. ** Install dependencies:**
  

   ```bash
Copy code
npm install
# or
yarn install
Set up environment variables:

Create a .env file in the root directory and add your MongoDB connection string and any other necessary environment variables:

env
Copy code
DATABASE_URL=mongodb+srv://<username>:<password>@cluster0.mongodb.net/<dbname>?retryWrites=true&w=majority
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your_secret
Run the development server:

bash
Copy code
npm run dev
# or
yarn dev
Open http://localhost:3000 with your browser to see the result.

Usage
Register and log in to the platform.
Explore property listings and view detailed information about each property.
Make reservations for properties.
Manage your profile and view your reservations.
Contributing
Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are greatly appreciated.

Fork the Project
Create your Feature Branch (git checkout -b feature/AmazingFeature)
Commit your Changes (git commit -m 'Add some AmazingFeature')
Push to the Branch (git push origin feature/AmazingFeature)
Open a Pull Request
License
Distributed under the MIT License. See LICENSE for more information.

Acknowledgements
Code With Antonio
Next.js
React.js
Tailwind CSS
MongoDB
Prisma
NextAuth.js
