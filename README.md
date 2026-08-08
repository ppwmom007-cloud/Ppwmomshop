# Ppwmom Shop

A modern, responsive e-commerce website built with HTML, CSS, and JavaScript.

## Features

✨ **Modern Design**
- Responsive layout that works on all devices
- Clean and intuitive user interface
- Smooth animations and transitions

🛒 **Shopping Features**
- Browse products by category
- Add/remove items from cart
- Adjust quantities
- Free shipping on orders over $50
- Wishlist functionality

🔍 **Search & Filter**
- Search products by name or category
- Filter products by category (Electronics, Clothing, Accessories)
- Quick product discovery

📱 **Responsive Design**
- Mobile-friendly interface
- Optimized for all screen sizes
- Touch-friendly buttons and controls

## File Structure

```
Ppwmomshop/
├── index.html          # Main HTML file
├── styles/
│   └── main.css        # Styling and responsive design
├── js/
│   └── main.js         # JavaScript functionality
└── README.md           # Documentation
```

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies required

### Installation

1. Clone the repository:
```bash
git clone https://github.com/ppwmom007-cloud/Ppwmomshop.git
```

2. Navigate to the project directory:
```bash
cd Ppwmomshop
```

3. Open `index.html` in your web browser:
```bash
# On macOS
open index.html

# On Linux
xdg-open index.html

# On Windows
start index.html
```

Or simply drag and drop `index.html` into your browser.

## How to Use

### Browse Products
1. Scroll down to the "Featured Products" section
2. Use the filter buttons to view products by category
3. Click on products to see more details

### Shopping
1. Click "Add to Cart" to add items to your cart
2. Click the cart icon in the navigation to view your cart
3. Adjust quantities using +/- buttons
4. Remove items using the delete button
5. Click "Proceed to Checkout" to complete your purchase

### Search
1. Enter a product name or category in the search bar
2. Click "Search" to filter products

### Contact
1. Scroll to the "Get In Touch" section
2. Fill out the contact form with your message
3. Click "Send Message" to submit

## Project Structure

### HTML (index.html)
- Navigation bar with logo and menu
- Hero section with call-to-action
- Search bar
- Products grid with filtering
- About section
- Contact form
- Shopping cart modal
- Footer with links

### CSS (styles/main.css)
- Reset styles and base styling
- Responsive grid layouts
- Component styles (buttons, cards, forms)
- Navigation and header styling
- Modal and overlay styles
- Mobile-first responsive design

### JavaScript (js/main.js)
- Product data management
- Shopping cart functionality
- Filter and search operations
- Event listeners and handlers
- Cart modal operations
- Form submissions
- Animations and notifications

## Customization

### Adding Products
Edit the `products` array in `js/main.js`:

```javascript
const products = [
    {
        id: 1,
        name: 'Product Name',
        category: 'category',
        price: 99.99,
        rating: 4.5,
        icon: '🎉'
    },
    // Add more products...
];
```

### Changing Colors
Edit the CSS variables and color values in `styles/main.css`. Common colors:
- Primary: `#007bff` (Blue)
- Success: `#28a745` (Green)
- Danger: `#dc3545` (Red)

### Modifying Content
Edit text directly in `index.html` or update functions in `js/main.js` for dynamic content.

## Features to Add

- [ ] User authentication and accounts
- [ ] Product reviews and ratings
- [ ] Payment integration (Stripe, PayPal)
- [ ] Order tracking
- [ ] Email notifications
- [ ] Admin dashboard
- [ ] Product inventory management
- [ ] Coupon and discount codes

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open source and available under the MIT License.

## Support

For support, email info@ppwmomshop.com or open an issue in the repository.

## Roadmap

- [x] Basic shop structure
- [x] Product catalog
- [x] Shopping cart
- [x] Search and filter
- [x] Responsive design
- [ ] Backend integration
- [ ] Payment gateway
- [ ] User authentication
- [ ] Order management
- [ ] Analytics

---

**Version:** 1.0.0  
**Last Updated:** 2024