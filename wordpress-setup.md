# WordPress Configuration Guide

## WordPress Configuration File (wp-config.php)

Key configurations for UrbanNest Furniture:

```php
// Database Configuration
define('DB_NAME', 'urbannest_db');
define('DB_USER', 'urbannest_user');
define('DB_PASSWORD', 'secure_password_here');
define('DB_HOST', 'localhost');

// Site URL
define('WP_HOME', 'https://urbannest.co.zw');
define('WP_SITEURL', 'https://urbannest.co.zw');

// Security
define('AUTH_KEY', 'unique_auth_key');
define('SECURE_AUTH_KEY', 'unique_secure_auth_key');
define('LOGGED_IN_KEY', 'unique_logged_in_key');
define('NONCE_KEY', 'unique_nonce_key');
define('AUTH_SALT', 'unique_auth_salt');
define('SECURE_AUTH_SALT', 'unique_secure_auth_salt');
define('LOGGED_IN_SALT', 'unique_logged_in_salt');
define('NONCE_SALT', 'unique_nonce_salt');

// Performance
define('WP_MEMORY_LIMIT', '256M');
define('WP_MAX_MEMORY_LIMIT', '512M');

// Database Optimization
define('AUTOMATIC_UPDATER_DISABLED', false);
define('WP_AUTO_UPDATE_CORE', true);
```

## Theme Setup (Astra + Elementor)

### Theme Customization

1. **Colors**
   - Primary Color: #8B6F47 (Wood Brown)
   - Secondary Color: #000000 (Black)
   - Accent Color: #FFFFFF (White)

2. **Typography**
   - Headings: Playfair Display (Serif)
   - Body: Poppins (Sans-serif)

3. **Header Settings**
   - Logo placement: Left
   - Menu alignment: Center
   - Sticky header: Enable
   - Header width: Full width

4. **Footer Settings**
   - Footer layout: 4 columns
   - Footer width: Full width
   - Background color: #000000

## WooCommerce Configuration

### Product Settings

```
Settings > Products > Display
- Shop page display: Grid
- Products per page: 12
- Default product sorting: Newest
```

### Payment Gateways

1. **Manual Payments**
   - Bank transfer
   - Pay on delivery
   - WhatsApp payment requests

2. **Future: Online Payments**
   - Stripe
   - PayPal
   - Zimbabwean payment providers

### Shipping Configuration

```
Settings > Shipping
- Shipping method: Manual
- Shipping cost: Calculate per product
- Delivery areas: Harare, Bulawayo, Other locations
```

### Tax Settings

```
Settings > Tax
- Tax status: Taxable/Non-taxable (based on requirements)
- Tax rate: Configure as per Zimbabwe requirements
```

## Plugin Configurations

### 1. Elementor Pro

**Settings:**
- Page builder CSS output: File
- Lightbox: Enabled
- Dynamic content: Enabled

### 2. WooCommerce

**General Settings:**
```
- Store location: Zimbabwe
- Currency: USD
- Measurement unit: Metric
- Sell to specific countries: Enable
```

### 3. Rank Math SEO

**General Settings:**
```
- Knowledge Graph: Organization
- Organization name: UrbanNest Furniture
- Organization URL: https://urbannest.co.zw
- Logo: Upload logo
- Social profiles:
  - Facebook: https://facebook.com/urbannest
  - Instagram: https://instagram.com/urbannest.furniture
  - TikTok: https://tiktok.com/@urbannest
```

**Homepage Settings:**
```
- Title: UrbanNest Furniture | Modern Furniture For Modern Living
- Meta description: Affordable quality furniture for homes, offices and apartments in Zimbabwe
- Focus keyword: modern furniture Zimbabwe
```

### 4. Click to Chat (WhatsApp)

**Configuration:**
```
- WhatsApp number: +263 777 000 000
- Position: Bottom Right
- Button color: #25D366
- Button text: WhatsApp Us
- Default message: "Hello, I would like to inquire about this furniture item."
```

### 5. Wordfence Security

**Settings:**
- Firewall protection: Enable
- Real-time vulnerability database: Enable
- 2-Factor authentication: Optional
- Login security: Enable
- Advanced security options: Configure as needed

### 6. LiteSpeed Cache

**Performance:**
```
- Cache browser: Enable
- Cache timeout: 86400 seconds (24 hours)
- Minify CSS: Enable
- Minify JavaScript: Enable
- Lazy load images: Enable
```

### 7. Smush

**Image Optimization:**
- Bulk optimize: Run weekly
- Auto-compress: Enable
- Strip metadata: Enable
- WebP conversion: Enable

## Backup Strategy

1. **Automated Backups**
   - Daily backups using UpdraftPlus or BackWPup
   - Store to cloud (Google Drive, Dropbox, AWS S3)

2. **Manual Backups**
   - Monthly full backup
   - Store locally
   - Version control with Git

## Database Optimization

```sql
-- Optimize database tables
OPTIMIZE TABLE wp_posts;
OPTIMIZE TABLE wp_postmeta;
OPTIMIZE TABLE wp_terms;
OPTIMIZE TABLE wp_comments;
```

## Security Hardening

1. **wp-config.php Security**
   - Move wp-config.php outside web root (if possible)
   - Set proper file permissions: 600

2. **File Permissions**
   - Directories: 755
   - Files: 644
   - wp-config.php: 600

3. **SSL Certificate**
   - Install free SSL (Let's Encrypt)
   - Force HTTPS
   - Enable HSTS

4. **User Security**
   - Remove default "admin" username
   - Use strong passwords
   - Limit login attempts
   - Enable 2FA

## Performance Optimization

1. **Database Optimization**
   - Remove unused plugins
   - Optimize images
   - Enable caching

2. **Server Optimization**
   - Enable GZIP compression
   - Leverage browser caching
   - Minimize redirects
   - Use CDN

3. **Content Optimization**
   - Lazy load images
   - Minify CSS/JS
   - Remove unused CSS
   - Defer non-critical JavaScript

## Maintenance Schedule

**Daily:**
- Monitor uptime
- Check for errors

**Weekly:**
- Review traffic
- Backup database
- Update security logs

**Monthly:**
- Test backups
- Review performance metrics
- Update plugins/theme
- Optimize database

**Quarterly:**
- Security audit
- Performance review
- SEO audit
- Customer feedback analysis
