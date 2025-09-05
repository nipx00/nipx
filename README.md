# Al Khaleej - Bricks & Ready-Mix Concrete

A bilingual (Arabic/English) responsive portfolio website for a construction materials business specializing in premium bricks and ready-mix concrete.

## Features

### 🌐 Bilingual Support
- Arabic (RTL) and English (LTR) language toggle
- Complete content translation
- Proper text direction handling

### 📱 Responsive Design
- Mobile-first approach
- Optimized for all screen sizes
- Touch-friendly navigation

### 🏗️ Business Focus
- Premium brick manufacturing
- Ready-mix concrete supply
- Quality testing services
- Fast delivery solutions

### 🎨 Modern Design
- Professional color scheme (Navy Blue, Grey, Gold)
- Smooth animations and transitions
- Clean, modern layout
- SEO-optimized

## File Structure

```
alkhaleej/
├── index.html          # Main HTML file
├── styles.css          # CSS styles with RTL support
├── script.js           # JavaScript functionality
├── logo.svg            # Company logo
└── README.md           # Documentation
```

## Deployment Options

### AWS Amplify Hosting
1. Connect your GitHub repository
2. Build settings: `npm run build` (if using build process)
3. Deploy automatically on push

### AWS S3 + CloudFront
1. Upload files to S3 bucket
2. Enable static website hosting
3. Configure CloudFront for global distribution
4. Set up custom domain (optional)

## Content Sections

1. **Hero Section** - Main banner with company introduction
2. **About Us** - Company mission, values, and statistics
3. **Services** - Six core services including bricks, concrete, delivery
4. **Projects** - Portfolio showcase (placeholder content)
5. **Media Gallery** - Photos and videos with tab navigation
6. **Contact** - Contact form, information, and Google Maps

## Customization

### Adding Real Content
- Replace placeholder images with actual project photos
- Update company information in About section
- Add real project details in Projects section
- Configure Google Maps with actual location

### AWS S3 Integration
- Store media files in S3 buckets
- Update image URLs to S3 paths
- Implement CloudFront for faster delivery

### Language Content
- All text content is stored in `data-en` and `data-ar` attributes
- Easy to modify translations directly in HTML
- Can be extended to use JSON translation files

## Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile browsers (iOS Safari, Chrome Mobile)
- RTL language support

## Performance Features
- Optimized images and assets
- Minimal JavaScript footprint
- CSS animations for smooth interactions
- Lazy loading ready structure

## Contact Information
Update the contact section with:
- Real business address
- Phone numbers
- Email addresses
- Social media links
- Google Maps coordinates