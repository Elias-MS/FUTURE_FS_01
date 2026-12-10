# Professional Portfolio Website

A modern, responsive personal portfolio website built with HTML, CSS, JavaScript, and Node.js. This portfolio showcases your skills, projects, experience, and provides a contact form for potential clients or employers.

## 🌟 Features

### Frontend Features
- ✨ **Modern & Responsive Design** - Works seamlessly on all devices
- 🎨 **Interactive UI** - Smooth animations and transitions
- 📱 **Mobile-First Approach** - Optimized for mobile devices
- 🎯 **SEO Optimized** - Meta tags and semantic HTML for better search engine visibility
- 🚀 **Fast Loading** - Optimized assets and efficient code

### Sections Include
- **Hero Section** - Eye-catching introduction with call-to-action buttons
- **About Me** - Personal information and professional background
- **Skills** - Interactive skill progress bars showcasing your expertise
- **Projects** - Portfolio of your work with live demos and source code links
- **Resume** - Education and experience timeline
- **Contact Form** - Working contact form with email notifications

### Backend Features
- 📧 **Email Notifications** - Receive messages directly to your email
- ✉️ **Auto-Reply** - Automatic confirmation email to visitors
- 🔒 **Form Validation** - Server-side validation for security
- 🛡️ **CORS Protection** - Secure API endpoints
- ⚡ **Express.js Server** - Fast and reliable backend

## 🛠️ Technologies Used

### Frontend
- HTML5
- CSS3 (with modern features like Grid, Flexbox, Animations)
- JavaScript (ES6+)
- Font Awesome (for icons)

### Backend
- Node.js
- Express.js
- Nodemailer (for sending emails)
- dotenv (for environment variables)
- CORS (for cross-origin requests)

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- [Node.js](https://nodejs.org/) (v14 or higher)
- [npm](https://www.npmjs.com/) (comes with Node.js)
- A Gmail account (or other email service for the contact form)

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/FUTURE_FS_01.git
cd FUTURE_FS_01
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment Variables
Create a `.env` file in the root directory by copying `.env.example`:
```bash
cp .env.example .env
```

Edit the `.env` file with your credentials:
```env
PORT=3000
NODE_ENV=development
EMAIL_SERVICE=gmail
EMAIL_USER=your.email@gmail.com
EMAIL_PASSWORD=your-app-specific-password
```

### 4. Gmail App Password Setup
To use Gmail for sending emails:
1. Go to your [Google Account Settings](https://myaccount.google.com/)
2. Navigate to Security > 2-Step Verification
3. Scroll down to "App passwords"
4. Generate a new app password for "Mail"
5. Use that password in your `.env` file (not your regular Gmail password)

### 5. Customize Your Content
Update the following files with your personal information:
- `index.html` - Update name, bio, contact info, and project details
- `css/style.css` - Customize colors and styles if desired
- Add your profile picture as `images/profile.jpg`
- Add project images as `images/project1.jpg`, `images/project2.jpg`, etc.
- Add your resume PDF as `files/resume.pdf`

### 6. Start the Server
```bash
npm start
```

For development with auto-reload:
```bash
npm run dev
```

The website will be available at `http://localhost:3000`

## 📁 Project Structure

```
FUTURE_FS_01/
├── css/
│   └── style.css           # Main stylesheet
├── js/
│   └── script.js           # Frontend JavaScript
├── images/
│   ├── profile.jpg         # Your profile picture
│   ├── project1.jpg        # Project screenshots
│   └── ...
├── files/
│   └── resume.pdf          # Your resume PDF
├── server.js               # Express backend server
├── package.json            # Node.js dependencies
├── .env.example            # Environment variables template
├── .gitignore              # Git ignore file
├── index.html              # Main HTML file
└── README.md               # This file
```

## 🌐 Deployment

### Deploy to Vercel
1. Install Vercel CLI: `npm install -g vercel`
2. Run: `vercel`
3. Follow the prompts

### Deploy to Heroku
1. Install Heroku CLI
2. Create a new app: `heroku create your-app-name`
3. Set environment variables: `heroku config:set EMAIL_USER=your-email@gmail.com`
4. Push to Heroku: `git push heroku main`

### Deploy to Netlify
1. Build your site for static hosting
2. Connect your GitHub repository to Netlify
3. Configure build settings
4. Deploy

### Deploy to GitHub Pages (Frontend Only)
1. Remove or comment out the backend-dependent features
2. Push to a `gh-pages` branch
3. Enable GitHub Pages in repository settings

## 📧 Contact Form Setup

The contact form has two modes:

### With Backend (Full Features)
- Requires Node.js server running
- Sends emails via Nodemailer
- Auto-reply functionality
- Form validation on both client and server

### Without Backend (Frontend Only)
You can use third-party services like:
- [EmailJS](https://www.emailjs.com/)
- [Formspree](https://formspree.io/)
- [Netlify Forms](https://www.netlify.com/products/forms/)

To integrate EmailJS (example):
```javascript
// In script.js, replace the form submission with:
emailjs.send("YOUR_SERVICE_ID", "YOUR_TEMPLATE_ID", formData)
    .then(() => {
        showMessage('Message sent successfully!', 'success');
    })
    .catch(() => {
        showMessage('Failed to send message.', 'error');
    });
```

## 🎨 Customization Guide

### Colors
Edit the CSS variables in `css/style.css`:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    /* ... more colors */
}
```

### Fonts
Replace the font family in `css/style.css`:
```css
body {
    font-family: 'Your-Preferred-Font', sans-serif;
}
```

### Adding New Sections
1. Add HTML structure in `index.html`
2. Style the section in `css/style.css`
3. Add functionality in `js/script.js` if needed

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Opera (latest)

## 🐛 Troubleshooting

### Email not sending?
- Check your `.env` file configuration
- Ensure you're using an app-specific password, not your regular password
- Check Gmail security settings
- Verify your email service is configured correctly

### Server won't start?
- Check if port 3000 is already in use
- Run `npm install` to ensure all dependencies are installed
- Check for syntax errors in `server.js`

### Styling issues?
- Clear browser cache
- Check browser console for errors
- Ensure `style.css` is loading properly

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your Name](https://linkedin.com/in/yourusername)
- Email: your.email@example.com

## 🙏 Acknowledgments

- Font Awesome for icons
- Google Fonts (if used)
- Inspiration from various portfolio designs

## 📝 Future Enhancements

- [ ] Add blog section
- [ ] Implement dark mode toggle
- [ ] Add testimonials section
- [ ] Integrate with MongoDB for storing messages
- [ ] Add admin dashboard for managing content
- [ ] Implement analytics tracking
- [ ] Add multi-language support
- [ ] Create React.js version

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## ⭐ Show Your Support

Give a ⭐️ if you like this project!

---

**Note:** Remember to replace all placeholder content (name, email, social links, project details, etc.) with your actual information before deploying the website.
