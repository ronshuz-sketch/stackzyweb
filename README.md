# Stackzy Website

A complete, production-ready website for Stackzy - Premium development agency powered by IIT engineers.

## 📁 Website Structure

```
stackzy-website/
├── index.html          # Homepage
├── services.html       # Services page with pricing
├── process.html        # How we work
├── case-studies.html   # Portfolio with 3 detailed case studies
├── about.html          # About us, team, values
├── contact.html        # Contact form and options
├── styles.css          # Complete stylesheet
├── script.js           # JavaScript for interactions
└── README.md           # This file
```

## 🎨 Design Features

- **Modern Dark Theme**: Sophisticated tech-forward aesthetic
- **Fully Responsive**: Works perfectly on mobile, tablet, and desktop
- **Smooth Animations**: Scroll-triggered animations and transitions
- **Professional Typography**: Syne (headers) + IBM Plex Mono (body)
- **Accessible**: Semantic HTML, proper contrast ratios
- **Fast Loading**: Minimal dependencies, optimized CSS

## 📄 Pages Overview

### 1. Homepage (index.html)
- Hero with value proposition
- Trust signals
- Services preview
- Case studies preview
- Why Stackzy comparison
- Client testimonials
- CTA section

### 2. Services (services.html)
- MVP Development ($15k-$35k)
- Dedicated Developers ($3.5k-$5k/month)
- Technical Leadership ($6k-$7k/month)
- Custom Projects
- Detailed pricing and deliverables for each

### 3. Process (process.html)
- 6-phase development process
- Week-by-week breakdown
- Communication methods
- Tools and platforms used
- Post-launch support details

### 4. Case Studies (case-studies.html)
- PayStream (FinTech) - $25k, 10 weeks, $500K+/month processed
- MediConnect (HealthTech) - $32k, 12 weeks, HIPAA-compliant
- TaskFlow (SaaS) - $18k, 8 weeks, $15K MRR in 3 months
- Real metrics, tech stacks, results

### 5. About (about.html)
- Company story
- Core values
- IIT explanation and credibility
- Comparison table
- Team information

### 6. Contact (contact.html)
- Multiple contact options
- Detailed contact form
- FAQ section
- What happens next timeline

## 🚀 Deployment Options

### Option 1: Netlify (Recommended - Easiest)
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop the `stackzy-website` folder
3. Connect your domain stackzy.io
4. Done! Auto-deploys on every update

### Option 2: Vercel
1. Install Vercel CLI: `npm install -g vercel`
2. Run `vercel` in the website directory
3. Follow prompts to connect domain
4. Deploys in ~30 seconds

### Option 3: GitHub Pages
1. Create a GitHub repo
2. Push all files to the repo
3. Enable GitHub Pages in Settings
4. Point stackzy.io to GitHub Pages

### Option 4: Traditional Hosting (cPanel, etc.)
1. Upload all files via FTP
2. Point stackzy.io to your hosting
3. Ensure all files are in public_html or equivalent

## 📧 Email Setup

The contact form currently shows a success message but doesn't send emails. To make it functional:

### Option A: Use Formspree (Easiest)
1. Sign up at [formspree.io](https://formspree.io)
2. Get your form endpoint
3. In `script.js`, replace the fetch URL with your Formspree endpoint
4. Emails will be sent to hello@stackzy.io

### Option B: Use Web3Forms
1. Sign up at [web3forms.com](https://web3forms.com)
2. Get your access key
3. Add it to the form
4. Free forever, no backend needed

### Option C: Build Your Own
Use Node.js + Express + Nodemailer to handle form submissions

## 🎯 Customization Guide

### Update Contact Email
Find and replace all instances of `hello@stackzy.io` with your actual email.

### Add Calendly Link
1. Create a Calendly account
2. Get your booking link
3. Replace `#` in "Schedule Call" buttons with your Calendly link

### Add LinkedIn/Twitter
Update the social links in the footer with your actual profiles.

### Change Colors
Edit these CSS variables in `styles.css`:
```css
:root {
    --primary: #0A0E27;      /* Main background */
    --accent: #00F5FF;       /* Primary accent color */
    --accent-warm: #FF6B35;  /* Secondary accent */
    --text: #E8E9ED;         /* Main text */
    --text-dim: #9BA3AF;     /* Secondary text */
}
```

### Add Analytics
In `script.js`, add your Google Analytics, Mixpanel, or other tracking code.

## 📱 Testing Checklist

Before launching:
- [ ] Test on mobile (iPhone, Android)
- [ ] Test on tablet
- [ ] Test on desktop (Chrome, Firefox, Safari)
- [ ] Test contact form submission
- [ ] Test all navigation links
- [ ] Test mailto: links work
- [ ] Verify all content is correct
- [ ] Check for typos
- [ ] Test page load speed
- [ ] Verify domain points correctly

## 🔒 SSL Certificate

All deployment platforms (Netlify, Vercel, GitHub Pages) provide free SSL certificates automatically. For traditional hosting, get a free certificate from [Let's Encrypt](https://letsencrypt.org).

## 📊 Performance

This website is highly optimized:
- No heavy frameworks (React, Vue, etc.)
- Minimal JavaScript
- CSS is well-organized
- Fonts loaded from Google Fonts CDN
- Should score 90+ on Google PageSpeed Insights

## 🛠 Maintenance

### Adding New Case Studies
1. Copy a case study section in `case-studies.html`
2. Update content, metrics, and details
3. Add to preview section on homepage

### Adding New Services
1. Add service card in `services.html`
2. Update services preview on homepage
3. Update footer links if needed

### Updating Pricing
1. Edit pricing in `services.html`
2. Update homepage service cards
3. Keep consistent across all pages

## 💡 Pro Tips

1. **SEO**: Add meta descriptions to each page (already included)
2. **Social Sharing**: Add Open Graph tags for better social media previews
3. **Speed**: Consider adding lazy loading for images if you add many
4. **Forms**: Consider using reCAPTCHA to prevent spam
5. **Blog**: Consider adding a blog section for SEO and content marketing

## 📞 Support

If you need help:
- The code is well-commented
- All sections are clearly labeled
- File structure is simple and intuitive
- Styles are organized by page

## 🎉 You're Ready to Launch!

This is a complete, professional website ready to deploy. Just:
1. Review and customize content
2. Add your email and social links
3. Deploy to Netlify or Vercel
4. Point stackzy.io domain
5. Start getting clients!

Good luck with Stackzy! 🚀
