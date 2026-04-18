# MERN E-Commerce Platform (Clothing)

A full-stack e-commerce platform built with **MongoDB**, **Express**, **React**, and **Node.js** for managing and selling clothing products. Features include admin dashboard, product management, shopping cart, wishlist, and order processing with Razorpay integration.

## Project Structure

```
├── client/          # React + Vite frontend
├── server/          # Node.js + Express backend
├── LICENSE          # Proprietary License
└── README.md        # This file
```

## Features

- **Admin Dashboard**: Manage products, categories, orders, and promotions
- **Product Management**: Create, update, and delete products with images (Cloudinary)
- **Shopping Cart & Wishlist**: Add/remove items, manage quantities
- **Order Management**: Track orders, update status
- **Promotional System**: Create and manage discount codes
- **Authentication**: JWT-based authentication with role-based access control
- **Payment Integration**: Razorpay payment gateway
- **Responsive UI**: Mobile-friendly design with custom UI components

## Prerequisites

- **Node.js** v16+ and npm/yarn
- **MongoDB** (local or MongoDB Atlas)
- **Git** for version control

## Environment Variables

### Server (`.env` in `/server`)

```
PORT=5000
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/ecommerce
JWT_SECRET=your_jwt_secret_key
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

#### MongoDB Connection Options

**Option 1: MongoDB Atlas (Cloud)**
```
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/ecommerce
```
Replace:
- `<username>` - Your Atlas username
- `<password>` - Your Atlas password
- `ecommerce` - Database name (create this in Atlas)

**Option 2: Local MongoDB**
```
MONGODB_URI=mongodb://localhost:27017/ecommerce
```
- Ensure MongoDB is running locally on port 27017
- `ecommerce` - Database name (will be created automatically)


### Client (`.env.local` in `/client`)

```
VITE_API_BASE_URL=http://localhost:5000
```

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/muh-habeeb/ecom-clothings.git
cd ecom-clothings
```

### 2. Install Dependencies

#### Backend
```bash
cd server
npm install
```

#### Frontend
```bash
cd client
npm install
```

### 3. Configure Environment Variables

**Backend** - Create `/server/.env`:
- Get **MongoDB URI** from [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) (free tier available)
- Get **Cloudinary** keys from [Cloudinary Dashboard](https://cloudinary.com/console/dashboard)
- Get **Razorpay** keys from [Razorpay Dashboard](https://dashboard.razorpay.com) (test keys for development)
- Generate a strong **JWT_SECRET**

**Frontend** - Create `/client/.env.local`:
- Set `VITE_API_BASE_URL` to your backend URL

### 4. Start the Application

#### Backend (from `/server`)
```bash
npm run dev
```
Server runs on `http://localhost:5000`

#### Frontend (from `/client`)
```bash
npm run dev
```
Frontend runs on `http://localhost:5173`

## Admin Panel Access

### Getting Started as Admin

Follow these steps to set up the admin panel and start managing products:

#### Step 1: Login with Admin Account

1. Open `http://localhost:5173` in your browser
2. Look for the login/signup option
3. Use **Google authentication via Clerk** to sign in
4. **Important**: Use an admin email account registered in your system

#### Step 2: Navigate to Admin Panel

5. After successful login, navigate to `http://localhost:5173/admin`
6. You will see the **Admin Dashboard**

#### Step 3: Create Product Categories (Required First)

7. Click on **"Manage Category"** button
8. Add categories for products you want to sell (e.g., "T-Shirts", "Jeans", "Dresses", etc.)
9. **Note**: You must create at least one category before adding products

#### Step 4: Add Products

10. Once categories are created, click **"Add Product"** button
11. Fill in the product details:
    - Title
    - Brand
    - Description
    - Select a category (from the categories you created)
    - Set price and sale percentage
    - Add colors and sizes
    - Upload product images
    - Set stock quantity
    - Mark as active/inactive

#### Step 5: Manage Products

12. View all products in the products list
13. Edit or delete existing products as needed

**⚠️ Important**: 
- **You cannot add products without creating categories first** - the category field will be disabled if no categories exist
- Follow the workflow: **Categories → Products → Orders**

## Third-Party Services

| Service | Purpose | Website |
|---------|---------|---------|
| MongoDB | Database | [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas) |
| Cloudinary | Image Storage & CDN | [cloudinary.com](https://cloudinary.com) |
| Razorpay | Payment Gateway | [razorpay.com](https://razorpay.com) |

## Available Scripts

### Backend
- `npm run dev` - Start development server with auto-reload
- `npm run build` - Build for production
- `npm start` - Run production build

### Frontend
- `npm run dev` - Start Vite dev server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## API Routes

### Admin Routes
- `GET /admin/categories` - Fetch all categories
- `POST /admin/categories` - Create category
- `PUT /admin/categories/:id` - Update category
- `GET /admin/products` - Fetch products
- `POST /admin/products` - Create product
- `PUT /admin/products/:id` - Update product
- `GET /admin/orders` - Fetch all orders
- `PUT /admin/orders/:id` - Update order status
- `GET /admin/promos` - Fetch promotions
- `POST /admin/promos` - Create promotion

### Customer Routes
- `GET /customer/products` - Browse products
- `GET /customer/categories` - Fetch categories
- `POST /customer/cart` - Add to cart
- `POST /customer/wishlist` - Add to wishlist
- `POST /orders` - Place order
- `GET /orders` - Fetch user orders

### Auth Routes
- `POST /auth/register` - User registration
- `POST /auth/login` - User login
- `POST /auth/logout` - User logout

## License

This project is licensed under the **Proprietary License**. See [LICENSE](./LICENSE) file for details.

**Commercial use requires explicit authorization.**

## Author & Copyright

**Copyright © 2026 Muh Habeeb. All Rights Reserved.**

- **Author**: Muh Habeeb
- **GitHub**: [@muh-habeeb](https://github.com/muh-habeeb)
- **Email**: [rockpaper1222@gmail.com](mailto:rockpaper1222@gmail.com)

For inquiries, licensing, or contributions, please contact the author.

## Support

For issues or questions, please:
- Open an issue on the [GitHub repository](https://github.com/muh-habeeb/ecom-clothings)
- Contact the author at [rockpaper1222@gmail.com](mailto:rockpaper1222@gmail.com)

---

**Last Updated**: April 2026
