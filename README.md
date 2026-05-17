# Jenny's Cosmetics & Jewelry

A premium online storefront and admin management system built with PHP and MySQL. Jenny's Cosmetics & Jewelry delivers a polished e-commerce experience with product browsing, user authentication, OTP-powered signup, shopping cart, order management, and a secure admin backend.

This application was developed by a team of contributors; the README author served as a collaborator on the project.

## Features

### Customer Storefront
- Beautiful landing page with featured products and curated categories
- Product browsing, category filtering, and search
- Product detail pages with pricing and image gallery
- Cart and checkout flow with order creation
- User account management, profile editing, and order history
- Secure login with password hashing and session protection

### User Registration & OTP Verification
- Signup flow with email-based OTP verification
- OTP expiry and session-backed verification
- Resend OTP support
- Password hashing and duplicate email validation

### Admin Dashboard
- Admin login page with username/email authentication
- Product management: add, edit, delete, toggle active status
- Category management and inventory control
- Order management and sales reports
- User management, reviews, analytics, and settings
- SMTP configuration page for email delivery
- Database backup and reporting tools

### Security & Validation
- CSRF token generation and validation
- Secure session configuration with HTTP-only cookies and strict mode
- Session timeout and periodic session ID regeneration
- Input validation and sanitation on login and signup flows
- Prepared statements and safe query handling
- Debug and error logging available in development mode

### Email Delivery
- SMTP settings available for use with Gmail or custom SMTP providers
- PHPMailer included for reliable email notifications and OTP delivery
- Configurable SMTP credentials in `config/constants.php`

## Tech Stack
- Backend: PHP 7.4+ compatible code
- Database: MySQL / MariaDB
- Frontend: HTML5, CSS3, JavaScript, Bootstrap
- Email: SMTP via PHPMailer
- Dependencies: PHPMailer shipped in `PHPMailer/`

## Installation

### Prerequisites
- PHP 7.4 or higher
- MySQL 5.7 or higher
- Apache or Nginx web server
- Composer (optional for PHPMailer if upgrading)

### Setup Steps
1. Clone or extract the repository into your web server document root.
2. Open `config/database.php` and update database credentials:
   - `$host`
   - `$username`
   - `$password`
   - `$database`
3. Open `config/constants.php` and update site and email configuration if needed:
   - `SITE_NAME`
   - `SITE_URL`
   - `ADMIN_EMAIL`
   - `UPLOAD_PATH`
   - `SMTP_HOST`
   - `SMTP_PORT`
   - `SMTP_USER`
   - `SMTP_PASS`
4. Create a MySQL database named `jenny_cosmetics_db`.
5. Import the schema from `jenny_cosmetics_db.sql` using phpMyAdmin or CLI:
   ```sql
   SOURCE jenny_cosmetics_db.sql;
   ```
6. Ensure the web server has write permissions where required for session storage and logs.

### Access the application
- Frontend: `http://localhost/jenny_cosmetics`
- Admin: `http://localhost/jenny_cosmetics/admin/login.php`

## Configuration

### `config/constants.php`
Key configuration options:
```php
defined('SITE_NAME') || define('SITE_NAME', "Jenny's Cosmetics & Jewelry");
defined('SITE_URL') || define('SITE_URL', 'http://localhost:82/jenny_cosmetics');
defined('ADMIN_EMAIL') || define('ADMIN_EMAIL', 'admin@jennyscosmetics.com');

defined('UPLOAD_PATH') || define('UPLOAD_PATH', 'assets/images/products/');
defined('MAX_FILE_SIZE') || define('MAX_FILE_SIZE', 5242880); // 5MB

defined('SESSION_TIMEOUT') || define('SESSION_TIMEOUT', 1800); // 30 minutes

defined('DEBUG_MODE') || define('DEBUG_MODE', true);

// SMTP for OTP and notification emails
define('SMTP_HOST', 'smtp.gmail.com');
define('SMTP_PORT', 587);
define('SMTP_USER', 'your-email@gmail.com');
define('SMTP_PASS', 'your-email-password');
```

