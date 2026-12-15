# Warehouse_Inventory

# Warehouse Inventory Management System

A modern mobile application built with Flutter to help warehouse owners and managers manage products, suppliers, customers, stock movements, and inventory transactions in one place.

## About the Project

Warehouse Inventory is designed to simplify warehouse operations by replacing manual registers and spreadsheets with a digital inventory management system.

The application allows warehouse owners and authorized staff to record incoming and outgoing materials, monitor available stock, manage suppliers and customers, and view complete transaction history.

The initial version focuses on construction materials such as Cement, Steel, Bricks, and Sand.

## Project Objectives

- Digitize warehouse inventory management.
- Track incoming and outgoing materials.
- Maintain supplier and customer records.
- Monitor available and low stock.
- Maintain a complete transaction history.
- Provide role-based access for owners and warehouse staff.

## User Roles

### 1. Owner / Admin

The owner has complete access to the application.

- View the warehouse dashboard.
- Add, edit, and manage products.
- Manage suppliers and customers.
- Record Stock In and Stock Out.
- View transaction history.
- Manage staff accounts.
- Manage personal profile and settings.

### 2. Warehouse Staff

Staff members help maintain daily warehouse operations.

- View available products.
- Record incoming materials.
- Record outgoing materials.
- View transaction history.
- View supplier and customer information.

Staff access will be controlled by the owner.

Suppliers and customers do not need application accounts in the initial version. Their details are stored as records in the system.

## Main Features

### 1. Authentication

- User registration.
- User login.
- Logout.
- Password management.
- Role-based access.

### 2. Dashboard

- Total product types.
- Available stock.
- Low-stock products.
- Recent stock activities.
- Product/category filters.

### 3. Product Management

- Add new products.
- Edit product details.
- View product information.
- Delete products when safe to do so.
- Set minimum stock levels.
- Track product quantities.

### 4. People Management

Manage two types of people:

**Suppliers**
- Name.
- Mobile number.
- Company name.
- Address.
- Supplied materials.

**Customers**
- Name.
- Mobile number.
- Company name.
- Address.

### 5. Stock Management

**Stock In**
- Select supplier.
- Select product.
- Enter quantity.
- Enter vehicle number.
- Enter challan or reference number.
- Save incoming stock transaction.

**Stock Out**
- Select customer.
- Select product.
- Enter quantity.
- Enter vehicle number.
- Enter delivery or reference number.
- Save outgoing stock transaction.

Stock quantities are updated automatically after a successful transaction.

The system must prevent outgoing transactions that exceed available stock.

### 6. Transaction History

- View all stock movements.
- Filter by transaction type.
- Filter by product.
- Filter by supplier or customer.
- Filter by date.
- View transaction details.

### 7. Profile

- View user information.
- Update profile.
- Change password.
- Logout.

## Application Workflow

1. Owner registers and logs in.
2. Owner adds warehouse products.
3. Owner adds suppliers and customers.
4. Staff records incoming materials using Stock In.
5. Staff records outgoing materials using Stock Out.
6. Available stock updates automatically.
7. Owner monitors inventory through the dashboard.
8. Owner reviews all activities in Transaction History.

## Technology Stack

### Frontend
- Flutter
- Dart
- Material Design

### Backend
- Python
- FastAPI
- REST APIs
- JWT Authentication

### Database
- PostgreSQL

### Development Tools
- Android Studio
- Android Emulator
- Git
- GitHub
- Postman

## Project Architecture

The project follows a feature-based Flutter architecture.

- Presentation: Screens and reusable UI widgets.
- Models: Application data models.
- Services: API and business logic.
- Providers: Application state management.
- Core: Theme, constants, routes, and shared utilities.

## Initial Product Categories

| Product | Unit |
|---|---|
| Cement | Bags |
| Steel | Kg / Tons |
| Bricks | Pieces |
| Sand | Tons |

Each product maintains its own unit. Quantities with different units must not be added together as if they were equivalent.

## Future Enhancements

- Staff management and permissions.
- Stock alerts and notifications.
- Barcode or QR code scanning.
- PDF transaction reports.
- Supplier and customer transaction reports.
- Cloud deployment.
- Multiple warehouse support.

## Project Status

Initial development phase – UI implementation.

## Developer

Developed as a Flutter mobile application project.

## License

This project is intended for learning, portfolio development, and demonstration purposes.

