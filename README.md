# Michael Joseph O'Keeffe – Basketball Portfolio

A professional multi-page website showcasing Michael O'Keeffe's basketball career, skills, stats, and recruiting information. Built with clean, modern design and optimized for sharing with coaches and scouts.

## 🏀 Features

- **Multi-Page Website**
  - Home (Hero Portfolio Page)
  - Timeline (Career Milestones & Journey)
  - Schedule (Training & Game Schedule)
  - Stats (Performance Metrics & Athleticism)
  - Contact (Inquiry Form for Coaches)

- **Design Elements**
  - Responsive design (works on desktop, tablet, mobile)
  - Heritage celebration (Irish 🇮🇪 & Portuguese 🇵🇹)
  - Professional branding: "Built in the Storm"
  - Smooth animations and interactions
  - Mobile-first approach

- **Easy Customization**
  - All content is in clean HTML files
  - Centralized CSS styling
  - Easy to update stats, timelines, and contact info

## 📁 Project Structure

```
MJOK Basketball/
├── index.html                 # Main homepage
├── css/
│   └── main.css              # All styles (shared across pages)
├── pages/
│   ├── timeline.html         # Career milestones
│   ├── schedule.html         # Training schedule
│   ├── stats.html            # Performance stats
│   └── contact.html          # Contact form for coaches
├── assets/
│   └── images/               # Image folder (see instructions below)
└── README.md                 # This file
```

## 📸 Image Setup Instructions

Before deploying, you'll need to add images to the `assets/images/` folder. Create these images:

**Required Images:**
- `hero-photo.jpg` – Main hero section photo (recommended: high-quality portrait)
- `strip-1.jpg`, `strip-2.jpg`, `strip-3.jpg` – Photo strip (game moments, training, etc.)
- `heritage-ie.jpg` – Irish heritage photo
- `heritage-pt.jpg` – Portuguese heritage photo
- `heritage-family.jpg` – Family photo
- `character-photo.jpg` – Character section photo
- `mosaic-main.jpg` – Large mosaic photo
- `mosaic-side1.jpg`, `mosaic-side2.jpg` – Side mosaic photos
- `timeline-1.jpg` through `timeline-5.jpg` – Timeline photos (career progression)

**Image Requirements:**
- Minimum width: 800px
- Format: JPG or PNG
- Optimize for web (compress for faster loading)
- All photos should be high-quality and professionally shot

## 🚀 Deployment Instructions

### Option 1: GitHub Pages (Free & Easy)

1. **Create GitHub Repository**
   ```bash
   # Initialize git in the project folder
   git init
   git add .
   git commit -m "Initial commit: Michael O'Keeffe basketball portfolio"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/mjok-basketball.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Settings → Pages
   - Select "main" branch as source
   - Your site will be live at: `https://YOUR-USERNAME.github.io/mjok-basketball`

3. **Custom Domain (Optional)**
   - In Settings → Pages, add your custom domain
   - Update your domain DNS settings to point to GitHub Pages

### Option 2: Traditional Web Hosting

1. Upload all files to your web host via FTP or control panel
2. Ensure the folder structure matches the local setup
3. Access via your domain name

### Option 3: Local Testing

1. Open `index.html` in your browser
2. Navigate through all pages to test functionality
3. Check mobile responsiveness

## 📝 How to Update Content

### Update Hero Section Text
Edit `index.html` → Find the `<h1>` and `<p>` tags with Michael's name and tagline

### Update Stats
Edit `pages/stats.html` → Update the numbers in the skill cards

### Update Schedule
Edit `pages/schedule.html` → Modify the training grid section

### Update Timeline
Edit `pages/timeline.html` → Add/modify `.tl-story-item` sections

### Update Contact Info
Edit `pages/contact.html` → Change email, phone, and social links

### Update Colors
Edit `css/main.css` → Modify `:root` CSS variables:
```css
:root {
  --black: #0a0a0a;
  --white: #f5f0e8;
  --gold: #c9a84c;      /* Change primary color here */
  --green: #1a3a2a;     /* Change secondary color here */
  /* ... etc ... */
}
```

## 🎨 Design Notes

- **Color Scheme:**
  - Gold (#c9a84c) – Primary accent
  - Green (#1a3a2a) – Secondary accent
  - Black (#0a0a0a) – Dark background
  - White (#f5f0e8) – Light text

- **Typography:**
  - Headlines: "Bebas Neue" (bold, uppercase)
  - Body: "Barlow" (clean, readable)
  - Accents: "DM Mono" (technical feel)
  - Serif: "Playfair Display" (elegant highlights)

## 📱 Mobile Responsiveness

The site is fully responsive and looks great on:
- Desktop (1920px and above)
- Tablet (768px - 1024px)
- Mobile (320px - 767px)

## ✅ Testing Checklist

- [ ] All external links work
- [ ] Images load properly
- [ ] Navigation between pages works
- [ ] Form submission works (contact page)
- [ ] Mobile view looks good
- [ ] All text reads clearly
- [ ] No broken links
- [ ] Page load speed is acceptable

## 🔧 Optional Enhancements

Consider adding:
- **Video Highlights** – Embed game highlights or training videos
- **Testimonials** – Quotes from coaches, teammates, or trainers
- **Recruiting Profile** – Height, weight, positions, athletic metrics
- **Blog** – Updates on tournaments, training, mindset
- **Social Feed Integration** – Pull recent Instagram posts
- **Newsletter Signup** – Email list for updates
- **Live Stats** – Connect to live game statistics
- **PDF Download** – Downloadable recruitment packet

## 📧 Contact & Updates

For questions or updates to this portfolio:
- Email: michael@example.com (update in pages/contact.html)
- Social: Update links in footer of all pages

---

**Built in the Storm** – Excellence through resilience, one day at a time.

🇮🇪 🇵🇹
