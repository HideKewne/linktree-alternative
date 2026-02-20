# Linktree Alternative

A beautiful, self-hosted alternative to Linktree with a glassmorphic card-based design.

## Features

- **Card-based layout** - Clean grid of service/product cards
- **Customizable colors** - 6 preset colors (yellow, blue, green, purple, pink, orange)
- **Featured badge** - Highlight your main offering
- **Social links** - Add your social media profiles
- **Fully responsive** - Works on mobile, tablet, and desktop
- **No dependencies** - Pure HTML/CSS, no JavaScript frameworks
- **Self-hosted** - Deploy anywhere (Netlify, Vercel, GitHub Pages)

## Customization

### Change the header
Edit the `<div class="header">` section to update:
- Avatar emoji or image
- Your name/company name
- Subtitle description
- Social media links

### Add/edit cards
Each card follows this structure:
```html
<a href="YOUR_URL" class="card card-COLOR">
    <div class="card-badge">Label</div>
    <div class="card-title">Title</div>
    <div class="card-desc">Description</div>
    <div class="card-link">Learn more →</div>
</a>
```

Available colors: `card-yellow`, `card-blue`, `card-green`, `card-purple`, `card-pink`, `card-orange`

Add `featured` class to highlight a card: `class="card card-yellow featured"`

## Deployment

### Netlify
1. Fork this repo
2. Connect to Netlify
3. Deploy!

### Manual
Just upload `index.html` to any static hosting.

## License

MIT - Use it however you like!
