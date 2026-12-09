# ProFolio Pro — Smart Resume Builder

A zero-dependency, client-side **Smart Resume Builder** built with HTML5, CSS3, and vanilla JavaScript. Designed for direct deployment on **Vercel** and **GitHub Pages** with zero build steps.

## What's New in v2

- **Profile Photo Uploader & Frame Customizer**: Upload any image (auto-compressed client-side to fit cleanly inside `localStorage`), switch between **Circle**, **Rounded Square**, or **Square** frames, or toggle visibility with one click.
- **6 Professional Resume Templates**:
  1. **Modern Executive** — Clean header with bold accent underline
  2. **Sidebar Split Pro** — Two-column layout with dedicated left profile sidebar
  3. **Classic Academic** — Traditional centered formal header
  4. **Minimalist Tech** — Developer-focused layout with left accent bar and `//` headings
  5. **Creative Banner** — Full-bleed color header banner
  6. **Compact Two-Column** — High-density 1-page grid layout
- **Typography & Page Density Controls**: Switch between 4 font pairings (`Inter`, `Plus Jakarta Sans`, `Merriweather`, `JetBrains Mono`) and 3 page spacing presets (`Comfortable`, `Compact`, `Spacious`).
- **Skills Visualization Modes**: Display skills as modern tag pills, clean bulleted lists, or visual proficiency bars (`React:90, Python:85`).
- **Drag-Free Section & Entry Reordering**: Move sections or individual roles/projects up and down (`↑` / `↓`) and toggle section visibility.
- **Enhanced ATS Keyword Matcher & Live Word Counter**: Displays exact keyword match percentage alongside matched/missing keywords.

## Deploying to GitHub & Vercel (Avoiding 404 Errors)

> **Important:** Make sure the **files inside this folder** (`index.html`, `style.css`, `app.js`, `vercel.json`, `README.md`) are uploaded directly to the **root** of your GitHub repository—not nested inside an extra outer folder.

1. Create a new repository on GitHub and upload `index.html`, `style.css`, `app.js`, `vercel.json`, and `README.md` to the root (`main` branch).
2. In **Vercel**, click **Add New → Project** and import your GitHub repository.
3. Leave **Framework Preset** as `Other` and **Build Command** empty, then click **Deploy**.
