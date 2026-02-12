# Sharamand's Brazilian Gold & Gift - Project Plan

## Project Overview

**Project Name:** Sharamand's Brazilian Gold & Gift  
**Type:** E-commerce Website for Gold Products  
**Architecture:** Full-stack MERN Application (MongoDB, Express, React, Node.js)  
**Deployment:** Cloudflare R2 for image storage, MongoDB Atlas for database  

---

## Project Structure

```
sharamand's/
├── sharmand-backend/          # Node.js/Express API Server
│   ├── models/                 # Mongoose Schemas
│   │   ├── Admin.js           # Admin user model
│   │   └── Product.js         # Product model
│   ├── routes/                # API Routes
│   │   ├── admin.js           # Admin authentication routes
│   │   ├── products.js        # Product CRUD operations
│   │   └── upload.js          # Image upload to R2
│   ├── middleware/            # Custom middleware
│   │   └── auth.js            # JWT authentication
│   ├── utils/                 # Utility functions
│   │   └── r2Upload.js        # Cloudflare R2 upload handler
│   ├── db.js                  # MongoDB connection
│   ├── index.js               # Server entry point
│   ├── seed.js                # Product data seeder
│   ├── seed-admin.js          # Admin account seeder
│   ├── package.json
│   └── .env                   # Environment variables
│
├── sharmand-frontend/          # React + TypeScript + Vite
│   ├── components/            # Reusable React components
│   │   ├── Layout.tsx         # Header and Footer
│   │   └── ProductComponents.tsx  # Product cards and modals
│   ├── pages/                 # Page components
│   │   ├── Home.tsx           # Landing page
│   │   ├── Catalog.tsx        # Product catalog with filters
│   │   ├── Contact.tsx        # Contact form
│   │   ├── Auth.tsx           # Login/Register
│   │   └── Admin.tsx          # Admin dashboard
│   ├── public/                # Static assets
│   │   ├── sharmand-logo.jpg
│   │   └── sharamand foi.jpeg
│   ├── src/
│   │   └── index.css          # Global styles
│   ├── App.tsx                # Main app component with routing
│   ├── types.ts               # TypeScript type definitions
│   ├── constants.ts           # Static data and constants
│   ├── translations.ts        # i18n translations (EN/AR)
│   ├── package.json
│   └── .env                   # Environment variables
│
└── plans/                     # Project planning documents
    └── project-plan.md         # This file
```

---

## Technology Stack

### Backend
| Technology | Version | Purpose |
|------------|---------|---------|
| Node.js | - | Runtime environment |
| Express | ^5.2.1 | Web framework |
| MongoDB | ^9.1.5 | Database (via Mongoose) |
| Mongoose | ^9.1.5 | ODM for MongoDB |
| JWT | ^9.0.3 | Authentication tokens |
| bcryptjs | ^3.0.3 | Password hashing |
| CORS | ^2.8.6 | Cross-origin resource sharing |
| Multer | ^2.0.2 | File upload handling |
| AWS SDK | ^3.987.0 | Cloudflare R2 S3-compatible API |
| dotenv | ^17.2.3 | Environment variables |
| nodemon | ^3.1.11 | Development auto-reload |

### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| React | ^19.2.4 | UI library |
| TypeScript | ~5.8.2 | Type safety |
| Vite | ^6.2.0 | Build tool and dev server |
| React Router | ^7.13.0 | Client-side routing |
| Tailwind CSS | ^4.1.18 | Styling framework |
| Lucide React | 0.475.0 | Icon library |
| Google GenAI | ^1.38.0 | Gemini AI integration |

---

## Backend Architecture

### API Endpoints

#### Authentication (`/api/admin`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|--------------|
| POST | `/register` | Register new admin | No |
| POST | `/login` | Login admin | No |

#### Products (`/api/products`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|--------------|
| GET | `/` | Get all products | No |
| POST | `/` | Create new product | Yes |
| PUT | `/:id` | Update product | Yes |
| DELETE | `/:id` | Delete product | Yes |

