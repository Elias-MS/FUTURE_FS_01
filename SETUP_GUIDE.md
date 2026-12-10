# Quick Setup Guide

This guide will help you get your portfolio website up and running in minutes.

## 🚀 Quick Start (5 Minutes)

### Step 1: Install Node.js
1. Download Node.js from [nodejs.org](https://nodejs.org/)
2. Install it (this also installs npm)
3. Verify installation:
   ```bash
   node --version
   npm --version
   ```

### Step 2: Install Dependencies
Open terminal in the project folder and run:
```bash
npm install
```

### Step 3: Configure Email (Optional)
If you want the contact form to work:

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and add your email:
   ```
   EMAIL_USER=your.email@gmail.com
   EMAIL_PASSWORD=your-app-password
   ```

3. Get Gmail App Password:
   - Go to [Google Account](https://myaccount.google.com/)
   - Security > 2-Step Verification > App passwords
   - Generate password for "Mail"
   - Use that password in `.env`

### Step 4: Customize Your Content
Edit `index.html` and replace:
- "Your Name" with your actual name
- "your.email@example.com" with your email
- Social media links
- Project descriptions
- Skills and experience

### Step 5: Add Your Images
Add these images to the `images/` folder:
- `profile.jpg` (your photo)
- `project1.jpg`, `project2.jpg`, etc. (project screenshots)

### Step 6: Add Your Resume
Add `resume.pdf` to the `files/` folder

### Step 7: Start the Server
```bash
npm start
```

Open browser and go to: `http://localhost:3000`

---

## 📝 Customization Checklist

### Personal Information
- [ ] Name in hero section
- [ ] Professional title
- [ ] Profile picture
- [ ] About me text
- [ ] Contact email
- [ ] Phone number
- [ ] Location
- [ ] Social media links (GitHub, LinkedIn, Twitter)

### Content
- [ ] Education details
- [ ] Work experience
- [ ] Skills and proficiency levels
- [ ] Project titles and descriptions
- [ ] Project images
- [ ] Project links (live demo and source code)
- [ ] Resume PDF

### Styling (Optional)
- [ ] Primary color (default: #6366f1)
- [ ] Secondary color (default: #8b5cf6)
- [ ] Font family
- [ ] Section backgrounds

---

## 🎨 How to Change Colors

Open `css/style.css` and edit these variables:

```css
:root {
    --primary-color: #6366f1;      /* Main brand color */
    --secondary-color: #8b5cf6;    /* Accent color */
    --text-color: #333;            /* Main text color */
    --light-text: #666;            /* Secondary text */
    --bg-color: #fff;              /* Background */
    --light-bg: #f8f9fa;           /* Section backgrounds */
}
```

---

## 📱 Testing Checklist

Before deploying, test:

- [ ] All navigation links work
- [ ] Contact form submits successfully
- [ ] Email notifications arrive
- [ ] All images load
- [ ] Resume downloads
- [ ] External links open in new tabs
- [ ] Mobile responsive design
- [ ] Works in Chrome
- [ ] Works in Firefox
- [ ] Works in Safari
- [ ] Works in Edge

---

## 🌐 Deployment Options

### Option 1: Free Static Hosting (No Backend)
- GitHub Pages
- Netlify
- Vercel

**Note:** For these, use `script-without-backend.js` and setup EmailJS or Formspree for contact form.

### Option 2: Full Stack Hosting (With Backend)
- Heroku
- Render
- Railway
- Vercel (with serverless functions)

See [DEPLOYMENT.md](DEPLOYMENT.md) for detailed instructions.

---

## 🔧 Common Customizations

### Add a New Section

1. **Add HTML** in `index.html`:
```html
<section id="new-section" class="new-section">
    <div class="container">
        <h2 class="section-title">New Section</h2>
        <!-- Your content here -->
    </div>
</section>
```

2. **Add CSS** in `css/style.css`:
```css
.new-section {
    padding: 80px 0;
    background: var(--light-bg);
}
```

3. **Add Navigation Link** in the navbar:
```html
<li><a href="#new-section" class="nav-link">New Section</a></li>
```

### Add More Projects

Copy a project card and modify:
```html
<div class="project-card">
    <div class="project-image">
        <img src="images/project5.jpg" alt="Project Name">
    </div>
    <div class="project-content">
        <h3>Project Name</h3>
        <p>Description...</p>
        <div class="project-tech">
            <span>Tech1</span>
            <span>Tech2</span>
        </div>
        <div class="project-links">
            <a href="#" class="btn-small">Live Demo</a>
            <a href="#" class="btn-small">Source Code</a>
        </div>
    </div>
</div>
```

### Add More Skills

Add to skills section:
```html
<div class="skill-item">
    <div class="skill-name">New Skill</div>
    <div class="skill-bar">
        <div class="skill-progress" data-progress="85"></div>
    </div>
</div>
```

---

## 🐛 Troubleshooting

### Problem: npm install fails
**Solution:**
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules
rm -rf node_modules

# Reinstall
npm install
```

### Problem: Port 3000 already in use
**Solution:**
```bash
# Use different port
PORT=3001 npm start

# Or find and kill process using port 3000
# Windows:
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Mac/Linux:
lsof -ti:3000 | xargs kill
```

### Problem: Email not sending
**Solutions:**
- Verify Gmail App Password (not regular password)
- Check `.env` file exists and has correct values
- Enable "Less secure app access" in Gmail (not recommended)
- Try using a different email service

### Problem: Images not showing
**Solutions:**
- Check image filenames match HTML
- Ensure images are in `images/` folder
- Check file extensions (.jpg, .png, etc.)
- Use browser DevTools to check 404 errors

---

## 📚 Additional Resources

### Learning Resources
- [HTML/CSS Tutorial](https://www.w3schools.com/)
- [JavaScript Guide](https://javascript.info/)
- [Node.js Documentation](https://nodejs.org/docs/)
- [Express.js Guide](https://expressjs.com/)

### Design Inspiration
- [Awwwards](https://www.awwwards.com/)
- [Dribbble](https://dribbble.com/)
- [Behance](https://www.behance.net/)

### Tools
- [Canva](https://www.canva.com/) - Design graphics
- [TinyPNG](https://tinypng.com/) - Compress images
- [Google Fonts](https://fonts.google.com/) - Free fonts
- [Font Awesome](https://fontawesome.com/) - Icons

---

## ✅ Pre-Deployment Checklist

Before deploying to production:

- [ ] Remove all placeholder text
- [ ] Add real profile picture
- [ ] Add actual project images
- [ ] Update all personal information
- [ ] Test contact form
- [ ] Verify all links work
- [ ] Check mobile responsiveness
- [ ] Optimize images
- [ ] Add meta descriptions
- [ ] Test in multiple browsers
- [ ] Check spelling and grammar
- [ ] Add Google Analytics (optional)
- [ ] Setup custom domain (optional)

---

## 🎯 Next Steps

After your portfolio is live:

1. **Share it:**
   - Add to LinkedIn profile
   - Include in email signature
   - Share on social media
   - Add to resume

2. **Maintain it:**
   - Add new projects regularly
   - Update skills as you learn
   - Keep content fresh
   - Fix broken links

3. **Optimize:**
   - Monitor with Google Analytics
   - Improve SEO
   - Get feedback
   - Make improvements

4. **Expand:**
   - Add blog section
   - Add testimonials
   - Add case studies
   - Add certifications

---

## 💡 Tips for a Great Portfolio

1. **Keep it simple** - Don't overload with information
2. **Show, don't tell** - Include live demos of projects
3. **Be professional** - Proofread everything
4. **Make it personal** - Show your personality
5. **Stay current** - Update regularly
6. **Mobile first** - Most visitors are on mobile
7. **Fast loading** - Optimize images and code
8. **Easy to contact** - Make contact form prominent

---

## 📞 Need Help?

If you run into issues:

1. Check the [README.md](README.md)
2. Review [DEPLOYMENT.md](DEPLOYMENT.md)
3. Search for error messages online
4. Check browser console for errors
5. Review server logs: `npm start`

---

**You're all set! Good luck with your portfolio! 🚀**
