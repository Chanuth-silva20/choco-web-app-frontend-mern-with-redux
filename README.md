# 🍫 Chocolate Web App - MERN Stack E-commerce Platform

A full-featured e-commerce web application for chocolate products built with the MERN stack (MongoDB, Express.js, React.js, Node.js) and Redux for state management. This frontend application provides a complete shopping experience for customers and a comprehensive admin panel for store management.

[![React](https://img.shields.io/badge/React-17.0.2-blue.svg)](https://reactjs.org/)
[![Redux](https://img.shields.io/badge/Redux-4.1.2-purple.svg)](https://redux.js.org/)
[![Material-UI](https://img.shields.io/badge/Material--UI-4.12.3-blue.svg)](https://mui.com/)
[![Docker](https://img.shields.io/badge/Docker-Supported-blue.svg)](https://www.docker.com/)

## 🚀 Features

### 🛒 Customer Features
- **🔐 User Authentication** - Secure register, login, and logout functionality
- **🍫 Product Catalog** - Browse chocolate products with detailed descriptions and images
- **🛍️ Shopping Cart** - Add/remove items with quantity management
- **❤️ Wishlist/Favorites** - Save favorite products for future purchases
- **💳 Secure Checkout** - Complete payment process with Stripe integration
- **📦 Order Management** - View order history and track order status
- **⭐ Product Reviews** - Rate and review purchased products
- **👤 User Profile** - Update personal information and profile picture
- **📱 Responsive Design** - Optimized for mobile, tablet, and desktop

### 🔧 Admin Features
- **📊 Admin Dashboard** - Analytics overview of sales, orders, and products
- **🍫 Product Management** - Create, read, update, delete products with image upload
- **🏷️ Category & Brand Management** - Organize products efficiently
- **📋 Order Processing** - Manage and update order status (Processing → Shipped → Delivered)
- **👥 User Management** - View and manage registered customers
- **📈 Inventory Control** - Track stock levels and manage availability

## 🛠️ Tech Stack

### Frontend Technologies
| Technology | Version | Purpose |
|------------|---------|---------|
| **React.js** | 17.0.2 | UI Library |
| **Redux** | 4.1.2 | State Management |
| **React Router** | 5.2.0 | Navigation |
| **Material-UI** | 4.12.3 | Component Library |
| **Axios** | 0.21.4 | API Communication |
| **React Toastify** | 8.2.0 | Notifications |
| **Stripe** | 1.7.0 | Payment Processing |
| **React Helmet** | 6.1.0 | SEO Management |

### Backend Integration
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **JWT** - Authentication tokens

## 📁 Project Structure

```
src/
├── 📂 actions/           # Redux action creators
│   ├── BrandActions.js   # Brand-related actions
│   ├── CartAction.js     # Shopping cart actions
│   ├── CategoryActions.js # Category management
│   ├── OrderAction.js    # Order processing
│   ├── ProductActions.js # Product management
│   └── userAction.js     # User authentication
├── 📂 component/
│   ├── 📂 Admin/         # Admin panel components
│   │   ├── Dashboard.jsx # Admin dashboard
│   │   ├── AllProducts.jsx # Product management
│   │   ├── AllOrders.jsx # Order management
│   │   └── AllUsers.jsx  # User management
│   ├── 📂 Authentication/ # Login/Register
│   ├── 📂 Cart/          # Shopping cart & checkout
│   ├── 📂 Home/          # Home page components
│   ├── 📂 Products/      # Product catalog
│   └── 📂 user/          # User profile
├── 📂 constants/         # Redux action constants
├── 📂 reducers/          # Redux reducers
├── 📂 route/             # Protected routes
├── 📂 Assets/            # Images and static files
├── 📂 more/              # Utility components
├── App.js                # Main app component
├── store.js              # Redux store configuration
└── index.js              # App entry point
```

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v14 or higher)
- **npm** or **yarn**
- **Backend server** running (separate repository)

### 📥 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Chanuth-silva10/choco-web-app-frontend-mern-with-redux.git
   cd choco-web-app-frontend-mern-with-redux
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   - Ensure your backend server is running on `http://localhost:4000`
   - The frontend is configured to proxy API requests to the backend
   - Update the `proxy` field in `package.json` if your backend runs on a different port

4. **Start the development server**
   ```bash
   npm start
   ```

5. **Open your browser**
   Navigate to `http://localhost:3000`

### 🏗️ Production Build

```bash
npm run build
```

This creates an optimized production build in the `build` folder.

## 🐳 Docker Support

### Build Docker Image
```bash
docker build -t choco-web-app .
```

### Run with Docker
```bash
docker run -p 3000:3000 choco-web-app
```

### Docker Compose
```bash
# Development
docker-compose -f docker-compose.debug.yml up --build

# Production
docker-compose up --build
```

## 🎯 Available Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Runs the app in development mode |
| `npm test` | Launches the test runner |
| `npm run build` | Builds the app for production |
| `npm run eject` | Ejects from Create React App |

## 🔧 Configuration

### API Configuration
The application proxies API requests to `http://localhost:4000`. Update `package.json`:
```json
{
  "proxy": "http://your-backend-url:port"
}
```

### Payment Integration
Configure Stripe for payment processing:
- Add Stripe publishable key
- Set up backend webhook endpoints
- Configure payment intents

## 📱 Responsive Design Features

- **Mobile-First Approach** - Optimized for small screens
- **Flexible Grid System** - Adapts to all screen sizes
- **Touch-Friendly Interface** - Optimized for mobile interactions
- **Fast Loading** - Optimized images and lazy loading

## 🔐 Security Features

- **JWT Authentication** - Secure token-based authentication
- **Protected Routes** - Role-based access control
- **Input Validation** - Client-side form validation
- **Secure Payments** - PCI-compliant Stripe integration
- **HTTPS Ready** - Production-ready security headers

## 🧪 Testing

Run the test suite:
```bash
npm test
```

For coverage report:
```bash
npm test -- --coverage
```

## 📦 Key Dependencies

### Production Dependencies
```json
{
  "@material-ui/core": "^4.12.3",
  "@stripe/react-stripe-js": "^1.7.0",
  "axios": "^0.21.4",
  "react": "^17.0.2",
  "react-redux": "^7.2.6",
  "redux": "^4.1.2"
}
```

### Development Dependencies
```json
{
  "react-scripts": "^5.0.1",
  "redux-devtools-extension": "^2.13.9"
}
```

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. **Commit your changes**
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/AmazingFeature
   ```
5. **Open a Pull Request**

### Code Style Guidelines
- Use functional components with hooks
- Follow React best practices
- Use Material-UI components consistently
- Maintain Redux patterns for state management

## 🐛 Troubleshooting

### Common Issues

1. **Backend Connection Issues**
   - Ensure backend server is running on port 4000
   - Check CORS configuration on backend

2. **Stripe Payment Issues**
   - Verify Stripe publishable key
   - Check webhook endpoints

3. **Build Issues**
   - Clear node_modules and reinstall
   - Check Node.js version compatibility

## 🚀 Deployment

### Netlify Deployment
1. Build the project: `npm run build`
2. Deploy the `build` folder to Netlify
3. Add `_redirects` file for SPA routing

### Vercel Deployment
1. Connect GitHub repository
2. Configure build settings
3. Set environment variables

## 📞 Support & Contact

- **Issues**: [GitHub Issues](https://github.com/Chanuth-silva10/choco-web-app-frontend-mern-with-redux/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Chanuth-silva10/choco-web-app-frontend-mern-with-redux/discussions)
- **Email**: chanuthsilva10@gmail.com

## 🎯 Future Enhancements

- [ ] **Multi-language Support** - i18n implementation
- [ ] **Dark Mode Theme** - Toggle between light/dark themes
- [ ] **Advanced Search** - Filtering and sorting options
- [ ] **Social Login** - Google, Facebook authentication
- [ ] **Push Notifications** - Order status updates
- [ ] **Offline Support** - PWA capabilities
- [ ] **Analytics Integration** - Google Analytics
- [ ] **Chat Support** - Customer service chat

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Material-UI Team** - For the excellent component library
- **Stripe** - For secure payment processing
- **React Community** - For comprehensive documentation
- **Redux Team** - For predictable state management
- **Open Source Contributors** - For inspiration and code examples

---

# 🖼️ Screenshots

## 🔐 Customer Authentication

### Customer Login
![Customer Login](screenshot/customer-login.png)
*Secure login interface with email and password validation*

### Customer Registration  
![Customer Register](screenshot/customer-register.png)
*User registration with avatar upload functionality*

## 🏠 Product Catalog

### Home Page
![Home Page](screenshot/home-page.png)
*Featured products and categories showcase*

### Product Details with Reviews
![Product Details](screenshot/one-single-page-with-review-msg.png)
*Detailed product view with customer reviews and ratings*

## 🛒 Shopping Experience

### Add to Cart
![Add to Cart](screenshot/user-add-to-cart.png)
*Shopping cart with quantity management*

### Checkout Process
![Checkout](screenshot/create-payment.png)
*Secure checkout with shipping and payment details*

### Payment Processing
![Payment](screenshot/payment-create2.png)
*Stripe integration for secure payments*

## 👤 User Management

### User Profile
![Profile Manager](screenshot/profile-manger.png)
*User profile management interface*

### Update Profile
![Update Profile](screenshot/update-profile.png)
*Profile editing with avatar upload*

### Customer Orders
![Customer Orders](screenshot/customer-orders.png)
*Order history and tracking for customers*

## 🔧 Admin Panel

### Admin Dashboard
![Admin Dashboard](screenshot/admin-dashboard.png)
*Comprehensive analytics and overview dashboard*

### Product Management
![All Products](screenshot/products-view-by-admin.png)
*Product listing with edit and delete options*

![Add Product](screenshot/add-product-by-admin.png)
*Create new products with image upload*

![Edit Product](screenshot/edit-product-details-by-admin.png)
*Edit existing product details*

### Order Management
![Order Management](screenshot/manage-customer-order-using-admin-order-page.png)
*Process and update order status*

![Order Details](screenshot/customer-orders-view-by-admin.png)
*Detailed order view for administrators*

### User Management
![User Management](screenshot/manage-user-by-admin.png)
*Manage registered customers and their details*

---

**Built with ❤️ by [Chanuth Silva](https://github.com/Chanuth-silva10)**

*Happy Coding! 🍫*