#### Upload (`/api/upload`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|--------------|
| POST | `/` | Upload image to R2 | Yes |

### Data Models

#### Product Schema
```javascript
{
  name: String (required),
  price: Number (optional),
  description: String (optional),
  image: String (required)
}
```

#### Admin Schema
```javascript
{
  name: String (required),
  email: String (required, unique),
  password: String (required, hashed)
}
```

### Authentication Flow
1. Admin registers/logs in via `/api/admin/register` or `/api/admin/login`
2. Server returns JWT token (valid for 7 days)
3. Client stores token in localStorage
4. Protected routes require `x-auth-token` header
5. Middleware validates token before allowing access

---

## Frontend Architecture

### Page Routes
| Route | Component | Description |
|-------|-----------|-------------|
| `/` | Home | Landing page with hero and featured products |
| `/catalog` | Catalog | Full product catalog with search and filters |
| `/contact` | Contact | Contact form and company info |
| `/login` | Auth | Admin login page |
| `/admin` | Admin | Protected admin dashboard |

### Component Hierarchy
```
App
├── Router
│   ├── Header (Layout)
│   ├── Routes
│   │   ├── Home
│   │   │   └── ProductCard
│   │   ├── Catalog
│   │   │   └── ProductCard
│   │   ├── Contact
│   │   ├── Auth
│   │   └── Admin (Protected)
│   │       ├── Dashboard Tab
│   │       └── Products Tab
│   ├── Footer (Layout)
│   └── ProductModal
└── WhatsApp Floating Button
```

### State Management
- **Global State:** Managed in `App.tsx` using React hooks
- **User State:** Stored in localStorage for persistence
- **Products State:** Fetched from API on mount
- **Language/Theme:** Stored in localStorage

### Internationalization (i18n)
- Supported languages: English (en), Arabic (ar)
- RTL support for Arabic
- Translations stored in `translations.ts`
- Language toggle in header

### AI Integration
- Google Gemini 2.5 Flash for image editing
- AI Visualizer in product modal
- Allows users to apply AI transformations to product images

---

## Key Features

### Public Features
1. **Home Page**
   - Hero section with animated background
   - Featured products showcase
   - Trust indicators (warranty, delivery, quality)
   - WhatsApp floating button for quick contact

2. **Product Catalog**
   - Grid view of all products
   - Search functionality
   - Price range filter
   - Product cards with hover effects
   - Product detail modal

3. **Product Details Modal**
   - Large product image
   - AI Visualizer for image editing
   - Product information
   - WhatsApp negotiation button

4. **Contact Page**
   - Contact form with validation
   - Company contact information
   - Success message on submission

5. **Responsive Design**
   - Mobile-first approach
   - Dark/Light theme toggle
   - RTL support for Arabic

### Admin Features
1. **Authentication**
   - Login/Register pages
   - JWT-based authentication
   - Protected routes

2. **Dashboard**
   - Total products count
   - Inventory value
   - Weekly sales chart (mock data)
   - Sidebar navigation

3. **Product Management**
   - Add new products
   - Edit existing products
   - Delete products
   - Image upload to Cloudflare R2
   - Product table with thumbnails

---

## Environment Variables

### Backend (.env)
```env
PORT=5002
MONGO_URI=mongodb+srv://...
JWT_SECRET=sharmand_jwt_secret_key_2024
R2_ENDPOINT=https://...
R2_ACCESS_KEY_ID=...
R2_SECRET_ACCESS_KEY=...
R2_BUCKET_NAME=sharmand-images
R2_PUBLIC_URL=https://...
```

### Frontend (.env)
```env
VITE_API_URL=http://localhost:5002
```

---

## Development Workflow

### Backend Development
```bash
cd sharmand-backend
npm install
npm run dev          # Start with nodemon
npm run seed         # Seed products
npm run seed-admin    # Seed admin account
```

