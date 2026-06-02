# Portfolio - Editing Instructions

## Quick Start

```bash
# Navigate to the project
cd portfolio

# Add npm global to PATH (if ng not found)
$env:Path += ";C:\Users\nagakarthika\AppData\Roaming\npm"

# Start development server
ng serve --open

# Production build
ng build
```

Dev server runs at: **http://localhost:4200/**  
Production output: `dist/portfolio/`

---

## Project Structure

```
portfolio/
├── src/
│   ├── app/
│   │   ├── app.html        ← All your content (sections) lives here
│   │   ├── app.scss        ← All styles (colors, layout, animations)
│   │   └── app.ts          ← Component logic (scroll, nav toggle)
│   ├── styles.scss          ← Global styles (body, scrollbar, fonts)
│   └── index.html           ← Meta tags, fonts, favicon
├── public/                   ← Static assets (images, favicon)
├── angular.json              ← Angular build config
└── package.json              ← Dependencies
```

---

## How to Edit Each Section

All content is in `src/app/app.html`. Each section is clearly marked with HTML comments.

### Hero Section
Search for: `<!-- HERO SECTION -->`
- **Name**: Edit the `<h1 class="hero-name">` tag
- **Title**: Edit `<h2 class="hero-title">`
- **Tagline**: Edit `<p class="hero-tagline">`

### About / Bio
Search for: `<!-- ABOUT SECTION -->`
- **Bio text**: Edit the `<p>` inside `.about-text`
- **Location/Company/Email**: Edit `.detail-item` entries

### Skills
Search for: `<!-- SKILLS SECTION -->`
- **Add a skill**: Add `<span class="skill-pill">SkillName</span>` inside the relevant `.skills-grid`
- **Add a category**: Copy an existing `.skills-category` block and change the title/pills
- **Remove a skill**: Delete the corresponding `<span class="skill-pill">` tag

### Work Experience
Search for: `<!-- EXPERIENCE SECTION -->`
- **Add a new role**: Copy a `.timeline-item` block and update:
  - `<h3>` → Job title
  - `.timeline-company` → Company name
  - `.timeline-date` → Duration
  - `<li>` items → Bullet points

### Projects
Search for: `<!-- PROJECTS SECTION -->`
- **Add a project card**:
```html
<div class="project-card">
  <div class="project-icon">
    <i class="fas fa-code"></i>
  </div>
  <h3 class="project-name">Project Name</h3>
  <p class="project-description">
    Brief description of the project.
  </p>
  <div class="project-tech">
    <span>Tech1</span>
    <span>Tech2</span>
    <span>Tech3</span>
  </div>
  <div class="project-links">
    <a href="https://your-link.com" target="_blank" rel="noopener noreferrer">
      <i class="fas fa-external-link-alt"></i> Live Demo
    </a>
    <a href="https://github.com/your-repo" target="_blank" rel="noopener noreferrer">
      <i class="fab fa-github"></i> GitHub
    </a>
  </div>
</div>
```

### Education
Search for: `<!-- EDUCATION SECTION -->`
- **Add education**: Copy the `.education-card` block and update the degree, institution, and year.

### Contact & Footer
Search for: `<!-- CONTACT SECTION -->` and `<!-- FOOTER -->`
- Update `href` attributes with your new links
- Add new contact cards by copying the `.contact-card` pattern

---

## How to Swap Your Profile Photo

1. Place your photo in the `public/` folder (e.g., `public/profile.jpg`)
2. In `src/app/app.html`, find the About section and replace:
```html
<div class="profile-placeholder">
  <i class="fas fa-user"></i>
</div>
```
With:
```html
<img src="profile.jpg" alt="Nagakarthikeyan A"
     style="width: 200px; height: 200px; border-radius: 50%; border: 3px solid #00d4ff; object-fit: cover;">
```

---

## Design Customization

### Change Accent Color
In `src/app/app.scss`, update these variables at the top:
```scss
$accent: #00d4ff;                        // Main accent color
$accent-dim: rgba(0, 212, 255, 0.1);     // Light tint
$accent-glow: rgba(0, 212, 255, 0.3);    // Glow effect
```

### Change Background Colors
```scss
$bg-primary: #0a0f1a;      // Main dark background
$bg-secondary: #111827;    // Alternating section background
$bg-card: #1a2332;         // Card backgrounds
$bg-card-hover: #243447;   // Card hover state
```

### Change Fonts
In `src/index.html`, swap the Google Fonts link.  
In `src/app/app.scss`, update `font-family` references.

---

## Useful Font Awesome Icons

Use these in project cards or anywhere:
- `fa-code` — Code/Programming
- `fa-mobile-alt` — Mobile app
- `fa-robot` — AI/Bot
- `fa-chart-line` — Analytics
- `fa-gamepad` — Gaming
- `fa-shopping-cart` — E-commerce
- `fa-cloud` — Cloud/SaaS
- `fa-lock` — Security

Browse all: https://fontawesome.com/icons

---

## Deployment Options

### Vercel
```bash
npm install -g vercel
ng build
cd dist/portfolio/browser
vercel
```

### GitHub Pages
```bash
ng build --base-href /your-repo-name/
# Push dist/portfolio/browser contents to gh-pages branch
```

### Netlify
- Connect your GitHub repo
- Build command: `ng build`
- Publish directory: `dist/portfolio/browser`

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `ng` not found | Run: `$env:Path += ";C:\Users\nagakarthika\AppData\Roaming\npm"` |
| Style budget error | Increase limits in `angular.json` → `budgets` |
| Fonts not loading | Check internet connection (Google Fonts CDN) |
| Icons not showing | Check Font Awesome CDN link in `index.html` |
