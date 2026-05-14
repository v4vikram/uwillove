# UWILLOVE - Ecommerce Platform

A modern, production-ready ecommerce platform for premium men's fashion accessories built with Next.js, Express.js, and PostgreSQL.

## 📋 Project Overview

**UWILLOVE** is a full-stack ecommerce platform featuring:
- **Frontend**: Customer storefront and admin dashboard (Next.js)
- **Backend**: RESTful API with modular monolith architecture (Express.js)
- **Database**: PostgreSQL with Prisma ORM
- **Cache**: Redis for sessions and caching

### Key Features

#### Customer Features
- User authentication (register, login, forgot password)
- Product browsing with categories, search, and filters
- Shopping cart management
- Checkout with multiple payment methods (COD, Razorpay)
- Order management and tracking
- User profile and saved addresses
- Product reviews and ratings

#### Admin Features
- Dashboard with sales analytics
- Product management (CRUD operations)
- Order management with status tracking
- Customer management
- Category and inventory management
- Sales reports and analytics

## 📁 Project Structure

```
uwillove/
├── website/              # Customer storefront (Next.js)
├── admin/                # Admin dashboard (Next.js)
├── backend/              # API server (Express.js)
├── doc/                  # Documentation
├── FRONTEND_SETUP.md     # Frontend setup guide
├── docker-compose.yml    # Database services (PostgreSQL, Redis)
└── README.md            # This file
```

## 🚀 Quick Start

### Prerequisites
- Node.js v18 or higher
- Docker & Docker Compose (for databases)

### 1. Start Database Services

```bash
# From project root
docker-compose up -d

# This starts PostgreSQL and Redis
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create .env file from example
cp .env.example .env

# Set up database
npm run db:push
npm run db:migrate

# Start development server
npm run dev

# Backend runs on http://localhost:3001
```

### 3. Frontend Setup (Website)

```bash
cd website

# Install dependencies
npm install

# Create .env.local from example
cp .env.example .env.local

# Start development server
npm run dev

# Website runs on http://localhost:3000
```

### 4. Frontend Setup (Admin)

```bash
cd admin

# Install dependencies
npm install

# Create .env.local from example
cp .env.example .env.local

# Start development server (may need different port)
npm run dev -- -p 3002

# Admin runs on http://localhost:3002
```

## 📚 Documentation

Comprehensive documentation is available in the `/doc` folder:

- **[project-overview.md](doc/project-overview.md)** - Project vision and goals
- **[architecture.md](doc/architecture.md)** - System architecture
- **[backend-structure.md](doc/backend-structure.md)** - Backend design
- **[frontend-structure.md](doc/frontend-structure.md)** - Frontend design
- **[database-schema.md](doc/database-schema.md)** - Database design
- **[api-reference.md](doc/api-reference.md)** - API endpoints
- **[coding-standards.md](doc/coding-standards.md)** - Code standards
- **[git-workflow.md](doc/git-workflow.md)** - Git workflow
- **[deployment.md](doc/deployment.md)** - Deployment guide

### Setup Guides
- **[FRONTEND_SETUP.md](FRONTEND_SETUP.md)** - Frontend installation & development
- **[backend/README.md](backend/README.md)** - Backend installation & development

## 🛠 Technology Stack

### Frontend
- **Framework**: Next.js 14 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **UI Components**: shadcn/ui
- **State Management**: Zustand (global) + TanStack Query (server)
- **Forms**: React Hook Form + Zod validation

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Language**: TypeScript
- **Database**: PostgreSQL with Prisma ORM
- **Cache**: Redis
- **Authentication**: JWT with refresh tokens
- **Validation**: Zod
- **File Storage**: Cloudinary

### DevOps
- **Containerization**: Docker & Docker Compose
- **Frontend Hosting**: Vercel (recommended)
- **Backend Hosting**: VPS / Coolify
- **CDN**: Cloudflare

## 🏗 Architecture

### System Architecture

