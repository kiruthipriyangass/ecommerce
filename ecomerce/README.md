# ShopZone - Modern E-Commerce Web Application

A fully-functional, modern e-commerce web application built with React, featuring a beautiful UI, dark mode, shopping cart, wishlist, and complete checkout flow.

![ShopZone](https://img.shields.io/badge/React-18.2.0-blue)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.3.6-38B2AC)
![License](https://img.shields.io/badge/license-MIT-green)

## 🚀 Features

### Core Features
- **Home Page** - Hero banner, featured products, and category showcase
- **Product Listing** - Responsive grid with filtering, sorting, and search
- **Product Details** - Detailed product view with related products
- **Shopping Cart** - Add/remove items, adjust quantities, localStorage persistence
- **Checkout** - Complete checkout form with order summary
- **Wishlist** - Save favorite products for later
- **Profile Page** - User account management with order history and tracking

### Additional Features
- **Dark/Light Mode Toggle** - Seamless theme switching with localStorage persistence
- **Responsive Design** - Mobile-first approach, works on all devices
- **Loading Spinners** - Smooth loading states for better UX
- **Animations** - Hover effects and transitions throughout
- **Search Functionality** - Search products by name, description, or category
- **Price Filtering** - Filter products by price range
- **Category Filtering** - Browse by categories (Electronics, Jewelery, Clothing)
- **Sorting Options** - Sort by price, rating, or name
- **LocalStorage Integration** - Cart, wishlist, orders, and profile persist across sessions
- **Order Management** - View active, cancelled, and completed orders
- **Order Tracking** - Full tracking timeline with visual status indicators
- **Order Cancellation** - Cancel orders before they ship
- **Profile Management** - Edit and update personal information

## 🛠️ Tech Stack

- **Frontend Framework:** React 18.2.0
- **Routing:** React Router DOM 6.20.0
- **Styling:** Tailwind CSS 3.3.6
- **API:** FakeStore API (https://fakestoreapi.com)
- **State Management:** React Context API
- **Storage:** LocalStorage for cart and wishlist

## 📁 Project Structure

```
ecomerce/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Navbar.js
│   │   ├── Footer.js
│   │   ├── ProductCard.js
│   │   └── LoadingSpinner.js
│   ├── pages/
│   │   ├── Home.js
│   │   ├── Products.js
│   │   ├── ProductDetail.js
│   │   ├── Cart.js
│   │   ├── Checkout.js
│   │   ├── Wishlist.js
│   │   └── Profile.js
│   ├── utils/
│   │   ├── api.js
│   │   └── cartHelpers.js
│   ├── context/
│   │   └── AppContext.js
│   ├── App.js
│   ├── index.js
│   └── index.css
├── package.json
├── tailwind.config.js
├── postcss.config.js
└── README.md
```

## 🚦 Getting Started

### Prerequisites

Make sure you have the following installed on your system:
- **Node.js** (v14 or higher) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js) or **yarn**

### Installation

1. **Clone or navigate to the project directory:**
   ```bash
   cd ecomerce
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```
   
   Or if you prefer yarn:
   ```bash
   yarn install
   ```

### Running the Application

1. **Start the development server:**
   ```bash
   npm start
   ```
   
   Or with yarn:
   ```bash
   yarn start
   ```

2. **Open your browser:**
   The application will automatically open at [http://localhost:3000](http://localhost:3000)
   
   If it doesn't open automatically, navigate to the URL manually.

### Building for Production

To create an optimized production build:

```bash
npm run build
```

This will create a `build` folder with optimized files ready for deployment.

## 📱 Usage Guide

### Shopping Flow

1. **Browse Products**
   - Visit the home page to see featured products
   - Click on category cards to filter by category
   - Use the navigation bar to access all products

2. **Search and Filter**
   - Use the search bar in the navigation
   - Apply filters on the Products page (category, price range)
   - Sort products by price, rating, or name

3. **Product Details**
   - Click on any product card to view details
   - Adjust quantity using +/- buttons
   - Add to cart or buy now
   - Save to wishlist by clicking the heart icon

4. **Shopping Cart**
   - View cart by clicking the cart icon in navigation
   - Adjust quantities or remove items
   - See real-time total calculation
   - Proceed to checkout when ready

5. **Checkout**
   - Fill in personal information
   - Enter shipping address
   - Provide payment details (demo only, no real processing)
   - Place order to see confirmation

6. **Wishlist**
   - Access via heart icon in navigation
   - Add/remove products from wishlist
   - Quick add to cart from wishlist

7. **Profile & Orders**
   - Access via profile icon in navigation
   - View and edit personal information
   - Track all orders with visual timeline
   - View active, cancelled, and completed orders
   - Cancel orders that haven't shipped yet
   - See order details and delivery information

### Theme Toggle

- Click the sun/moon icon in the navigation bar to toggle between light and dark modes
- Your preference is saved and will persist across sessions

## 🎨 Features Breakdown

### Home Page
- Animated hero section with gradient background
- Feature highlights (Free Shipping, Secure Payment, Easy Returns)
- Featured products grid (8 random products)
- Category showcase with hover effects
- Newsletter subscription section

### Product Listing
- Responsive grid layout (1-4 columns based on screen size)
- Sidebar filters:
  - Search by keywords
  - Category selection
  - Price range slider with manual input
  - Sort options (default, price, rating, name)
- Real-time filtering and sorting
- Product count display
- Empty state with reset filters option

### Product Detail
- Large product image with zoom on hover
- Product information (title, category, rating, price)
- Detailed description
- Quantity selector
- Add to cart and Buy Now buttons
- Wishlist toggle
- Related products from the same category
- Trust badges (Free Shipping, Secure Payment, Easy Returns)

### Shopping Cart
- Item list with images and details
- Quantity controls (increment/decrement)
- Remove item option
- Subtotal per item
- Order summary with:
  - Subtotal
  - Shipping (Free)
  - Tax calculation (10%)
  - Total amount
- Continue shopping or proceed to checkout
- Empty cart state with call-to-action

### Checkout
- Multi-section form:
  - Personal Information (name, email, phone)
  - Shipping Address (address, city, state, zip, country)
  - Payment Information (card details - demo only)
- Order summary sidebar with cart items
- Success confirmation with order details
- Auto-redirect to home after 5 seconds

### Wishlist
- Grid layout of saved products
- Quick add to cart functionality
- Remove from wishlist option
- Product ratings display
- Empty state with call-to-action

### Profile Page
- **Profile Management**
  - View and edit personal information
  - Update contact details and address
  - Profile data persists across orders
  
- **My Orders Tab**
  - View all active orders
  - See order status and estimated delivery
  - Track order progress
  - Cancel orders before shipment
  
- **Cancelled Orders Tab**
  - View all cancelled orders
  - See cancellation date
  - Access order history
  
- **Completed Orders Tab**
  - View all delivered orders
  - Review past purchases
  - Reorder functionality
  
- **Order Tracking Modal**
  - Visual tracking timeline with 5 stages:
    1. Order Placed ✓
    2. Processing
    3. Shipped
    4. Out for Delivery
    5. Delivered
  - See completion status for each stage
  - View all order items with images
  - Display delivery address
  - Show order total and item details

## 🌐 API Integration

This project uses the [FakeStore API](https://fakestoreapi.com) for product data:

- `GET /products` - Fetch all products
- `GET /products/{id}` - Fetch single product
- `GET /products/categories` - Fetch all categories
- `GET /products/category/{category}` - Fetch products by category

## 💾 LocalStorage

The application stores the following data in localStorage:
- **cart** - Shopping cart items with quantities
- **wishlist** - Saved products
- **darkMode** - Theme preference (true/false)
- **orders** - Complete order history with tracking information
- **userProfile** - User's personal information and delivery address

## 🎯 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📝 Available Scripts

- `npm start` - Run development server
- `npm build` - Create production build
- `npm test` - Run tests
- `npm eject` - Eject from Create React App (one-way operation)

## 🤝 Contributing

This is a demo project, but feel free to fork and customize it for your needs!

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- **FakeStore API** for providing free product data
- **Tailwind CSS** for the utility-first CSS framework
- **React** team for the amazing framework
- **Heroicons** for beautiful SVG icons

## 📧 Contact

For questions or feedback, feel free to reach out!

---

**Built with ❤️ using React and Tailwind CSS**


