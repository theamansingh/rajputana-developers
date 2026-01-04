# Rajputana Earthmovers and Developers Private Limited - Website

A modern, responsive static website for Rajputana Earthmovers and Developers Private Limited, designed to be hosted on GitHub Pages.

## Features

- 🎨 Modern, clean design with professional aesthetics
- 📱 Fully responsive - works on all devices (desktop, tablet, mobile)
- ⚡ Fast loading with optimized static assets
- 🧭 Easy navigation with smooth scrolling
- 📧 Contact form (ready for integration with form services)
- ♿ Accessible design following best practices
- 🌐 SEO-friendly structure

## Pages

- **Home** (`index.html`) - Hero section, company overview, key features, and services preview
- **About Us** (`about.html`) - Company story, mission, vision, and core values
- **Services** (`services.html`) - Detailed information about all services offered
- **Contact** (`contact.html`) - Contact information and inquiry form

## File Structure

```
RajputanaStaticSite/
├── index.html          # Home page
├── about.html          # About Us page
├── services.html       # Services page
├── contact.html        # Contact page
├── styles.css          # Main stylesheet
├── script.js           # JavaScript for interactivity
├── images/             # Images folder
│   └── logo.png        # Company logo (save your logo here)
└── README.md           # This file
```

## Adding Your Logo

1. Save your company logo image as `logo.png` (or `logo.jpg`, `logo.svg`, etc.)
2. Place it in the `images/` folder
3. If using a different filename or format, update the `src` attribute in all HTML files:
   - `index.html` (header logo)
   - `about.html` (header logo and company image)
   - `services.html` (header logo)
   - `contact.html` (header logo)

## Hosting on GitHub Pages

### Method 1: Using GitHub Web Interface

1. **Create a new repository** on GitHub
   - Go to [GitHub](https://github.com) and sign in
   - Click the "+" icon in the top right and select "New repository"
   - Name it (e.g., `rajputana-earthmovers-website`)
   - Make it public (required for free GitHub Pages)
   - Click "Create repository"

2. **Upload files**
   - In your new repository, click "uploading an existing file"
   - Drag and drop all files from this folder (index.html, about.html, services.html, contact.html, styles.css, script.js)
   - Add a commit message and click "Commit changes"

3. **Enable GitHub Pages**
   - Go to your repository settings
   - Scroll down to "Pages" in the left sidebar
   - Under "Source", select "Deploy from a branch"
   - Choose "main" (or "master") branch and "/ (root)" folder
   - Click "Save"
   - Your site will be available at: `https://YOUR_USERNAME.github.io/REPOSITORY_NAME`

### Method 2: Using Git Command Line

1. **Initialize Git repository** (if not already done)
   ```bash
   git init
   ```

2. **Add all files**
   ```bash
   git add .
   ```

3. **Commit files**
   ```bash
   git commit -m "Initial commit - Rajputana Earthmovers website"
   ```

4. **Add remote repository**
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/REPOSITORY_NAME.git
   ```

5. **Push to GitHub**
   ```bash
   git branch -M main
   git push -u origin main
   ```

6. **Enable GitHub Pages** (follow steps from Method 1, step 3)

## Customization

### Updating Contact Information

Edit the contact details in:
- `contact.html` - Update email, phone, and address
- `index.html`, `about.html`, `services.html` - Update footer contact info

### Changing Colors

Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #1a5f3f;      /* Main brand color */
    --primary-dark: #0f3d28;       /* Darker shade */
    --primary-light: #2d8f5f;      /* Lighter shade */
    --secondary-color: #d4af37;     /* Accent color */
}
```

### Adding Images

Replace placeholder images by:
1. Adding images to an `images/` folder
2. Updating the `src` attributes in HTML files
3. For the hero section, you can add a background image in `styles.css`

### Google Maps Embed

The contact page includes a Google Maps embed. To get the proper embed code:

1. Visit your Google Maps location: https://maps.app.goo.gl/BL4i7b6hfinKTGaa8
2. Click the **"Share"** button
3. Select the **"Embed a map"** tab
4. Copy the `src` URL from the iframe code
5. Replace the `src` attribute in the iframe in `contact.html` (around line 147)

The current embed uses a placeholder - replace it with the actual embed code from Google Maps for the map to display correctly.

### Contact Form Integration

The contact form currently shows a success message. To make it functional, integrate with:
- **Formspree**: Add `action="https://formspree.io/f/YOUR_FORM_ID"` and `method="POST"` to the form
- **Netlify Forms**: Add `netlify` attribute to the form
- **EmailJS**: Use their JavaScript SDK
- **Custom backend**: Point the form to your API endpoint

Update the form submission handler in `script.js` accordingly.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

© 2024 Rajputana Earthmovers and Developers Private Limited. All rights reserved.

## Support

For questions or issues with the website, please contact the development team or refer to [GitHub Pages documentation](https://docs.github.com/en/pages).

---

**Note**: Remember to update placeholder content (phone numbers, email addresses, addresses) with actual company information before going live.

