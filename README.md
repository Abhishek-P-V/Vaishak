# PV Vaishak | Premium Luxury Taxi Service

A professional, high-end, and visually engaging single-page website built for a premium luxury taxi service. The website is designed to build trust, showcase the vehicle and driver, and make it incredibly easy for potential customers to book a ride.

## Features

- **Modern & Luxurious Design:** Uses a sleek glassmorphism aesthetic with a dark/light elegant contrast and gold accents to convey a premium feel.
- **Dynamic Video Background:** Features an immersive looping background video that instantly grabs attention without being distracting.
- **Responsive Layout:** fully optimized for desktop, tablet, and mobile devices.
- **Interactive Animations:** includes custom cursor glow effects, smooth scroll animations, a looping typewriter effect for the driver introduction, and an infinite scrolling marquee.
- **Quick Booking:** Strategically placed "Book Now" buttons and a detailed contact card next to the driver's profile to maximize conversions.
- **Service Highlights:** Clear presentation of the "Why Choose Us" features with beautifully animated SVG icons.

## Technology Stack

- HTML5
- CSS3 (Vanilla CSS, no external frameworks)
- JavaScript (Vanilla JS for animations and interactions)
- Google Fonts (Outfit & Playfair Display)

## Project Structure

- `index.html`: The main HTML document containing the structure of the website.
- `style.css`: The stylesheet defining the layout, design system, responsive media queries, and CSS animations.
- `script.js`: The JavaScript file handling the Intersection Observer (for scroll animations) and the custom typewriter effects.
- Assets:
  - `background.mp4`: The looping video background.
  - `driver.png`: The profile photo of the driver (PNG format matching its file contents).
  - `innova.jpg`: Photo of the Toyota Innova Hycross.
- Security Configurations:
  - `_headers`: HTTP security headers for Netlify and Cloudflare Pages.
  - `.htaccess`: HTTPS redirect, directory-listing block, and HTTP security headers for Apache/cPanel.
  - `vercel.json`: HTTP security headers for Vercel.

## Setup & Deployment

Since this is a static website, no build process or dependencies are required. 

1. Clone or download the repository to your local machine.
2. Open the project folder.
3. Double-click `index.html` to open it in your default web browser, or serve it using a local development server (e.g., Live Server extension in VS Code) to ensure the video background loads properly.
4. To deploy, simply host the files on any static hosting provider (e.g., GitHub Pages, Netlify, Vercel, or standard cPanel hosting).

## Customization

- **Colors:** The primary colors are defined as CSS variables at the top of `style.css` (`--gold`, `--glass-bg`, etc.). You can easily change these to match your brand.
- **Text & Details:** Open `index.html` to update the contact details, name, and descriptions.
- **Media:** Replace `background.mp4`, `driver.png`, and `innova.jpg` with your own assets. Make sure to keep the filenames and actual file formats matching the references in `index.html`.

## Security Notes

This site includes strict client-side protections in `index.html` (strict `Content-Security-Policy` without `'unsafe-inline'`, `referrer` policy, and `rel="noopener noreferrer"` on external links) and ready-to-use HTTP security headers for static hosts (`_headers`, `.htaccess`, `vercel.json`).

If you host on **GitHub Pages** with your custom domain (`pvtravel.in`):
1. In your GitHub repo **Settings → Pages**, enable **Enforce HTTPS**.
2. Because GitHub Pages does not allow custom HTTP response headers natively, place **Cloudflare** (free tier) in front of `pvtravel.in` and add a **Response Header Transform Rule** with the headers from `_headers` (especially `Strict-Transport-Security`, `X-Frame-Options`, `X-Content-Type-Options`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy`, and `frame-ancestors 'none'` in CSP).
3. Enable **SSL/TLS → Full (strict)** and **Always Use HTTPS** in Cloudflare.
4. Once all subdomains are confirmed HTTPS-only, you may optionally add `preload` to HSTS and submit `pvtravel.in` at `https://hstspreload.org`.

## License

&copy; 2026 PV Vaishak Luxury Rides. All rights reserved.
