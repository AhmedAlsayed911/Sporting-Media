# SportSphere - Sporting Media Social Network

Welcome to **SportSphere**, a full-stack sporting social media platform designed for athletes, coaches, and sports enthusiasts to connect, share achievements, upload sports media, post updates, follow peers, and build interactive athletic profiles.

This repository contains both the **C# .NET Web API** backend and the **Angular** frontend client.

---

## 🏗️ Architecture & Project Structure

The project is structured as a Clean Architecture solution, separating concerns into distinct layers:

```
Sporting/
├── SportSphere/                      # Backend .NET Core Solution
│   ├── SportSphere/                  # Web API / Presentation Layer (Controllers, Middlewares, Program.cs)
│   ├── SportSphere.Application/      # Application Layer (CQRS Commands, Queries, DTOs, AutoMapper, Services)
│   ├── SportSphere.Domain/           # Domain Layer (Core Entities, Enums, Interfaces, Value Objects)
│   └── SportSphere.Infrastructure/   # Infrastructure Layer (DbContext, EF Migrations, External Services)
│
└── SportSphereAngular/               # Frontend Angular Client
    ├── src/
    │   ├── app/
    │   │   ├── core/                 # Singleton services, interceptors, auth guards
    │   │   ├── features/             # Feature modules (Auth, Feed, Profile, Settings, Search)
    │   │   ├── layouts/              # Main layout wrappers (App layout, Auth layout)
    │   │   └── shared/               # Shared components, directives, pipes
    │   └── assets/                   # Static images, styles, and configurations
    └── angular.json                  # Angular CLI configuration
```

---

## 🚀 Key Features

### 1. User & Authentication Management
*   **Secure Authentication**: JWT-based authentication with expiration configuration.
*   **OTP & Verification**: Email-based OTP generation and registration validation using SMTP (Gmail integration).
*   **Profile Customization**: Users can configure general profiles or detailed **Athlete Profiles** (tracking age, height, weight, sports category, etc.).

### 2. Social Connection & Networking
*   **Follow System**: Users can follow and unfollow other sports enthusiasts/athletes to curate their timeline.
*   **User Blocking**: Restrict or block users to maintain a safe community.

### 3. Media & Content Hub
*   **Media Folder Organization**: Create directories and manage photos, videos, and portfolio media.
*   **Feed & Posts**: Create updates, share media, react to posts (Likes), and write comments.
*   **Reporting**: Content moderation system letting users report inappropriate posts or profiles.

### 4. Interactive Feed
*   A responsive frontend home feed showing updates from followed users and popular sporting events/media.

---

## 🛠️ Technology Stack

### Backend
*   **Runtime/Framework**: .NET Core 8
*   **Database ORM**: Entity Framework Core
*   **Database Provider**: Microsoft SQL Server (MSSQL)
*   **Design Patterns**: CQRS (Command Query Responsibility Segregation) with Mediator pattern, Repository pattern.
*   **Utilities**: AutoMapper, RateLimiter (Fixed Window rate limiting), Exception Handling Middleware.
*   **Documentation**: Swagger/OpenAPI.

### Frontend
*   **Framework**: Angular 13.x
*   **Styling**: Vanilla CSS, Flexbox, CSS Grid
*   **State & Services**: RxJS, Reactive Forms, HTTP Interceptors (JWT token injection), Route Guards.
*   **Testing**: Karma & Jasmine.

---

## ⚙️ Setup and Running Guide

### Prerequisites
*   [.NET SDK 8.0+](https://dotnet.microsoft.com/download)
*   [Node.js 16.x or 18.x](https://nodejs.org/) (Angular 13 support)
*   [Angular CLI 13.x](https://angular.io/cli) (installed globally via `npm install -g @angular/cli@13`)

### 1. Running the Backend
1. Navigate to the backend directory:
   ```bash
   cd SportSphere/SportSphere
   ```
2. Configure your connection string in `appsettings.json`. By default, it connects to a hosted SQL database.
3. Run the migrations/database update (if using local DB):
   ```bash
   dotnet ef database update
   ```
4. Start the application:
   ```bash
   dotnet run
   ```
5. The API will launch and Swagger documentation will be accessible at:
   `https://localhost:7212/swagger` (or matching port in your console output).

### 2. Running the Frontend
1. Navigate to the frontend directory:
   ```bash
   cd SportSphereAngular
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm start
   # or
   ng serve
   ```
4. Access the application in your browser at `http://localhost:4200`.

---

## 📝 License
This project is for educational and portfolio demonstration purposes. All rights reserved.
