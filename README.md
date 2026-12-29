# Service Business OS — website starter

This is a responsive, GitHub Pages-compatible front-end prototype.

## Included
- 10 main sections/pages: Home, About, Features, Solutions, Pricing, AI Tools, Blog, Contact, Register, Dashboard
- Separate Admin Panel demo
- Responsive layout for mobile, tablet and desktop
- Basic SEO metadata and semantic page content
- Demo forms and demo admin sign-in

## Demo admin login
- Username: `admin`
- Password: `demo123`

## Publish on GitHub Pages
1. Create a new public GitHub repository, for example `service-business-os`.
2. Upload `index.html` to the repository root.
3. Open repository Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site.

## Before real commercial launch — important
This is a front-end prototype, not a production SaaS. The forms only show browser demo messages; no customer data is saved or transmitted. The dashboard uses sample data. The admin login is not secure and must never be used as real authentication.

For a real SaaS, add:
- Supabase (or another backend) authentication and database
- Server-side role checks and row-level security
- Secure environment variables; never put secret API keys in browser code
- Real email/WhatsApp integrations
- Payment gateway and subscription webhooks
- Privacy policy, terms, refund policy and support details
- Separate SEO-friendly URLs/pages, sitemap.xml, robots.txt, Search Console and verified domain

GitHub Pages hosts static files only. It does not run your database, secure login, payment processing or server-side AI API calls.

## Branding
“Service Business OS” is a temporary working name. Check domain availability and trademark status before adopting a final brand.
