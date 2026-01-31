# Clinic Booking & Management System

## نظام حجز وإدارة العيادات

### Project Overview

A comprehensive clinic booking and management system for the Surgery Department, built with Blazor Server and designed to digitize the appointment booking process, reduce waiting times, and optimize doctor schedule utilization.

### Key Features

- 📅 **Online Booking System**: Patients can book appointments online with multiple payment options
- 💳 **Multiple Payment Methods**: Cash, Credit/Debit Card, Digital Wallets, InstaPay, Insurance, and Deferred Payment
- 👨‍⚕️ **Doctor Management**: Schedule management, leave requests, and booking overview
- 🏥 **Reception Dashboard**: Walk-in bookings, queue management, and insurance approvals
- 📊 **Reporting & Analytics**: Comprehensive reports for operational and financial insights
- 🔐 **Security**: Role-based access control, data encryption, and audit logging

### Technology Stack

- **Frontend**: Blazor Server (.NET 8.0)
- **UI Framework**: MudBlazor
- **Backend**: ASP.NET Core Web API
- **Database**: SQL Server
- **Authentication**: JWT + ASP.NET Identity
- **Payment Integration**: Multiple payment gateways
- **Validation**: FluentValidation
- **Logging**: Serilog

### Project Structure

```
ClinicBookingSystem/
├── ClinicBookingSystem.Web/          # Blazor Server Frontend
├── ClinicBookingSystem.API/          # Web API Backend (to be created)
├── ClinicBookingSystem.Core/         # Domain Models & Interfaces (to be created)
├── ClinicBookingSystem.Infrastructure/ # Data Access & External Services (to be created)
└── ClinicBookingSystem.Shared/       # Shared DTOs & Constants (to be created)
```

### User Roles

1. **Patient**: Book, modify, cancel appointments, make payments
2. **Doctor**: View schedule, manage bookings, add medical notes, request leave
3. **Receptionist**: Create walk-in bookings, process payments, approve insurance, manage queue
4. **Admin**: Full system access, user management, reports, system configuration

### Business Model

- Revenue-sharing partnership: **15% commission** on bookings
- Hospital covers operational costs (hosting, payment gateway fees, notifications)
- Developer retains IP ownership of codebase

### Getting Started

#### Prerequisites

- .NET 8.0 SDK or later
- SQL Server 2019 or later
- Visual Studio 2022 or VS Code

#### Installation

1. Clone the repository

```bash
git clone <repository-url>
cd ClinicBookingSystem
```

2. Restore dependencies

```bash
dotnet restore
```

3. Update database connection string in `appsettings.json`

4. Run database migrations (to be added)

```bash
dotnet ef database update
```

5. Run the application

```bash
cd ClinicBookingSystem.Web
dotnet run
```

6. Navigate to `https://localhost:5001`

### Development Timeline

- **Weeks 1-2**: Demo Development (Proof of Concept)
- **Weeks 3-6**: MVP Development
  - Week 3: Foundation & Authentication
  - Week 4: Payment & Financial Module
  - Week 5: Booking Management & Rules
  - Week 6: Polish, Testing & Launch
- **Week 7**: Soft Launch (2-3 doctors)
- **Week 8**: Full Launch (10 doctors)

### Success Metrics

- **Operational**: 80%+ bookings through the system within 3 months
- **Financial**: Break-even within 6 months
- **User Satisfaction**: >4/5 patient rating
- **Technical**: 95%+ system uptime

### License

Proprietary - All rights reserved

### Contact

**Developer**: Belal Fayez  
**Hospital**: Arab Clinic - Surgery Department  
**Project Start**: January 2026

---

## للمزيد من المعلومات

يرجى الرجوع إلى ملف Business Requirements Document.pdf للتفاصيل الكاملة حول المتطلبات والعمليات التجارية.

**Co-Authored-By: Developer <belalfayez@outlook.com>**
