# PharmaCare - Pharmacy Management System

## Architecture
- Auth.API       → http://localhost:5001  (JWT login, user management)
- Inventory.API  → http://localhost:5002  (medicines, categories, suppliers)
- Billing.API    → http://localhost:5003  (invoices, payments)
- Reports.API    → http://localhost:5004  (audit logs)
- Angular Client → http://localhost:4200

## Roles
- Admin: full CRUD on all modules + reports + user management
- User:  read-only access to medicines and billing view

## Setup

### 1. Database
Run db-setup.sql in SSMS, then run EF migrations for each service:
```
cd Services/Auth.API      && dotnet ef migrations add Init && dotnet ef database update
cd Services/Inventory.API && dotnet ef migrations add Init && dotnet ef database update
cd Services/Billing.API   && dotnet ef migrations add Init && dotnet ef database update
cd Services/Reports.API   && dotnet ef migrations add Init && dotnet ef database update
```

### 2. Start all APIs (4 terminals)
```
cd Services/Auth.API      && dotnet run
cd Services/Inventory.API && dotnet run
cd Services/Billing.API   && dotnet run
cd Services/Reports.API   && dotnet run
```

### 3. Start Angular
```
cd pharmacy-client
npm install
ng serve
```

### Default Login
- Username: admin  Password: Admin@123  Role: Admin

## Features
- Login with JWT, role-based sidebar
- Medicine inventory with stock alerts and expiry tracking
- Categories and supplier management (Admin only)
- Billing with multi-item invoices, discount, tax, live total
- Printable invoices (browser print)
- Audit log reports with date/user/entity filters (Admin only)
- Printable audit reports
- User management with activate/deactivate (Admin only)
