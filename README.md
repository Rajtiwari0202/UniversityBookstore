# University Bookstore

A modern, responsive online bookstore application for university students to browse and purchase academic books.

## Project Structure

```
UniversityBookstore/
├── index.html              # Homepage
├── login/
│   └── index.html         # Login page
├── registration/
│   └── index.html         # Registration page
├── catalogue/
│   └── index.html         # Book catalogue with filters
├── cart/
│   └── index.html         # Shopping cart and checkout
└── README.md              # This file
```

## Features

- **Homepage**: Welcome page with department categories (CSE, ECE, EEE, CIVIL)
- **User Authentication**: Login and registration with form validation
- **Book Catalogue**:
  - Browse books by department
  - Search functionality
  - Filter by price, rating, and department
  - Sort options
  - Pagination
- **Shopping Cart**:
  - Add/remove items
  - Quantity management
  - Coupon codes
  - Order summary with tax calculation
  - Checkout process

## Technologies Used

- HTML5
- CSS3 (with CSS Variables for theming)
- JavaScript (Vanilla JS)
- LocalStorage for data persistence

## Getting Started

1. Open `index.html` in a web browser
2. Navigate through the pages using the navigation menu
3. Register a new account or login with demo credentials:
   - Email: `user@university.edu`
   - Password: `password123`

## Demo Credentials

- `user@university.edu` / `password123`
- `student@uni.com` / `secure456`
- `demo@example.com` / `demo789`

## Coupon Codes

- `WELCOME10` - 10% off
- `SAVE50` - ₹50 off
- `FLAT20` - 20% off
- `STUDENT15` - 15% off
- `BULK25` - 25% off

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Notes

- All data is stored in browser's localStorage
- No backend server required
- Responsive design for mobile and desktop
- Accessible navigation and forms
