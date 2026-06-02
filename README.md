# Nagakarthikeyan A — Portfolio

A modern, dark-themed portfolio website built with **Angular** showcasing my skills, experience, and projects as a Full-Stack Developer & AI Developer.

![Angular](https://img.shields.io/badge/Angular-21-red?logo=angular)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)
![SCSS](https://img.shields.io/badge/SCSS-Styled-pink?logo=sass)

## Features

- **Dark & Techy** design with cyan accent and subtle grid animations
- **Responsive** — works on mobile, tablet, and desktop
- **Smooth scrolling** navigation with sticky navbar
- **Skills** displayed as categorized pill badges
- **Work experience** shown as a vertical timeline
- **Projects** as interactive hover cards
- **Single-page** architecture — fast and lightweight

## Tech Stack

- **Framework**: Angular 21
- **Styling**: SCSS with CSS variables
- **Fonts**: Inter + JetBrains Mono (Google Fonts)
- **Icons**: Font Awesome 6
- **Build**: Angular CLI with esbuild

## Getting Started

### Prerequisites

- Node.js 18+
- npm

### Installation

```bash
# Navigate to the project
cd portfolio

# Install dependencies
npm install

# Start development server
ng serve --open
```

The app will be available at `http://localhost:4200/`

### Production Build

```bash
ng build
```

Output will be in `dist/portfolio/browser/`

## Project Structure

```
src/
├── app/
│   ├── app.html          # All sections (Hero, About, Skills, etc.)
│   ├── app.scss          # Complete styling
│   └── app.ts            # Navigation logic
├── styles.scss            # Global styles
├── index.html             # Meta, fonts, icons CDN
└── public/                # Static assets
```

## Sections

| Section | Description |
|---------|-------------|
| Hero | Full-screen intro with name, title, and CTA buttons |
| About | Bio, location, and profile photo |
| Skills | Technical skills grouped by category (Frontend, Backend, DB, DevOps, AI/ML) |
| Experience | Work history as a timeline |
| Projects | Project showcase cards with tech stack and links |
| Education | Academic background |
| Contact | Email, LinkedIn, and GitHub links |

## Customization

See [INSTRUCTIONS.md](./INSTRUCTIONS.md) for a detailed editing guide covering:
- How to add/edit skills, projects, and experience
- How to change colors and fonts
- How to swap the profile photo
- Deployment instructions (Vercel, GitHub Pages, Netlify)

## Contact

- **Email**: nagakarthikeyan18@gmail.com
- **LinkedIn**: [nagakarthikeyan18](https://www.linkedin.com/in/nagakarthikeyan18/)
- **GitHub**: [AloneBoy18](https://github.com/AloneBoy18)

## License

This project is open source and available for personal use.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