### `config/database.php`
Configure your MySQL connection here:
```php
$host = 'localhost';
$username = 'root';
$password = '';
$database = 'jenny_cosmetics_db';
```

### Admin SMTP Settings
The admin panel includes SMTP settings that can be updated from `admin/settings.php`.
This allows sending OTP and notification emails through your preferred SMTP provider.

## Project Structure

```
├── admin/                      # Admin dashboard and management pages
│   ├── add_category.php
│   ├── add_product.php
│   ├── analytics.php
│   ├── backup_database.php
│   ├── categories.php
│   ├── dashboard.php
│   ├── delete_product.php
│   ├── edit_product.php
│   ├── get_category.php
│   ├── get_review.php
│   ├── get_user.php
│   ├── inventory.php
│   ├── login.php
│   ├── logout.php
│   ├── orders.php
│   ├── process_product.php
│   ├── products.php
│   ├── profile.php
│   ├── reports.php
│   ├── reset_password.php
│   ├── reviews.php
│   ├── sales_report.php
│   ├── settings.php
│   ├── setup.php
│   ├── test_password.php
│   ├── toggle_product.php
│   └── users.php
├── assets/                     # Static frontend assets
│   └── images/products/
├── config/                     # Configuration and database connection
│   ├── constants.php
│   └── database.php
├── includes/                   # Shared headers, footers, and auth helpers
│   ├── admin_footer.php
│   ├── admin_header.php
│   ├── auth_check.php
│   ├── footer.php
│   ├── header.php
│   └── session_handler.php
├── PHPMailer/                  # PHPMailer library for SMTP email
├── jenny_cosmetics_db.sql      # Database schema and seed structures
├── index.php                   # Homepage with featured products
├── categories.php              # Category browsing page
├── products.php                # Product listing page
├── product_detail.php          # Product detail page
├── cart.php                    # Shopping cart
├── checkout.php                # Checkout process
├── order_success.php           # Order confirmation page
├── login.php                   # Customer login page
├── login_process.php           # Customer login processing
├── logout.php                  # Customer logout
├── signup.php                  # User registration page
├── process_signup.php          # Signup data handler
├── verify_otp.php              # OTP verification page
├── verify_otp_process.php     # OTP verification handler
├── resend_otp.php              # Resend OTP mechanism
└── debug_otp.php               # OTP debug helper
```

## Features in Detail

### Storefront Experience
- Homepage hero, featured products, and category previews
- Search filters and product detail navigation
- Customer newsletter and contact-friendly layout

### Customer Account Management
- Registration with OTP verification and secure password hashing
- Login, logout, and profile editing
- Order history and order status tracking

### Admin Panel
- Fully featured admin area for product, category, user, order, and review management
- Product status toggling and inventory views
- Sales reports, analytics, and backup utilities
- SMTP email settings and password reset support

### Security Considerations
- Change default credentials before deploying to production
- Use strong MySQL credentials and restrict database access
- Use app-specific SMTP password for Gmail
- Keep `DEBUG_MODE` off in production to avoid exposing sensitive errors
- Ensure permission rules for `assets/` and session data are secure

## Support & Troubleshooting

### Email not sending?
- Verify SMTP credentials in `config/constants.php`
- Confirm the SMTP host and port match your provider
- Use an app password for Gmail instead of your primary account password
- Check `error_log.txt` for SMTP or application errors

### Database connection issues?
- Ensure MySQL is running
- Confirm the database name and credentials in `config/database.php`
- Import `jenny_cosmetics_db.sql` if the schema is missing
- Verify MySQL user permissions and host access

### Admin login problems?
- Confirm admin credentials and admin user record exist in the database
- Clear browser cookies or restart the session
- Check login page debugging output in `admin/login.php` if needed

## License
This project is proprietary software. All rights reserved.

## Contact & Support

For questions, bug reports, or support requests, please contact the developer: muhammadfahad6923@gmail.com team or file an issue in the project repository.

## Version & Updates

**Current Version:** 1.0
**Last Updated:** May 2026
**Built with:** ❤️ by the StockMaster Developer
