# Pocket Bazaar - Mini E-Commerce App

A fully functional e-commerce mobile application built with React Native and Expo. Shop for products, manage your cart, and track your orders with a clean and modern interface.

## Features

### 🛍️ Product Listing
- Browse products from FakeStore API
- Beautiful grid layout with product images
- Category labels and pricing
- Pull-to-refresh functionality

### 📱 Product Details
- Detailed product information
- High-quality product images
- Star ratings and reviews count
- Add to cart directly from product page

### 🛒 Shopping Cart
- Real-time cart management
- Increase/decrease product quantities
- Remove items from cart
- Auto-calculated totals
- Session-based persistence

### 💳 Checkout
- Easy checkout form with validation
- Customer information collection (Name, Address, Phone)
- Order summary with itemized list
- Form validation for all required fields

### 📦 Order History
- View all completed orders
- Order details with timestamps
- Customer information display
- Total amount for each order

## Tech Stack

- **Framework**: React Native with Expo
- **Navigation**: Expo Router + React Navigation (Bottom Tabs)
- **State Management**: React Context API
- **API**: FakeStore API (https://fakestoreapi.com)
- **UI**: Native React Native components
- **Icons**: Expo Vector Icons (Ionicons)

## Quick Start

### Prerequisites
- Node.js (v16 or higher)
- Yarn package manager
- Expo Go app (for mobile testing)

### Installation

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies** (if not already installed)
   ```bash
   yarn install
   ```

3. **Start the development server**
   ```bash
   yarn start
   ```

4. **Access the app**
   - **Web**: Open http://localhost:3000 in your browser
   - **Mobile**: Scan the QR code with Expo Go app (iOS/Android)

## Project Structure

```
frontend/
├── app/
│   ├── (tabs)/              # Tab-based screens
│   │   ├── _layout.tsx      # Tab navigation layout
│   │   ├── index.tsx        # Product listing screen
│   │   ├── cart.tsx         # Shopping cart screen
│   │   ├── checkout.tsx     # Checkout form screen
│   │   ├── orders.tsx       # Order history screen
│   │   └── product/
│   │       └── [id].tsx     # Product detail screen (dynamic)
│   └── _layout.tsx          # Root layout with providers
├── contexts/
│   ├── CartContext.tsx      # Cart state management
│   └── OrdersContext.tsx    # Orders state management
└── ...
```

## Usage Guide

### Shopping Flow
1. **Browse Products**: Open the app to see all available products
2. **View Details**: Tap any product to see full details
3. **Add to Cart**: Click "Add to Cart" button on product details
4. **Manage Cart**: Go to Cart tab to adjust quantities or remove items
5. **Checkout**: Tap "Proceed to Checkout" and fill in your details
6. **Place Order**: Submit the form to complete your order
7. **View Orders**: Check the Orders tab to see your purchase history

### Features in Detail

#### Cart Badge
- Shows the total number of items in your cart
- Updates in real-time as you add/remove items
- Visible on the Cart tab icon

#### Form Validation
- Name: Required field
- Address: Required field
- Phone: Required, minimum 10 digits

#### Session Persistence
- Cart data persists while app is open
- Orders are saved during the session
- Data clears when app is closed

## Design Philosophy

### Modern Minimalist UI
- Clean white backgrounds
- Black accents for text and buttons
- Subtle shadows and borders
- Consistent spacing (8pt grid system)
- Touch-friendly tap targets (minimum 44px)

### User Experience
- Intuitive bottom tab navigation
- Smooth transitions between screens
- Immediate visual feedback
- Clear empty states
- Helpful confirmation dialogs

## API Integration

### FakeStore API Endpoints Used
- `GET /products` - Fetch all products
- `GET /products/:id` - Fetch single product details

## Testing

### Manual Testing Checklist
- [ ] Products load correctly
- [ ] Product details display properly
- [ ] Add to cart functionality works
- [ ] Cart quantity adjustments work
- [ ] Remove from cart works
- [ ] Cart total calculates correctly
- [ ] Checkout form validates inputs
- [ ] Order placement succeeds
- [ ] Orders display in history
- [ ] Navigation between tabs works
- [ ] Pull-to-refresh works

## License

This project was created as a mid-trimester assignment for React Native course.

## Credits

- **Product Data**: FakeStore API
- **Icons**: Expo Vector Icons
- **Framework**: Expo & React Native

---

**Made with ❤️ using React Native and Expo**
