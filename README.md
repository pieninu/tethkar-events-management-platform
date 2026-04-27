# Tethkar - Event Management Platform

A full-stack web application for event booking and management. Tethkar connects admins, event organizers, and users in a seamless event discovery and ticketing experience.

## Features

### Admin
- Manage event organizers
- Add and manage cities and categories
- Handle system-wide settings and notifications

### Organizer
- Create and manage events
- Set ticket quantities and pricing
- Assign events to categories and cities

### User
- Browse and discover events
- Book tickets for events
- Like and save favorite events
- View ticket status (active/inactive based on event date)

## Tech Stack

**Frontend**
- React
- Vite
- ESLint

**Backend**
- C# / ASP.NET
- Entity Framework Core
- SQL Server Express

**Architecture**
- Tethkar.DataLayer
- Tethkar.APILayer
- Tethkar.ServicesLayer

## Getting Started

### Prerequisites
- Node.js
- .NET SDK
- SQL Server Express

### Installation

1. Clone the repository
```bash
   git clone https://github.com/pieninu/tethkar-events-management-platform.git
```

2. Install frontend dependencies
```bash
   cd Tethkar-platform
   npm install
```

3. Run the frontend
```bash
   npm run dev
```

4. Set up your `.env` file with the required environment variables before running.

## License

This project is for educational purposes.
