# Website Launch Checklist

A checklist to run through before and after launching a website.

---

## Analytics & Tracking

- [ ] Install Google Analytics (GA4)
- [ ] Install Google Tag Manager
- [ ] Configure pageview tracking
- [ ] Mark key conversion events (signup, purchase, contact form submit)
- [ ] Set up funnel tracking
- [ ] Install heatmap tool (Hotjar, Microsoft Clarity)
- [ ] Verify data is flowing in the analytics dashboard

## SEO

- [ ] Set unique `<title>` and `<meta description>` on every page
- [ ] Add canonical URLs
- [ ] Generate and submit `sitemap.xml` to Google Search Console
- [ ] Create `robots.txt`
- [ ] Add structured data / schema markup (JSON-LD)
- [ ] Verify Open Graph tags (`og:title`, `og:image`, `og:description`)
- [ ] Verify Twitter Card tags
- [ ] Set up Google Search Console and verify domain ownership
- [ ] Submit sitemap in Search Console

## Performance

- [ ] Run Lighthouse audit (score > 90 on Performance)
- [ ] Optimize and compress images (use WebP)
- [ ] Enable lazy loading for images
- [ ] Minify CSS, JS, and HTML
- [ ] Enable gzip / Brotli compression on server
- [ ] Set up a CDN
- [ ] Configure proper cache headers

## Security

- [ ] HTTPS enabled with a valid SSL certificate
- [ ] Redirect HTTP to HTTPS
- [ ] Set security headers (`Content-Security-Policy`, `X-Frame-Options`, `HSTS`)
- [ ] Remove sensitive info from public repos and env files
- [ ] Ensure no debug mode in production

## Accessibility

- [ ] All images have descriptive `alt` attributes
- [ ] Proper heading hierarchy (H1 → H2 → H3)
- [ ] Sufficient color contrast (WCAG AA)
- [ ] All forms have labels
- [ ] Site is keyboard navigable

## Social & Branding

- [ ] Favicon added (`.ico`, 192px and 512px PNG)
- [ ] Apple touch icon added
- [ ] Social share image created (1200×630px)
- [ ] Consistent branding across all pages

## Functionality

- [ ] All links work (no 404s)
- [ ] Contact forms send emails and show confirmation
- [ ] 404 error page is custom and helpful
- [ ] Cookie consent banner in place (if required by GDPR/CCPA)
- [ ] Privacy policy and terms of service pages exist

## Monitoring & Alerts

- [ ] Set up uptime monitoring (UptimeRobot, Better Uptime)
- [ ] Configure error tracking (Sentry, Rollbar)
- [ ] Set up performance alerts
- [ ] Backup strategy in place

---

> Check off each item before going live. Good luck with the launch!