### Frontend Development
```bash
cd sharmand-frontend
npm install
npm run dev          # Start Vite dev server
npm run build        # Build for production
```

---

## Deployment Considerations

### Backend Deployment
- Node.js hosting (e.g., Render, Railway, Heroku)
- MongoDB Atlas for database
- Cloudflare R2 for image storage
- Environment variables configuration

### Frontend Deployment
- Static hosting (e.g., Vercel, Netlify, Cloudflare Pages)
- Build output: `dist/` folder
- API URL configuration for production

---

## Security Considerations

1. **Authentication**
   - JWT tokens with 7-day expiration
   - Password hashing with bcryptjs
   - Protected routes with middleware

2. **Data Validation**
   - Required fields in schemas
   - Input validation on forms

3. **Environment Variables**
   - Sensitive data in .env files
   - .env files excluded from git

4. **CORS**
   - Configured for cross-origin requests

---

## Potential Improvements

### Backend
- Add rate limiting for API endpoints
- Implement refresh token mechanism
- Add order management system
- Implement email notifications
- Add analytics tracking

### Frontend
- Add shopping cart functionality
- Implement order checkout flow
- Add product reviews/ratings
- Implement search suggestions
- Add product comparison feature
- Optimize image loading with lazy loading

### General
- Add unit and integration tests
- Implement CI/CD pipeline
- Add error logging (e.g., Sentry)
- Implement SEO optimization
- Add performance monitoring

---

## Known Issues & Notes

1. **AI Integration**
   - Google GenAI API key needs to be configured
   - AI Visualizer requires valid API key to function

2. **Contact Form**
   - Currently simulates submission (no backend endpoint)
   - Needs actual email sending implementation

3. **Admin Dashboard**
   - Weekly sales chart uses mock data
   - Orders tab is not implemented

4. **Product Schema Mismatch**
   - Backend Product model has: name, price, description, image
   - Frontend constants include: purity, weight, category, stock
   - These extra fields are not persisted to database

---

## File Summary

### Backend Files (13 files)
| File | Lines | Purpose |
|------|-------|---------|
| index.js | 28 | Server entry point |
| db.js | 14 | Database connection |
| package.json | 31 | Dependencies |
| models/Admin.js | 32 | Admin schema |
| models/Product.js | 22 | Product schema |
| routes/admin.js | 99 | Auth routes |
| routes/products.js | 96 | Product CRUD |
| routes/upload.js | 29 | Image upload |
| middleware/auth.js | 20 | JWT middleware |
| utils/r2Upload.js | 67 | R2 upload utility |
| seed.js | 130 | Product seeder |
| seed-admin.js | 27 | Admin seeder |

### Frontend Files (18 files)
| File | Lines | Purpose |
|------|-------|---------|
| App.tsx | 303 | Main app with routing |
| types.ts | 53 | TypeScript types |
| constants.ts | 159 | Static data |
| translations.ts | 362 | i18n strings |
| components/Layout.tsx | 460 | Header/Footer |
| components/ProductComponents.tsx | 354 | Product components |
| pages/Home.tsx | 134 | Landing page |
| pages/Catalog.tsx | 121 | Catalog page |
| pages/Contact.tsx | 227 | Contact page |
| pages/Auth.tsx | 242 | Auth page |
| pages/Admin.tsx | 492 | Admin dashboard |
| index.tsx | 19 | React entry |
| index.html | 35 | HTML template |
| vite.config.ts | 24 | Vite config |
| tsconfig.json | 23 | TypeScript config |
| package.json | 26 | Dependencies |

---

## Conclusion

This is a well-structured full-stack e-commerce application for selling gold products. The project demonstrates:
- Clean separation of concerns between frontend and backend
- Modern React patterns with TypeScript
- RESTful API design
- Cloud storage integration
- Internationalization support
- Responsive design with Tailwind CSS

The application is production-ready with minor improvements needed for a complete e-commerce experience (cart, checkout, order management).
