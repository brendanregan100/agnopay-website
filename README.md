# Agnopay Landing Page - Deployment Package

This package contains all files needed to deploy the Agnopay landing page.

## 📁 Folder Structure

```
agnopay-website-deploy/
├── index.html                          # Main landing page
├── assets/
│   └── images/
│       ├── Agnopay screengrab.png     # Hero section screenshot
│       └── demo.gif                    # Case study demo GIF
└── README.md                           # This file
```

## 🚀 Deployment Options

### Option 1: Static Hosting Services (Recommended)

Upload all files to any of these services:

**Netlify** (Free, Easiest)
1. Go to https://app.netlify.com/drop
2. Drag and drop the entire `agnopay-website-deploy` folder
3. Your site will be live instantly with a URL like `https://random-name.netlify.app`
4. Optional: Configure custom domain in settings

**Vercel** (Free)
1. Install Vercel CLI: `npm i -g vercel`
2. Navigate to this folder: `cd agnopay-website-deploy`
3. Run: `vercel`
4. Follow prompts to deploy

**GitHub Pages** (Free)
1. Create a new repository on GitHub
2. Push these files to the repository
3. Go to Settings → Pages
4. Select branch and folder, save
5. Site will be live at `https://yourusername.github.io/repo-name`

### Option 2: Traditional Web Hosting

Upload all files via FTP/SFTP to your web host:
1. Connect to your hosting account via FTP
2. Upload all files to your `public_html` or `www` directory
3. Maintain the folder structure (keep `assets/images/` intact)

### Option 3: Local Testing

To test locally before deployment:

```bash
# Using Python (Python 3)
python3 -m http.server 8000

# Using Node.js
npx serve

# Using PHP
php -S localhost:8000
```

Then open http://localhost:8000/index.html in your browser.

## 🔧 Configuration

### Updating Content

The site is a single-page React application. To update content:
1. Open `index.html` in a text editor
2. Find the section you want to edit (marked with comments like `{/* Hero Section */}`)
3. Update the text or styling
4. Save and re-deploy

### Contact Form

The contact form currently displays a success message but doesn't send emails. To make it functional:

1. **Use a form service** like:
   - Formspree: https://formspree.io
   - Basin: https://usebasin.com
   - Netlify Forms (if using Netlify)

2. Update the form in `index.html`:
```javascript
// Replace the handleContactSubmit function with your form service endpoint
const handleContactSubmit = async (e) => {
    e.preventDefault();
    // Add your form service logic here
};
```

### Adding Analytics

To add Google Analytics, insert before `</head>`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

## 📱 Features

- ✅ Fully responsive (mobile, tablet, desktop)
- ✅ React 18 with Tailwind CSS
- ✅ Smooth scroll navigation
- ✅ Mobile hamburger menu
- ✅ Social media links
- ✅ Contact form UI
- ✅ Case study with metrics
- ✅ Recognition section with external links

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 Technical Details

- **Framework**: React 18 (via CDN)
- **Styling**: Tailwind CSS (via CDN)
- **No build process required** - everything works directly in the browser
- **No dependencies to install** - all libraries loaded via CDN

## 🔗 Important Links Referenced

- Twitter: https://x.com/LatinumAI
- LinkedIn: https://www.linkedin.com/company/latinum-ai/
- YouTube: https://www.youtube.com/@LatinumAgenticCommerce
- GitHub: https://github.com/Latinum-Agentic-Commerce
- Solana Article: https://latinumai.substack.com/p/latinum-wins-1st-prize-at-solana
- NDRC Article: https://www.ndrc.ie/news/ndrc-launches-pre-accelerator-programme-cohort-3/

## 💡 Tips

1. **Custom Domain**: Most hosting services allow you to configure a custom domain (e.g., agnopay.com)
2. **SSL Certificate**: Ensure your hosting provides HTTPS (most free services include this)
3. **Image Optimization**: The images are relatively large. Consider optimizing them for faster loading
4. **SEO**: Add a `<meta name="description">` tag in the `<head>` section for better SEO

## 📞 Support

For questions about deployment or customization, refer to your hosting provider's documentation.

---

© 2025 Agnopay. All rights reserved.
