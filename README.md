# Luxe Layers Salon — Website

A modern, fully responsive 5-page website for a fictional hair salon, built as a portfolio example for a freelance web developer.

## Project Structure

```
website-hair-salon/
├── index.html          ← Home page (hero, intro, services, testimonials, CTA)
├── services.html       ← Full service menu with pricing tables
├── about.html          ← Salon story, values, and stylist team
├── gallery.html        ← Filterable photo grid with lightbox
├── contact.html        ← Booking form, hours, FAQ, map placeholder
├── css/
│   └── styles.css      ← All styles (design tokens at top for easy customization)
├── js/
│   └── main.js         ← Navigation, animations, gallery, form handling
└── README.md
```

## Features

- **Responsive design** — works on all screen sizes (mobile, tablet, desktop)
- **Sticky navigation** — transparent over hero, solid white on scroll
- **Hero parallax** — subtle scroll effect on the home page image
- **Scroll animations** — elements fade in as they enter the viewport
- **Gallery filters** — filter by Cuts, Color, Balayage, Styling, Curls
- **Lightbox** — click any gallery image to view full-size with keyboard navigation
- **Animated counters** — stats count up when scrolled into view
- **Form validation** — contact form validates required fields and email format
- **Accessible** — semantic HTML, ARIA labels, skip-to-content link, keyboard support

## Customization Guide

### 1. Change Colors / Fonts

Open `css/styles.css` and edit the `:root` block at the top:

```css
:root {
  --color-cream:  #FAF7F4;   /* Page background */
  --color-gold:   #B8955A;   /* Primary accent */
  --color-dark:   #2A2118;   /* Headings / dark sections */
  --font-heading: 'Playfair Display', serif;
  --font-body:    'Inter', sans-serif;
}
```

### 2. Replace Business Information

Search and replace these values across all HTML files:

| Placeholder | Replace with |
|---|---|
| `Luxe Layers Salon` | Your salon name |
| `248 Madison Avenue, Suite 4` | Your address |
| `New York, NY 10016` | Your city/zip |
| `(555) 927-1834` | Your phone number |
| `hello@luxelayers.com` | Your email |
| `@luxelayerssalon` | Your Instagram handle |
| `Elena Marchetti` | Owner/stylist names |

### 3. Replace Images

All images use [Unsplash](https://unsplash.com). To use your own photos:

1. Upload your images to your project (e.g., in an `images/` folder)
2. Replace `src="https://images.unsplash.com/..."` with `src="images/your-photo.jpg"`

### 4. Add a Real Google Map

In `contact.html`, find the `map-placeholder` section and replace the fallback div with a real embed:

1. Go to [maps.google.com](https://maps.google.com)
2. Search your address
3. Click **Share → Embed a map**
4. Copy the `<iframe>` code
5. Paste it inside the `.map-placeholder` div, replacing the fallback content

### 5. Connect the Contact Form

The form currently simulates submission. To make it functional:

**Option A — Netlify Forms (easiest)**
Add `netlify` and `data-netlify="true"` to the `<form>` tag:
```html
<form id="contactForm" netlify data-netlify="true" name="contact">
```
Netlify will handle the rest automatically when deployed.

**Option B — Formspree**
1. Create a free account at [formspree.io](https://formspree.io)
2. Set `action="https://formspree.io/f/YOUR_FORM_ID"` and `method="POST"` on the form
3. Remove the JavaScript form submission handler

**Option C — EmailJS**
Use [emailjs.com](https://www.emailjs.com) to send form data directly from JavaScript without a server.

---

## Deployment

### GitHub Pages (Free)

1. Create a GitHub account if you don't have one
2. Create a new repository (public)
3. Upload all project files, or use the GitHub Desktop app
4. Go to **Settings → Pages**
5. Under "Source", select **Deploy from a branch → main → / (root)**
6. Click Save — your site will be live at `https://yourusername.github.io/repo-name`

> **Tip:** Rename `index.html` to stay as-is. GitHub Pages serves `index.html` automatically.

### Netlify (Recommended — easier + free SSL)

**Option A — Drag & Drop (no account needed initially)**
1. Go to [netlify.com/drop](https://app.netlify.com/drop)
2. Drag your project folder into the browser
3. Your site is live instantly with a random URL

**Option B — Git-connected (best for ongoing updates)**
1. Push your code to a GitHub repository
2. Sign in to [netlify.com](https://netlify.com) with GitHub
3. Click **Add new site → Import an existing project**
4. Select your repository
5. Click **Deploy** — Netlify auto-detects the static site
6. Your site is live at `yoursite.netlify.app`
7. Add a custom domain in Settings → Domain management

### Custom Domain

After deploying to Netlify or GitHub Pages:
1. Purchase a domain from Namecheap, Google Domains, or similar
2. Follow the host's instructions to point your domain to their servers
3. Both Netlify and GitHub Pages support custom domains with free HTTPS

---

## Tech Stack

| Tool | Purpose |
|---|---|
| HTML5 | Structure & semantic markup |
| CSS3 (custom properties) | Styling, layout, animations |
| Vanilla JavaScript (ES6+) | Interactivity, no frameworks |
| Google Fonts | Typography (Playfair Display + Inter) |
| Unsplash | Placeholder photography |
| Intersection Observer API | Scroll-triggered animations |

No build tools, no npm, no dependencies — just open `index.html` in a browser.

---

## Browser Support

- Chrome, Firefox, Safari, Edge (latest 2 versions)
- Mobile Safari (iOS 14+)
- Chrome for Android

---

*Portfolio project by [Your Name]. Adapt freely for client work.*
