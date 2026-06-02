# Deployment Guide - UrbanNest Furniture Website

## Pre-Deployment Checklist

### Development Phase
- [ ] All pages created and tested
- [ ] All products uploaded with images
- [ ] All links tested
- [ ] Contact forms tested
- [ ] WhatsApp integration tested
- [ ] Mobile responsiveness verified
- [ ] Speed optimization completed
- [ ] SEO meta tags added
- [ ] Analytics configured

### Security Phase
- [ ] SSL certificate installed
- [ ] Security plugins activated
- [ ] Firewall configured
- [ ] Backup system tested
- [ ] Database secured
- [ ] User permissions set
- [ ] Admin account renamed
- [ ] Strong passwords set

### Performance Phase
- [ ] Cache enabled
- [ ] Images optimized
- [ ] CSS/JS minified
- [ ] Database optimized
- [ ] CDN configured (optional)
- [ ] Load time tested (<3 seconds)
- [ ] Google PageSpeed tested

## Deployment Steps

### Step 1: Domain & Hosting Setup

1. **Register Domain**
   - Registrar: Namecheap, Hostinger, or Liquid.net
   - Domain: urbannest.co.zw (or your choice)
   - Registration period: 1-3 years
   - Privacy: Enable WHOIS privacy

2. **Purchase Hosting**
   - Plan: Premium WordPress hosting
   - Storage: Minimum 10GB SSD
   - Bandwidth: Unlimited
   - Email accounts: Minimum 5
   - SSL: Free included

3. **Configure Nameservers**
   - Get nameservers from hosting provider
   - Update at domain registrar
   - Wait 24-48 hours for propagation

### Step 2: WordPress Installation

1. **Access Hosting Control Panel**
   - Log in to cPanel or hosting dashboard

2. **Install WordPress**
   - Use one-click installer
   - Or manually upload WordPress files

3. **Initial WordPress Setup**
   - Run wp-admin setup wizard
   - Set site title: UrbanNest Furniture
   - Create admin account
   - Configure basic settings

### Step 3: Theme & Plugin Installation

1. **Install Theme**
   - Go to Appearance > Themes
   - Search and install Astra
   - Activate Astra theme

2. **Install Essential Plugins**
   ```
   - Elementor (Page Builder)
   - WooCommerce (E-commerce)
   - Click to Chat (WhatsApp)
   - Rank Math (SEO)
   - Wordfence (Security)
   - LiteSpeed Cache (Performance)
   - Smush (Image Optimization)
   ```

3. **Configure Plugins**
   - Follow plugin-specific setup wizards
   - Configure as per wordpress-setup.md

### Step 4: Content Migration

1. **Import Demo Content (Optional)**
   - Theme may provide demo
   - Helps with initial setup

2. **Add Your Content**
   - Create pages (About, Products, Gallery, Contact)
   - Upload product images
   - Add product details
   - Set up categories

3. **Design with Elementor**
   - Edit pages with Elementor
   - Create homepage layout
   - Design product pages
   - Customize footer

### Step 5: Configuration & Integration

1. **WhatsApp Setup**
   - Install Click to Chat
   - Add business WhatsApp number
   - Test WhatsApp button

2. **SEO Configuration**
   - Install Rank Math
   - Connect Google Search Console
   - Configure sitemap
   - Add robots.txt

3. **Email Setup**
   - Configure contact form emails
   - Set up notification emails
   - Test email delivery

4. **Analytics**
   - Set up Google Analytics
   - Install tracking code
   - Create conversion goals

### Step 6: Testing

1. **Functionality Testing**
   - Test all links
   - Test contact forms
   - Test WhatsApp integration
   - Test product filters
   - Test cart (if applicable)

2. **Mobile Testing**
   - Test on iPhone
   - Test on Android
   - Test tablet view
   - Check responsive design

3. **Performance Testing**
   - Check page load speed
   - Use GTmetrix
   - Use Google PageSpeed Insights
   - Aim for <3 second load time

4. **Browser Testing**
   - Chrome
   - Firefox
   - Safari
   - Edge

5. **Security Testing**
   - SSL certificate working
   - HTTPS enforced
   - No security warnings
   - Firewall active

### Step 7: Launch

1. **Final Checks**
   - All tests passed
   - Backups configured
   - Monitoring set up
   - Support contacts ready

2. **Go Live**
   - Set homepage in WordPress
   - Enable search engine indexing
   - Submit sitemap to Google
   - Verify in Google Search Console

3. **Monitor First 24 Hours**
   - Check for errors
   - Monitor traffic
   - Monitor performance
   - Be ready to troubleshoot

## Post-Deployment

### Day 1-7
- Monitor website performance
- Fix any issues immediately
- Gather user feedback
- Optimize as needed

### Week 2-4
- Publish fresh content
- Start marketing campaigns
- Optimize SEO
- Build social media presence

### Month 2-3
- Analyze performance
- Gather customer feedback
- Plan enhancements
- Start Phase 2 features

## Rollback Plan

If issues occur after launch:

1. **Immediate Actions**
   - Restore from latest backup
   - Disable problematic plugin
   - Check error logs
   - Notify users if needed

2. **Investigation**
   - Review error logs
   - Check recent changes
   - Test locally
   - Document issue

3. **Resolution**
   - Fix issue
   - Test thoroughly
   - Re-deploy
   - Monitor

## Monitoring & Maintenance

### Daily Monitoring
- Website uptime
- Error logs
- Security alerts

### Weekly Maintenance
- Plugin updates
- Theme updates
- WordPress updates
- Database backup

### Monthly Maintenance
- Database optimization
- Cache clearing
- Security audit
- Performance review

## Support & Troubleshooting

### Common Issues

**Issue: Slow website**
- Solution: Clear cache, optimize images, check hosting

**Issue: Contact form not sending**
- Solution: Check mail settings, verify SMTP

**Issue: Images not displaying**
- Solution: Check file paths, verify image URLs

**Issue: SSL certificate errors**
- Solution: Reinstall certificate, clear browser cache

**Issue: WhatsApp button not showing**
- Solution: Verify plugin active, clear cache, check phone number format

## Resources

- WordPress Support: wordpress.org/support
- WooCommerce Docs: docs.woocommerce.com
- Elementor Academy: elementor.com/academy
- Rank Math Help: rankmath.com/support
- Astra Theme Support: wpastra.com/support

## Contact Information

For deployment support, contact:
- Technical Support: support@urbannest.co.zw
- WhatsApp: +263 777 000 000
- Email: info@urbannest.co.zw
