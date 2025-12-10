# ⚽ Football Places Booking System

<div align="center">

![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5.3-green?style=for-the-badge&logo=spring)
![Angular](https://img.shields.io/badge/Angular-20.0.0-red?style=for-the-badge&logo=angular)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-blue?style=for-the-badge&logo=postgresql)
![Docker](https://img.shields.io/badge/Docker-blue?style=for-the-badge&logo=docker)

A comprehensive full-stack web application for managing football field bookings, team management, and match organization.

</div>

---

## 📋 Table of Contents

- [🎯 Overview](#🎯-overview)
- [✨ Features](#✨-features)
- [🏗️ Architecture](#🏗️-architecture)
- [🛠️ Technology Stack](#🛠️-technology-stack)
- [📁 Project Structure](#📁-project-structure)
- [⚡ Quick Start](#⚡-quick-start)
- [🐳 Docker Deployment](#🐳-docker-deployment)
- [📷 Screenshots](#📷-screenshots)
- [🤝 Contributing](#🤝-contributing)
- [📄 License](#📄-license)

---

## 🎯 Overview

The **Football Places Booking System** is a modern, full-stack web application designed to streamline the process of booking football fields and managing teams. The system provides an intuitive interface for users to browse and book available football fields, create and manage teams, organize matches, and receive real-time notifications.

### Key Capabilities
- 🏟️ **Field Management**: Comprehensive football venue management system
- 👥 **Team Organization**: Create and manage teams with member hierarchies
- 📅 **Match Booking**: Schedule and coordinate football matches
- 🔐 **Secure Authentication**: JWT-based security with role-based access control
- 📧 **Email Notifications**: Automated email system for invitations and updates
- 📱 **Responsive Design**: Modern Angular interface with Material Design

---

## ✨ Features

### 🔐 User Management
- **Multi-role Authentication** (Admin, Manager, Player)
- **JWT Token-based Security**
- **User Profile Management**
- **Registration & Login System**

### 🏟️ Place Management
- **Browse Football Fields** with detailed information
- **Real-time Availability Checking**
- **Multiple Field Types** (5-a-side, 7-a-side, 11-a-side)
- **Admin CRUD Operations** for field management

### 👥 Team Management
- **Create and Manage Teams**
- **Team Member Invitations**
- **Role-based Team Access**
- **Team Statistics & History**

### 📅 Booking System
- **Interactive Calendar Interface**
- **Real-time Booking Validation**
- **Booking History & Management**
- **Automated Email Confirmations**

### 🔔 Notifications
- **Real-time Notifications**
- **Email Integration**
- **Booking Reminders**
- **Team Activity Updates**

### 📊 Admin Dashboard
- **User Management**
- **System Analytics**
- **Booking Overview**
- **Field Utilization Reports**

---

## 🏗️ Architecture

The system follows a modern **microservices architecture** with clear separation between frontend and backend:

```
┌─────────────────┐    HTTP/REST API    ┌──────────────────┐
│   Angular 20    │◄──────────────────►│  Spring Boot 3   │
│   Frontend      │                     │     Backend      │
│                 │                     │                  │
│ • Material UI   │                     │ • REST API       │
│ • TypeScript    │                     │ • JWT Security   │
│ • Reactive      │                     │ • JPA/Hibernate  │
└─────────────────┘                     └──────────────────┘
                                                   │
                                                   ▼
                                        ┌──────────────────┐
                                        │   PostgreSQL     │
                                        │    Database      │
                                        └──────────────────┘
```

---

## 🛠️ Technology Stack

### Frontend
- **Angular 20** - Modern web framework
- **TypeScript** - Type-safe development
- **Angular Material** - UI component library
- **RxJS** - Reactive programming
- **SCSS** - Advanced styling

### Backend
- **Java 21** - Latest LTS Java version
- **Spring Boot 3.5.3** - Enterprise framework
- **Spring Security** - Authentication & authorization
- **Spring Data JPA** - Database abstraction
- **JWT** - Stateless authentication
- **JavaMail** - Email functionality

### Database
- **PostgreSQL** - Robust relational database
- **Liquibase** - Database versioning

### DevOps
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration
- **Maven** - Build automation

---

## 📁 Project Structure

```
football-places-booking-system/
├── 📁 Backend/              # Spring Boot REST API
│   ├── 📁 src/
│   │   ├── 📁 main/java/
│   │   └── 📁 resources/
│   ├── 📄 pom.xml
│   ├── 📄 Dockerfile
│   └── 📄 README.md
├── 📁 Frontend/             # Angular Web Application
│   ├── 📁 src/
│   │   ├── 📁 app/
│   │   └── 📁 public/
│   ├── 📄 package.json
│   ├── 📄 Dockerfile
│   └── 📄 README.md
├── 📁 Database/             # Database schemas & ERD
├── 📁 screenshots/          # Application screenshots
└── 📄 README.md            # This file
```

For detailed information about each component:
- **Backend**: See [Backend/README.md](./Backend/README.md) , [Backend/Repo](https://github.com/Omar-Saad-ELGharbawy/Football-Places-Booking-System-Backend)
- **Frontend**: See [Frontend/README.md](./Frontend/README.md), [Frontend/Repo](https://github.com/Omar-Saad-ELGharbawy/Football-Places-Booking-System-Frontend)

---

## ⚡ Quick Start

### Prerequisites
- **Docker & Docker Compose** (Recommended)
- OR **Java 21 + Node.js 18+ + PostgreSQL** (Local development)
- **Git** for cloning the repository

### Option 1: Docker Compose (Recommended)

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd football-places-booking-system
   ```

2. **Start all services**
   ```bash
   # Build and start all services (database, backend, frontend)
   docker-compose up --build -d
   ```

3. **Access the application**
   - Frontend: http://localhost:4200
   - Backend API: http://localhost:8080
   - Database: localhost:5432

4. **View logs** (optional)
   ```bash
   docker-compose logs -f
   ```

### Option 2: Local Development

1. **Setup Database**
   - Install PostgreSQL
   - Create database `footballPlayer`
   - Update connection details in `Backend/src/main/resources/application.yml`

2. **Setup Backend**
   ```bash
   cd Backend
   # Copy application template (first time only)
   cp src/main/resources/application-template.yml src/main/resources/application.yml
   # Update database credentials in application.yml
   ./mvnw spring-boot:run
   ```

3. **Setup Frontend** (New terminal)
   ```bash
   cd Frontend
   npm install
   npm start
   ```

4. **Access the application**
   - Frontend: http://localhost:4200
   - Backend API: http://localhost:8080

5. **First Time Setup**
   - Register a new user account
   - User roles: `USER` (default) and `ADMIN`
   - Admin features: User management, place management, system oversight
   - User features: Team creation, booking management, match participation

For detailed setup instructions, refer to individual README files.

---

## 🐳 Docker Deployment

The project includes Docker configurations for easy deployment:

### Full Stack Deployment
```bash
# Build and start all services
docker-compose up --build -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

### Individual Service Deployment
```bash
# Backend only
cd Backend
docker build -t football-backend .
docker run -p 8080:8080 football-backend

# Frontend only
cd Frontend
docker build -t football-frontend .
docker run -p 4200:4200 football-frontend
```

---

## 📷 Screenshots

<div align="center">

### 🏠 Home Page
![Home Page](screenshots/home-page.png)

### 🔐 Authentication
![Login](screenshots/login.png)
![Register](screenshots/register.png)

### 📊 Admin Dashboard
![Admin Dashboard](screenshots/admin-dashboard.png)
![User Management](screenshots/admin-users.png)

### 👥 Team Management
![My Teams](screenshots/my-teams.png)
![Manage Team](screenshots/manage-team.png)

### 📅 Booking System
![New Booking](screenshots/new-booking.png)
![Manage Bookings](screenshots/manage-bookings.png)
![My Bookings](screenshots/my-bookings.png)

### 🏟️ Places & Calendar
![Places](screenshots/places.png)
![Calendar](screenshots/calender.png)

### 🔔 Notifications
![Notifications](screenshots/notifications.png)

### 🎮 Player Dashboard
![Player Dashboard](screenshots/player-dashboard.png)

</div>

---

## 🔧 Troubleshooting

### Common Issues

#### Docker Issues
```bash
# If containers fail to start, check logs
docker-compose logs backend
docker-compose logs frontend
docker-compose logs postgres

# Rebuild containers if needed
docker-compose down
docker-compose up --build -d
```

#### Backend Issues
- **Database Connection**: Ensure PostgreSQL is running and credentials are correct
- **Port Conflicts**: Make sure port 8080 is available
- **Java Version**: Ensure Java 21 is installed and configured

#### Frontend Issues
- **Node Version**: Ensure Node.js 18+ is installed
- **Port Conflicts**: Make sure port 4200 is available
- **API Connection**: Verify backend is running and accessible

#### Application Configuration
- **Backend**: Copy `application-template.yml` to `application.yml` and update settings
- **Frontend**: Update `proxy.conf.json` if backend URL changes
- **Database**: Ensure database `footballPlayer` exists with correct credentials

### Performance Tips
- Use Docker Compose for consistent development environment
- Enable Docker BuildKit for faster builds: `export DOCKER_BUILDKIT=1`
- Configure adequate memory for Docker (minimum 4GB recommended)

---

## 🤝 Contributing

We welcome contributions to the Football Places Booking System! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Commit your changes**
   ```bash
   git commit -m "Add your feature description"
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/your-feature-name
   ```
5. **Open a Pull Request**

### Development Guidelines
- Follow the existing code style
- Write meaningful commit messages
- Add tests for new features
- Update documentation as needed

---

## 📄 License

This project is licensed under the MIT License - see the individual component README files for more details.

---

## 📞 Support

For questions or support, please:
- Check the individual component README files
- Open an issue on GitHub
- Contact the development team

---

<div align="center">

**Built with ❤️ by the Football Booking System Team**

</div>