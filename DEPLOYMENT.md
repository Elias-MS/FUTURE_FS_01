# Deployment Guide

This guide will help you deploy your portfolio website to various hosting platforms.

## Table of Contents
1. [GitHub Pages (Frontend Only)](#github-pages)
2. [Netlify (Recommended for Static)](#netlify)
3. [Vercel (Best for Full Stack)](#vercel)
4. [Heroku (Full Stack)](#heroku)
5. [Render (Full Stack)](#render)

---

## Prerequisites for All Deployments

1. Create a GitHub account if you don't have one
2. Install Git on your computer
3. Create a GitHub repository named `FUTURE_FS_01`

---

## GitHub Pages (Frontend Only)

Best for: Static portfolio without backend features

### Steps:

1. **Prepare for deployment**
   ```bash
   # Make sure you're in the project directory
   cd FUTURE_FS_01
   ```

2. **Initialize Git (if not done)**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Portfolio website"
   ```

3. **Create repository on GitHub**
   - Go to github.com and create a new repository named `FUTURE_FS_01`
   - Don't initialize with README (you already have files)

4. **Push to GitHub**
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/FUTURE_FS_01.git
   git branch -M main
   git push -u origin main
   ```

5. **Enable GitHub Pages**
   - Go to repository Settings
   - Scroll to "Pages" section
   - Select source: main branch
   - Click Save

6. **Access your site**
   - Your site will be live at: `https://YOUR_USERNAME.github.io/FUTURE_FS_01/`

### Note:
- Backend features (contact form with Node.js) won't work on GitHub Pages
- Use EmailJS or Formspree for contact form (see script-without-backend.js)

---

## Netlify

Best for: Fast deployment with CI/CD and serverless functions

### Method 1: Drag and Drop (Easiest)

1. **Go to [Netlify](https://www.netlify.com/)**
2. Sign up or log in
3. Click "Add new site" > "Deploy manually"
4. Drag and drop your project folder
5. Your site is live!

### Method 2: GitHub Integration (Recommended)

1. **Push code to GitHub** (see GitHub Pages steps 1-4)

2. **Deploy on Netlify**
   - Go to netlify.com and log in
   - Click "Add new site" > "Import an existing project"
   - Choose GitHub and authorize
   - Select your `FUTURE_FS_01` repository
   
3. **Configure build settings**
   - Build command: (leave empty for static site)
   - Publish directory: `.` (root directory)
   - Click "Deploy site"

4. **Configure environment variables** (if using backend)
   - Go to Site settings > Environment variables
   - Add your `.env` variables:
     - `EMAIL_USER`
     - `EMAIL_PASSWORD`
     - etc.

5. **Custom domain** (optional)
   - Go to Domain settings
   - Add custom domain
   - Follow DNS configuration instructions

### Netlify Functions (for contact form)
Create `netlify/functions/contact.js`:
```javascript
const nodemailer = require('nodemailer');

exports.handler = async (event) => {
  if (event.httpMethod !== 'POST') {
    return { statusCode: 405, body: 'Method Not Allowed' };
  }

  const { name, email, subject, message } = JSON.parse(event.body);
  
  // Your nodemailer code here
  
  return {
    statusCode: 200,
    body: JSON.stringify({ success: true })
  };
};
```

---

## Vercel

Best for: Next.js and Node.js applications with serverless functions

### Steps:

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Deploy from command line**
   ```bash
   cd FUTURE_FS_01
   vercel
   ```

3. **Follow the prompts**
   - Set up and deploy? Yes
   - Which scope? (your account)
   - Link to existing project? No
   - Project name: FUTURE_FS_01
   - Directory: ./
   - Override settings? No

4. **Configure environment variables**
   ```bash
   vercel env add EMAIL_USER
   vercel env add EMAIL_PASSWORD
   ```

5. **Deploy to production**
   ```bash
   vercel --prod
   ```

### Alternative: Vercel Dashboard

1. Go to [vercel.com](https://vercel.com/)
2. Import from GitHub
3. Select your repository
4. Configure settings
5. Deploy

---

## Heroku

Best for: Full-stack applications with continuous deployment

### Steps:

1. **Install Heroku CLI**
   - Download from [heroku.com](https://devcenter.heroku.com/articles/heroku-cli)

2. **Login to Heroku**
   ```bash
   heroku login
   ```

3. **Create Heroku app**
   ```bash
   cd FUTURE_FS_01
   heroku create your-portfolio-name
   ```

4. **Configure environment variables**
   ```bash
   heroku config:set EMAIL_USER=your.email@gmail.com
   heroku config:set EMAIL_PASSWORD=your-app-password
   heroku config:set NODE_ENV=production
   ```

5. **Create Procfile** (if not exists)
   ```bash
   echo "web: node server.js" > Procfile
   ```

6. **Deploy to Heroku**
   ```bash
   git add .
   git commit -m "Deploy to Heroku"
   git push heroku main
   ```

7. **Open your app**
   ```bash
   heroku open
   ```

### Troubleshooting Heroku:
```bash
# View logs
heroku logs --tail

# Restart dynos
heroku restart

# Check app status
heroku ps
```

---

## Render

Best for: Modern alternative to Heroku with free tier

### Steps:

1. **Go to [render.com](https://render.com/)**
2. Sign up with GitHub
3. Click "New +" > "Web Service"
4. Connect your `FUTURE_FS_01` repository
5. Configure:
   - Name: your-portfolio
   - Environment: Node
   - Build Command: `npm install`
   - Start Command: `npm start`
   - Instance Type: Free
6. Add environment variables:
   - Click "Environment"
   - Add `EMAIL_USER`, `EMAIL_PASSWORD`, etc.
7. Click "Create Web Service"

---

## Custom Domain Setup

### For Netlify:
1. Go to Domain settings
2. Add custom domain
3. Configure DNS:
   ```
   Type: A
   Name: @
   Value: 75.2.60.5
   
   Type: CNAME
   Name: www
   Value: your-site.netlify.app
   ```

### For Vercel:
1. Go to Project Settings > Domains
2. Add your domain
3. Configure DNS as instructed

### For Heroku:
1. Add domain: `heroku domains:add www.yourdomain.com`
2. Configure DNS:
   ```
   Type: CNAME
   Name: www
   Value: your-app-name.herokuapp.com
   ```

---

## SSL Certificate

All platforms mentioned provide free SSL certificates automatically:
- Netlify: Auto SSL (Let's Encrypt)
- Vercel: Auto SSL
- Heroku: Auto SSL on paid dynos
- Render: Free SSL on all plans

---

## Post-Deployment Checklist

- [ ] Test all navigation links
- [ ] Test contact form
- [ ] Verify images load correctly
- [ ] Check mobile responsiveness
- [ ] Test on different browsers
- [ ] Verify SEO meta tags
- [ ] Test email notifications
- [ ] Check performance (Google PageSpeed Insights)
- [ ] Verify SSL certificate
- [ ] Test all external links

---

## Performance Optimization

1. **Optimize images**
   - Use WebP format
   - Compress images (TinyPNG, ImageOptim)
   - Use responsive images

2. **Minify CSS/JS**
   ```bash
   npm install -g minify
   minify css/style.css > css/style.min.css
   minify js/script.js > js/script.min.js
   ```

3. **Enable caching**
   - Add cache headers in server.js
   - Use CDN for static assets

4. **Use CDN**
   - Cloudflare
   - Amazon CloudFront

---

## Monitoring & Analytics

### Add Google Analytics
```html
<!-- Add before </head> in index.html -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Monitoring Tools
- [UptimeRobot](https://uptimerobot.com/) - Monitor uptime
- [Google Search Console](https://search.google.com/search-console) - SEO monitoring
- [Lighthouse](https://developers.google.com/web/tools/lighthouse) - Performance auditing

---

## Troubleshooting Common Issues

### Issue: Contact form not working
- Check environment variables are set
- Verify email credentials
- Check CORS settings
- Review server logs

### Issue: Images not loading
- Check file paths are correct
- Verify images exist in images folder
- Check case sensitivity in filenames

### Issue: CSS not applying
- Clear browser cache
- Check file path in HTML
- Verify CSS file uploaded correctly

### Issue: 500 Server Error
- Check server logs
- Verify all dependencies installed
- Check environment variables
- Review server.js for errors

---

## Need Help?

- Check the [README.md](README.md) for setup instructions
- Review platform-specific documentation
- Check GitHub Issues
- Contact support for your hosting platform

---

**Remember:** Always test your deployment in a staging environment before going live!
