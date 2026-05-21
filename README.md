# AuraFarm Website

A static business landing page for **AuraFarm** — a local organic farm offering weekly harvest box subscriptions, home delivery, farm experiences, and more.

## Files

```
aurafarm/
├── index.html   # The entire website (HTML + CSS + JS)
└── README.md    # This file
```

## Sections

| Section | Description |
|---------|-------------|
| **Nav** | Sticky header with mobile hamburger menu |
| **Hero** | Headline, stats, and a harvest box preview card |
| **Services** | 6 feature cards covering all offerings |
| **Pricing** | Seed ($29), Harvest ($49), Root ($79) per week |
| **Contact** | Inquiry form + farm address, phone, email, hours |
| **Footer** | Navigation links, social icons, copyright |

## How to Go Live

### Netlify Drop (easiest)
1. Go to [netlify.com](https://netlify.com) and sign up
2. Drag the `aurafarm` folder onto the Netlify dashboard
3. Your site is live at a `*.netlify.app` URL

### GitHub Pages
1. Push this folder to a GitHub repository
2. Go to **Settings → Pages → Branch: main → Save**
3. Live at `https://yourusername.github.io/aurafarm`

### Vercel
```bash
npx vercel
```

## Customization

### Change business details
Open `index.html` and search for:
- `AuraFarm` — business name
- `123 Country Road` — address
- `(555) 820-4100` — phone number
- `hello@aurafarm.com` — email

### Change colors
Edit the CSS variables at the top of `<style>`:
```css
:root {
  --green:       #3a7d44;
  --green-dark:  #2c5f34;
  --green-light: #e8f5eb;
  --brown:       #8b5e3c;
  --cream:       #faf7f2;
}
```

### Add real form submission
The contact form currently uses a demo animation. To handle real submissions, replace the `submit` event listener in the `<script>` tag with a service like:
- [Formspree](https://formspree.io) — add `action="https://formspree.io/f/YOUR_ID"` to the `<form>` tag
- [Netlify Forms](https://docs.netlify.com/forms/setup/) — add `netlify` attribute to the `<form>` tag (works automatically on Netlify)

## License

All rights reserved © 2026 AuraFarm.
