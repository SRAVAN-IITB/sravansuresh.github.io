# Sravan's Research Portfolio

A clean, academic portfolio website built with **Jekyll** for **GitHub Pages**.

## Quick Start (Local Development)

### Prerequisites
- Ruby (>= 2.7) and Bundler
- Git

### Install & Run

```bash
# Install dependencies
bundle install

# Serve locally with live reload
bundle exec jekyll serve --livereload
```

Open [http://localhost:4000](http://localhost:4000) in your browser.

---

## Deploy to GitHub Pages

### Option A: GitHub Actions (Recommended)

1. Create a new GitHub repository (e.g., `yourusername.github.io` for a user site, or any name for a project site).

2. Push this entire folder to the repository:
   ```bash
   cd /path/to/this/folder
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/yourusername/yourusername.github.io.git
   git push -u origin main
   ```

3. Go to **Settings → Pages** in your GitHub repo.

4. Under **Source**, select **GitHub Actions**.

5. Create the file `.github/workflows/jekyll.yml` (already included in this repo).

6. Your site will be live at `https://yourusername.github.io` within a few minutes.

### Option B: Deploy from Branch

1. Push to GitHub as above.
2. Go to **Settings → Pages → Source** → select `main` branch and `/ (root)`.
3. GitHub will automatically build and deploy.

---

## How to Add New Content

### Add a Blog Post

1. Create a new `.md` file in `_posts/` with the naming convention:
   ```
   _posts/YYYY-MM-DD-your-post-title.md
   ```

2. Add front matter at the top:
   ```yaml
   ---
   title: "Your Post Title"
   date: 2026-03-15
   categories: [AI, Tutorial]
   tags: [pytorch, computer-vision, deep-learning]
   ---
   
   Your content here in Markdown...
   ```

3. Commit and push. The post appears automatically on the Blog page.

### Add a New Project

1. Create a new `.md` file in `_projects/`:
   ```
   _projects/your-project-name.md
   ```

2. Add front matter:
   ```yaml
   ---
   title: "Your Project Title"
   date_range: "Jan 2026 – Mar 2026"
   type: "Course Project"
   category: technical    # or "research"
   advisor: "Prof. Name"
   priority: 10           # lower = shown first
   tags: [Tag1, Tag2, Tag3]
   ---
   
   Project description in Markdown...
   ```

3. Commit and push. It appears automatically on the Projects page.

---

## Folder Structure

```
.
├── _config.yml              # Jekyll configuration
├── _layouts/
│   ├── default.html         # Base HTML layout
│   ├── page.html            # Generic page layout
│   ├── post.html            # Blog post layout
│   └── project.html         # Project detail layout
├── _includes/
│   ├── header.html          # Site header + navigation
│   └── footer.html          # Site footer
├── _posts/                  # Blog posts (add .md files here)
│   └── 2026-02-28-welcome.md
├── _projects/               # Project pages (add .md files here)
│   ├── qualcomm-internship.md
│   ├── mutual-prompt-learning-vlms.md
│   ├── quantum-imaging-noise-modeling.md
│   ├── wifi-rrm-system.md
│   ├── compressive-sensing-csen.md
│   ├── ai-image-classification-xai.md
│   ├── remote-sensing-captioning.md
│   ├── dental-infection-prediction.md
│   └── quantum-computing.md
├── assets/
│   ├── css/style.css        # All styles
│   └── Sravan_Tech_2pg_External.pdf
├── index.html               # Home page
├── about.md                 # About page
├── projects.md              # Projects listing
├── blog.md                  # Blog listing
├── resume.md                # Resume page (PDF embed)
├── contact.md               # Contact page
├── Gemfile                  # Ruby dependencies
└── README.md                # This file
```

---

## Customization

### Update Your Info
- Edit `_config.yml` to set your name, email, GitHub username, LinkedIn, and Google Scholar ID.
- Edit `contact.md` to update your contact links.
- Replace `assets/Sravan_Tech_2pg_External.pdf` with your latest resume.

### Theming
- All styles are in `assets/css/style.css` using CSS custom properties.
- Change the accent color by modifying `--color-accent` in `:root`.
- The current theme uses **Charcoal + Teal** — a clean, academic palette.

### Equations
LaTeX math is supported via MathJax:
- Inline: `$E = mc^2$`
- Block: `$$\sum_{i=1}^{n} x_i$$`

### Code Blocks
Fenced code blocks with syntax highlighting are fully supported:
````markdown
```python
print("Hello, world!")
```
````

---

## Future Improvements

1. **Search** — Add client-side search with [Lunr.js](https://lunrjs.com/) or [Pagefind](https://pagefind.app/)
2. **Dark Mode** — Add a toggle for light/dark themes (CSS custom properties make this easy)
3. **Publications Page** — Add a dedicated publications section with BibTeX integration
4. **Comments** — Add [Giscus](https://giscus.app/) (GitHub Discussions-based) for blog comments
5. **Analytics** — Add [Plausible](https://plausible.io/) or Google Analytics
6. **RSS Feed** — Already configured via `jekyll-feed` plugin
7. **Image Optimization** — Use WebP format and lazy loading for project images
8. **Table of Contents** — Auto-generate TOC for long blog posts
9. **Citation Support** — Add `jekyll-scholar` for academic citation management

---

## License

Feel free to use this template for your own portfolio.