```
                 ┌────────────────────┐
                 │  Client Browser    │
                 └─────────┬──────────┘
                           │
        ┌──────────────────┴──────────────────┐
        ▼                                     ▼
   ┌─────────────┐                    ┌──────────────┐
   │  Website    │                    │ Admin Panel  │
   │  (Next.js)  │                    │ (Next.js)    │
   └──────┬──────┘                    └──────┬───────┘
          │                                   │
          └───────────────┬───────────────────┘
                          │ REST API
                          ▼
           ┌─────────────────────────┐
           │   Backend API           │
           │  (Express.js)           │
           │  Modular Monolith       │
           └────────┬────────────────┘
                    │
    ┌───────────────┼───────────────┐
    ▼               ▼               ▼
PostgreSQL      Redis         Cloudinary
Database       Cache/Queue     Storage
```

## 📝 API Overview

All API endpoints follow the pattern: `/api/v1/{resource}`

### Main Endpoint Categories
- **Auth**: `/api/v1/auth/*` - Authentication & user management
- **Products**: `/api/v1/products/*` - Product operations
- **Cart**: `/api/v1/cart/*` - Shopping cart
- **Orders**: `/api/v1/orders/*` - Order management
- **Payments**: `/api/v1/payments/*` - Payment processing

See [api-reference.md](doc/api-reference.md) for complete endpoint list.

## 🗄 Database

PostgreSQL database with 14+ tables:

**Core Entities:**
- Users (authentication)
- Products & Categories
- Shopping Cart & Items
- Orders & Order Items
- Payments
- Addresses
- Reviews & Ratings
- Inventory & Coupons

See [database-schema.md](doc/database-schema.md) for detailed schema.

## 🔐 Authentication

- **Method**: JWT (JSON Web Tokens)
- **Access Token**: 15 minutes expiry
- **Refresh Token**: 7 days expiry
- **Storage**: Browser localStorage or secure cookies
- **Flow**: Login → Access Token → Protected Routes → Refresh on Expiry

## 🎯 Development Workflow

### Branch Strategy
- `main` - Production-ready code
- `develop` - Active development
- `feature/*` - Feature branches
- `fix/*` - Bug fixes
- `hotfix/*` - Production hotfixes

### Code Standards
See [coding-standards.md](doc/coding-standards.md) for:
- Naming conventions
- File organization
- Architecture patterns
- Best practices

## 📦 Available Scripts

### Backend
```bash
npm run dev              # Development server
npm run build            # Build TypeScript
npm start                # Production server
npm run db:push          # Sync database schema
npm run db:migrate       # Run migrations
npm run db:seed          # Seed database
npm run test             # Run tests
```

### Frontend (Website & Admin)
```bash
npm run dev              # Development server
npm run build            # Build for production
npm start                # Production server
npm run lint             # Lint code
```

## 🚢 Deployment

### Frontend (Vercel)
```bash
vercel deploy
```

### Backend (VPS/Coolify)
See [deployment.md](doc/deployment.md) for detailed instructions.

### Environment Setup
Configure environment variables on deployment platform:
- Backend: API keys, database URL, JWT secrets
- Frontend: API URL, Cloudinary config

## 🐛 Troubleshooting

### Common Issues

**Backend won't connect to database:**
```bash
# Check PostgreSQL is running
docker-compose ps

# Verify DATABASE_URL in .env
cat backend/.env
```

**Frontend API errors:**
```bash
# Check NEXT_PUBLIC_API_URL
cat website/.env.local

# Verify backend is running
curl http://localhost:3001/health
```

**Port conflicts:**
```bash
# Change port in .env or start script
# Or kill existing process
lsof -ti:3000 | xargs kill -9
```

See [backend README](backend/README.md) and [FRONTEND_SETUP.md](FRONTEND_SETUP.md) for more troubleshooting.

## 🤝 Contributing

1. Create feature branch: `git checkout -b feature/feature-name`
2. Follow [coding standards](doc/coding-standards.md)
3. Test your changes
4. Submit pull request

## 📄 License

ISC

## 📧 Support

For questions or issues:
1. Check documentation in `/doc` folder
2. Review relevant setup guide
3. Check API reference for endpoint details

## 🎉 Project Status

- ✅ Project structure initialized
- ✅ Database schema designed
- ✅ Backend scaffolding complete
- ✅ Frontend scaffolding complete
- ⏳ Feature implementation in progress

---

**Started**: May 2026 | **Type**: Full-Stack Ecommerce Platform
# uwillove
