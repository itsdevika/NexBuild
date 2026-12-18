# NexBuild – Construction ERP Management System

**NexBuild** is a web-based Construction Enterprise Resource Planning (ERP) system designed to simplify and streamline construction business operations. It aims to bring essential construction management activities into a centralized platform, helping manage resources, workforce, equipment and project-related operations efficiently.

The application is independently developed using Laravel and MySQL, with a focus on building a structured, user-friendly and scalable construction management solution.

## Project Overview

Construction projects involve multiple operations, including workforce management, equipment tracking, client coordination and site activities. Managing these operations separately can lead to difficulties in maintaining records and monitoring resources.

NexBuild aims to address these challenges by providing a centralized system for managing construction-related information and operations.

## Key Features

### 1. Equipment Management
- Add and maintain equipment records.
- View equipment details.
- Update existing equipment information.
- Delete equipment records.
- Maintain organized equipment information.

### 2. Workforce Management
- Maintain worker records and details.
- Add, view, edit and delete worker information.
- Organize workforce information based on construction roles.

### 3. Client Management
- Manage client-related information.
- Maintain organized client records.
- Support client information management.

### 4. Project and Site Operations
- Designed to support construction project management.
- Aims to centralize project-related information and site operations.
- Planned scope includes better coordination of construction resources.

### 5. Inventory and Resource Tracking
- Planned inventory and material tracking functionality.
- Intended to support warehouse and construction-site stock monitoring.
- Designed to improve visibility of material movement and resource availability.

*Note: NexBuild is actively under development. Features and modules are being implemented progressively.*

## Technology Stack

| Technology | Purpose |
|---|---|
| PHP 8.2 | Backend programming |
| Laravel 12 | Backend framework |
| MySQL | Database management |
| HTML5 | Page structure |
| CSS3 | Styling |
| Bootstrap 5 | Responsive UI components |
| Bootstrap Icons | Interface icons |
| JavaScript | Client-side functionality |
| Blade | Laravel templating engine |

## Project Structure

The application follows Laravel's MVC (Model-View-Controller) architecture.

- **Models:** Handle database interactions and application data.
- **Views:** Manage the user interface using Laravel Blade.
- **Controllers:** Handle application logic and user requests.
- **Routes:** Define application URLs and request handling.
- **Migrations:** Manage database structure and schema changes.

## Installation and Setup

Follow these steps to run NexBuild locally.

### Prerequisites

- PHP 8.2 or above
- Composer
- MySQL
- Node.js and npm
- XAMPP or another local development environment

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/nexbuild.git
```

### 2. Navigate to the Project Directory

```bash
cd nexbuild
```

### 3. Install Dependencies

```bash
composer install
npm install
```

### 4. Configure Environment Variables

Create your environment file:

```bash
cp .env.example .env
```

Update the database configuration in `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nexbuild
DB_USERNAME=root
DB_PASSWORD=
```

Adjust the database port and credentials according to your local MySQL configuration.

### 5. Generate Application Key

```bash
php artisan key:generate
```

### 6. Run Database Migrations

Create a MySQL database named `nexbuild`, then execute:

```bash
php artisan migrate
```

### 7. Start the Development Server

```bash
php artisan serve
```

Open the application in your browser:

```text
http://127.0.0.1:8000
```

## Development Status

NexBuild is an ongoing independent development project.

Current development focuses on implementing and improving individual ERP modules, database relationships, application workflows and user interface components.

Future development plans include:

- Attendance management.
- Working hours and overtime tracking.
- Payroll and labour cost management.
- Inventory and material management.
- Warehouse and site stock tracking.
- Enhanced project and site management.

## Project Goals

- Develop a centralized construction management platform.
- Improve workforce and equipment record management.
- Simplify construction-related administrative operations.
- Build practical experience with Laravel MVC architecture and relational databases.
- Develop a modular and maintainable web application.

## Author

**Devika Dileep**
