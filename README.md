# MetroMensWear E-Commerce Platform

## Overview

MetroMensWear is a full-stack e-commerce application designed for men's fashion retail. It provides a seamless shopping experience with features like product browsing, user authentication, shopping cart, order management, and an admin dashboard for managing the store. The platform is built using the MERN stack (MongoDB, Express.js, React, Node.js) and includes modern UI/UX with responsive design.

This project demonstrates expertise in full-stack development, including backend API design, frontend state management, authentication, payment integration, and cloud services for media storage.

## Features

### For Customers
- **User Authentication**: Secure login and registration with JWT tokens, including Google OAuth integration.
- **Product Browsing**: Explore products by categories, subcategories, and filters (new arrivals, best sellers, trending).
- **Shopping Cart & Wishlist**: Add items to cart or wishlist, manage quantities.
- **Checkout & Payments**: Secure checkout process with order tracking.
- **User Dashboard**: View order history, manage addresses, apply coupons, and track wallet balance.
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices.

### For Admins
- **Admin Dashboard**: Comprehensive analytics and management tools.
- **Product Management**: Add, edit, and delete products with image uploads to Cloudinary.
- **Order Management**: View and update order statuses, generate reports.
- **User Management**: Manage customer accounts and roles.
- **Banner Management**: Customize hero and exclusive banners.
- **Coupon System**: Create and manage discount coupons.
- **Category Management**: Organize products into categories and subcategories.

### Technical Highlights
- **Real-time Updates**: Dynamic product grids and user notifications.
- **Image Optimization**: Cloudinary integration for efficient image storage and delivery.
- **Security**: Helmet for security headers, rate limiting, CORS configuration.
- **Error Handling**: Comprehensive error middleware and validation.
- **Performance**: Optimized queries, pagination, and caching where applicable.

## Tech Stack

### Backend
- **Node.js** with **Express.js** for server-side logic
- **MongoDB** with **Mongoose** for database management
- **JWT** for authentication and authorization
- **bcryptjs** for password hashing
- **Multer** and **Cloudinary** for file uploads
- **Express Validator** for input validation
- **Helmet**, **CORS**, **Rate Limiting** for security
- **Nodemon** for development

### Frontend
- **React** with **React Router** for client-side routing
- **Axios** for API calls
- **Context API** for state management (Auth, Cart, Wishlist, Toast)
- **React Toastify** for notifications
- **Chart.js** for admin analytics
- **FontAwesome** and **Lucide React** for icons
- **CSS Modules** for styling

### Deployment & Tools
- **Environment Variables** with dotenv
- **Git** for version control
- **VS Code** for development
- **Postman** for API testing

## Usage

### Customer Flow
1. **Browse Products**: Visit the homepage to see hero banners, categories, and featured products.
2. **Register/Login**: Create an account or log in to access personalized features.
3. **Shop**: Add products to cart, apply filters, and proceed to checkout.
4. **Track Orders**: Use the dashboard to view order history and track shipments.

### Admin Flow
1. **Login as Admin**: Use admin credentials to access the admin panel.
2. **Manage Products**: Add new products, update existing ones, and manage inventory.
3. **View Analytics**: Monitor sales, user activity, and product performance.
4. **Handle Orders**: Update order statuses and resolve customer issues.

## Project Structure

```
metromenswear_ecommerce/
├── backend/
│   ├── config/          # Database and Cloudinary config
│   ├── controllers/     # Business logic for routes
│   ├── middleware/      # Auth, error handling
│   ├── models/          # MongoDB schemas
│   ├── routes/          # API route definitions
│   ├── utils/           # Helper functions and seed data
│   ├── server.js        # Main server file
│   └── package.json
├── frontend/
│   ├── public/          # Static assets
│   ├── src/
│   │   ├── components/  # Reusable UI components
│   │   ├── contexts/    # React contexts for state
│   │   ├── pages/       # Page components
│   │   ├── routes/      # Route protection
│   │   ├── services/    # API service functions
│   │   ├── utils/       # Utility functions
│   │   ├── css/         # Stylesheets
│   │   └── App.js       # Main app component
│   └── package.json
└── README.md
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## Contact

For questions or feedback, please reach out to [ manishvm310@gmail.com ] or create an issue in this repository.

---

*Built with ❤️ using the MERN stack for a seamless e-commerce experience.*
