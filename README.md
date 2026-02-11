# Bhargav Nimavat - Portfolio Website

A modern, high-performance portfolio website showcasing projects, skills, and professional experience.

## 🚀 Features

- **Brutalist-Modern Design**: Unique aesthetic combining brutalist elements with smooth animations
- **Fully Responsive**: Optimized for all devices from mobile to desktop
- **Smooth Animations**: Scroll-triggered animations and micro-interactions
- **Performance Optimized**: Fast loading times with lazy loading and optimized assets
- **Interactive Elements**: Custom cursor, parallax effects, and engaging hover states
- **Downloadable Resume**: One-click resume download functionality

## 📁 Project Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # Complete styling with animations
├── script.js           # Interactive functionality
├── profile.jpg         # Profile photo
├── resume.pdf          # Downloadable resume
└── README.md          # This file
```

## 🛠️ Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with custom properties, grid, flexbox, and animations
- **JavaScript**: Vanilla JS for interactivity (no dependencies)
- **Google Fonts**: Antonio, JetBrains Mono, and Manrope

## 📦 Deployment to Vercel

### Method 1: Using Vercel CLI (Recommended)

1. **Install Vercel CLI**:
   ```bash
   npm i -g vercel
   ```

2. **Navigate to your project folder**:
   ```bash
   cd portfolio
   ```

3. **Deploy**:
   ```bash
   vercel
   ```

4. **Follow the prompts**:
   - Link to existing project or create new one
   - Set up project settings (defaults are usually fine for static sites)
   - Deploy!

5. **For production deployment**:
   ```bash
   vercel --prod
   ```

### Method 2: Using Vercel Dashboard

1. **Go to [Vercel](https://vercel.com)**

2. **Sign up/Login** with GitHub, GitLab, or Bitbucket

3. **Click "Add New Project"**

4. **Import Git Repository** (if you have it on GitHub) OR **Upload files manually**:
   - Click "Browse" and select all files
   - Or drag and drop the entire folder

5. **Configure Project**:
   - Project Name: `bhargav-portfolio` (or your choice)
   - Framework Preset: Other (for static HTML)
   - Root Directory: `./`
   - Build Settings: Leave empty for static site

6. **Click "Deploy"**

7. **Wait for deployment** (usually takes 30-60 seconds)

8. **Your site is live!** You'll get a URL like: `your-project.vercel.app`

### Method 3: GitHub Integration (Best for Version Control)

1. **Create a GitHub repository**

2. **Push your code**:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/portfolio.git
   git push -u origin main
   ```

3. **Connect to Vercel**:
   - Go to [Vercel Dashboard](https://vercel.com/dashboard)
   - Click "Add New Project"
   - Import from GitHub
   - Select your repository
   - Click "Deploy"

4. **Automatic deployments**: Now every push to main branch auto-deploys!

## 🔧 Customization

### Update Personal Information

Edit `index.html` and update:
- Contact information (email, phone)
- LinkedIn profile URL
- Project details and links
- Skills and technologies

### Modify Colors

Edit CSS variables in `styles.css`:
```css
:root {
    --accent-primary: #00ff88;    /* Change primary accent color */
    --accent-secondary: #0066ff;   /* Change secondary accent color */
    /* ... other variables */
}
```

### Add New Projects

In `index.html`, duplicate a `.project-card` div and update:
- Project title
- Description
- Technologies used
- Links

### Change Fonts

Update Google Fonts import in `index.html` and CSS variables in `styles.css`:
```css
--font-display: 'YourDisplayFont', sans-serif;
--font-body: 'YourBodyFont', sans-serif;
```

## 📱 Responsive Breakpoints

- Desktop: 1024px+
- Tablet: 768px - 1023px
- Mobile: < 768px
- Small Mobile: < 480px

## ⚡ Performance Tips

1. **Optimize Images**: Compress images before uploading
2. **Use WebP Format**: Convert images to WebP for better compression
3. **Minimize CSS/JS**: Use minification tools for production
4. **Enable Caching**: Vercel handles this automatically

## 🎨 Design Philosophy

This portfolio follows a **brutalist-modern** aesthetic:
- Bold typography with Antonio display font
- High contrast color scheme (dark background with neon accents)
- Geometric layouts with intentional asymmetry
- Smooth animations that enhance (not distract)
- Minimal but impactful visual elements

## 📄 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🐛 Troubleshooting

### Resume not downloading?
- Ensure `resume.pdf` is in the root directory
- Check file name matches exactly in `script.js`

### Animations not working?
- Clear browser cache
- Check browser console for JavaScript errors
- Ensure JavaScript is enabled

### Images not showing?
- Verify image paths in HTML
- Check file names match exactly (case-sensitive)
- Ensure images are in the correct directory

## 📞 Support

For issues or questions:
- Email: bhargavnimavat305@gmail.com
- Create an issue in the GitHub repository

## 📝 License

This portfolio template is open source. Feel free to use it for your own portfolio!

## 🎯 Future Enhancements

- [ ] Add contact form with backend integration
- [ ] Implement dark/light mode toggle
- [ ] Add blog section
- [ ] Create case studies for projects
- [ ] Add testimonials section
- [ ] Integrate Google Analytics

---

**Built with ❤️ by Bhargav Nimavat**

Designed for speed, accessibility, and visual impact.
