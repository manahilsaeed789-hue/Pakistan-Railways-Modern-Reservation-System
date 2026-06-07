# TrailTrack 🚆

A full-stack train ticket booking web application built with ASP.NET Core 8 MVC. TrailTrack allows passengers to search trains, browse available seats on an interactive seat map, book tickets for multiple passengers, and manage their bookings — including cancellations with automatic refund calculation.

## Features

- **Train search** — search by origin, destination, and travel date with real-time seat availability
- **Interactive seat map** — visual seat selection with coach class filter (Economy / Business / First Class)
- **Ticket booking** — per-passenger booking with unique PNR generation (`TT-YYYY-NNNNN`)
- **Booking management** — view booking history, download ticket, cancel with refund
- **Refund policy** — 100% refund if cancelled >24h before departure, 50% within 24h, none after departure
- **Email OTP verification** — 2-step registration with 6-digit OTP sent to email
- **JWT authentication** — stateless auth with role-based access (Passenger / Admin)
- **Admin dashboard** — manage trains, coaches, stations, routes, and schedules

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | ASP.NET Core 8 MVC |
| Database | SQL Server + Entity Framework Core 8 (Code-First) |
| Authentication | ASP.NET Identity + JWT Bearer |
| Frontend | Razor Views, Bootstrap 5, jQuery |
| Email | SMTP via EmailService |

## Architecture

The solution follows **Clean Architecture** with 4 projects:

- `TrailTrack.Core` — domain models, no external dependencies
- `TrailTrack.Infrastructure` — EF Core DbContext, repositories, migrations
- `TrailTrack.Services` — business logic (booking, search, refund, auth, email)
- `TrailTrack.web` — MVC controllers, Razor views, API endpoints

## Getting Started

### Prerequisites
- .NET 8 SDK
- SQL Server (local or remote)
- SMTP credentials for email verification

### Setup

1. Clone the repository
   ```bash
   git clone https://github.com/your-username/TrailTrack.git
   cd TrailTrack
   ```

2. Copy and configure app settings
   ```bash
   cp appsettings.example.json TrailTrack.web/appsettings.json
   ```
   Fill in your SQL Server connection string, JWT secret key, and SMTP credentials.

3. Apply database migrations
   ```bash
   dotnet ef database update --project TrailTrack.Infrastructure --startup-project TrailTrack.web
   ```

4. Run the application
   ```bash
   dotnet run --project TrailTrack.web
   ```

## Authors

- Manahil Saeed
