# PALA — Creative Portfolio

A personal creative portfolio website for **Jay (Pala)**, an MBO student at **Grafisch Lyceum Rotterdam**.  
This site is a growing archive of school projects, graphic design work, visual experiments, and future assignments.

**Identity:** Pala  
**Name:** Jay  
**School:** Grafisch Lyceum Rotterdam (MBO)  
**Purpose:** Personal creative portfolio and school project archive

---

## Features

- **Premium, editorial design** — minimalist, typography-driven layout with a personal creative brand feel
- **Fully responsive** — polished on desktop, laptop, tablet, and mobile
- **Project archive with filtering** — filter by category (Graphic Design, Branding, Photography, Typography, Digital Design, School Projects, Experiments)
- **Project detail view** — click any project to see its full details, tools, and image gallery
- **Easy project management** — all projects live in a single file: `data/projects.js`
- **No build step** — plain HTML, CSS, and vanilla JavaScript
- **GitHub Pages ready** — relative paths and an included GitHub Actions workflow for automatic deployment
- **Accessible** — semantic HTML, keyboard navigation, visible focus states, alt text, reduced-motion support
- **SEO basics** — page titles, meta descriptions, Open Graph tags, favicon

---

## Tech Stack

- **HTML5**
- **CSS3** (custom properties, grid, flexbox)
- **Vanilla JavaScript** (no frameworks)
- **Google Fonts** — Space Grotesk & Inter
- **GitHub Actions** — automatic deployment to GitHub Pages

No backend. No database. No paid APIs. No build process.

---

## Folder Structure

```text
pala-portfolio/
│
├── index.html                  # Home page
├── projects.html               # Projects gallery + project detail view
├── about.html                  # About / profile / contact page
├── 404.html                    # Custom 404 page
├── README.md                   # This file
├── LICENSE                     # MIT license
├── .nojekyll                   # Ensures GitHub Pages serves files as-is
│
├── assets/
│   ├── images/                 # Project images and profile photo
│   │   ├── placeholder-01.jpg
│   │   ├── placeholder-02.jpg
│   │   ├── placeholder-03.jpg
│   │   ├── placeholder-04.jpg
│   │   └── profile.jpg
│   ├── icons/
│   │   └── favicon.svg
│   └── fonts/                  # (optional) local fonts if you add any
│
├── css/
│   ├── style.css               # Global styles (layout, typography, components)
│   ├── projects.css            # Projects page + detail view + filters
│   └── responsive.css          # Responsive rules
│
├── js/
│   ├── navigation.js           # Mobile nav, header scroll, loader, reveal
│   ├── main.js                 # Home page: renders featured projects
│   └── projects.js             # Projects page: grid, filters, detail view
│
├── data/
│   └── projects.js             # ⭐ ALL PROJECT DATA LIVES HERE
│
└── .github/
    └── workflows/
        └── deploy.yml          # GitHub Actions workflow for Pages deployment
```

---

## Run Locally

Because this is a static website, you can run it in several simple ways.

### Option 1: Open directly (quickest)
Double-click `index.html` to open it in your browser.  
> Note: Some browsers restrict certain features when opening files directly. Option 2 is recommended.

### Option 2: Use a local server (recommended)

**With Python (usually preinstalled):**
```bash
cd pala-portfolio
python3 -m http.server 8000
```
Then open: [http://localhost:8000](http://localhost:8000)

**With VS Code (Live Server extension):**
1. Install the "Live Server" extension.
2. Right-click `index.html` → **Open with Live Server**.

**With Node.js (if installed):**
```bash
npx serve .
```

---

## How to Add a New Project

This is the most important workflow. You only need to edit **one file**.

### 1. Add your images
Put your project images in:

```text
assets/images/
```

Example:
```text
assets/images/my-poster-cover.jpg
assets/images/my-poster-01.jpg
assets/images/my-poster-02.jpg
```

**Tips:**
- Use JPG for photos and complex images, PNG/SVG for graphics when needed.
- Recommended cover size: around **1600 × 2000 px** (4:5 portrait) or **1600 × 1200 px**.
- Keep file sizes reasonable (ideally under 500 KB per image) so the site loads fast.
- Use lowercase filenames with hyphens: `my-project-cover.jpg`.

### 2. Add a project entry
Open:

```text
data/projects.js
```

Copy one of the existing project objects and paste it into the `PROJECTS` array. Then edit the values:

```js
{
  id: "my-new-project",
  title: "My New Project",
  category: "Graphic Design",
  year: "2026",
  description: "A short one-line description shown on the project card.",
  cover: "assets/images/my-new-project-cover.jpg",
  gallery: [
    "assets/images/my-new-project-cover.jpg",
    "assets/images/my-new-project-01.jpg",
    "assets/images/my-new-project-02.jpg"
  ],
  tools: ["Adobe Illustrator", "Photoshop"],
  details: "Write a longer description here. Talk about the brief, your process, what you explored, and the final result. This text appears on the project detail page.",
  featured: true,
  url: ""
}
```

### Field reference

| Field | Required | Description |
|---|---|---|
| `id` | Yes | Unique ID used in the URL. Use lowercase letters, numbers, and hyphens (e.g. `"poster-series-2026"`). Must be unique. |
| `title` | Yes | Project title. |
| `category` | Yes | Must be one of: `Graphic Design`, `Branding`, `Photography`, `Typography`, `Digital Design`, `School Projects`, `Experiments`. |
| `year` | Yes | Year as a string, e.g. `"2026"`. |
| `description` | Yes | Short one-line description (shown on cards). |
| `cover` | Yes | Path to the cover image, relative to the site root. |
| `gallery` | Yes | Array of image paths shown on the detail page. Can include the cover again. |
| `tools` | Yes | Array of tools used, e.g. `["Figma", "Photoshop"]`. |
| `details` | Yes | Longer description for the project detail page. |
| `featured` | Yes | `true` to show on the home page "Featured projects" section, `false` to hide from home (it will still appear on the Projects page). |
| `url` | No | Optional external link (e.g. Behance, live demo). Leave as `""` if none. |

### 3. Save and refresh
Save the file and refresh the website. Your new project will appear automatically on:
- The **Projects** page (and in the correct filter category)
- The **Home** page (if `featured: true`)

### To remove a placeholder project
Simply delete its entire object from the `PROJECTS` array in `data/projects.js` (including the curly braces and trailing comma).

---

## How to Replace Images

### Project images
1. Add your new image to `assets/images/`.
2. Update the `cover` and/or `gallery` paths in `data/projects.js`.

### Profile photo
Replace the file:
```text
assets/images/profile.jpg
```
Keep the same filename, or update the `src` in `index.html` and `about.html` if you use a different name.

### Favicon
Replace:
```text
assets/icons/favicon.svg
```
You can use an SVG (recommended) or a PNG. If using PNG, also update the `<link rel="icon" ...>` tag in each HTML file.

---

## How to Customize the Website

### Change colors
Open `css/style.css` and edit the variables at the top:

```css
:root {
  --bg: #101010;        /* page background */
  --bg-elev: #191919;   /* cards / elevated surfaces */
  --text: #F2F0EA;      /* primary text */
  --muted: #929292;     /* secondary text */
  --accent: #C8FF00;    /* accent color */
  --line: #2A2A2A;      /* borders / lines */
}
```

### Change fonts
The site uses Google Fonts (Space Grotesk and Inter) loaded in the `<head>` of each HTML file.  
To change fonts:
1. Pick fonts on [Google Fonts](https://fonts.google.com/).
2. Replace the `<link>` tags in the `<head>` of `index.html`, `projects.html`, `about.html`, and `404.html`.
3. Update `--font` and `--font-body` in `css/style.css`.

### Change text content
- **Home page:** edit `index.html`
- **About page:** edit `about.html`
- **Contact details:** update the email/Instagram placeholders in `index.html` and `about.html` (search for `your.email@example.com` and `yourhandle`)

### Add a new category
1. Add the category name to a project in `data/projects.js`.
2. Add a matching filter button in `projects.html` inside the `.filter-buttons` block:
   ```html
   <button class="filter-btn" data-filter="My New Category" aria-pressed="false">My New Category</button>
   ```
   The `data-filter` value must match the `category` value in your project data exactly.

---

## Upload to GitHub (Step by Step)

### 1. Create a GitHub repository
1. Go to [github.com/new](https://github.com/new).
2. Name it something like `pala-portfolio` (or any name you like).
3. Set it to **Public** (required for free GitHub Pages on personal accounts).
4. Do **not** add a README, .gitignore, or license (this project already has them).
5. Click **Create repository**.

### 2. Push the project
Open a terminal inside the `pala-portfolio` folder and run these commands:

```bash
cd pala-portfolio

git init
git add .
git commit -m "Initial commit: PALA portfolio website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```

Replace:
- `YOUR-USERNAME` with your GitHub username
- `YOUR-REPO` with your repository name

**Example:**
```bash
git remote add origin https://github.com/pala/pala-portfolio.git
```

### 3. Update after making changes
Whenever you add projects or edit the site:

```bash
git add .
git commit -m "Add new project: project name"
git push
```

The site will redeploy automatically after each push to `main`.

---

## Activate GitHub Pages

The repository includes a GitHub Actions workflow (`.github/workflows/deploy.yml`) that deploys the site automatically. You just need to enable Pages in your repo settings.

1. Open your repository on GitHub.
2. Go to **Settings** → **Pages** (in the left sidebar).
3. Under **Build and deployment** → **Source**, select **GitHub Actions**.
4. That's it. The workflow will run on the next push (or you can trigger it manually).

### Manual trigger (optional)
1. Go to the **Actions** tab in your repository.
2. Click **Deploy to GitHub Pages** in the left sidebar.
3. Click **Run workflow** → **Run workflow**.

### Your live URL
After deployment, your site will be available at:

```text
https://YOUR-USERNAME.github.io/YOUR-REPO/
```

Example:
```text
https://pala.github.io/pala-portfolio/
```

You can find the exact URL in:
- **Settings → Pages** (after it’s enabled), or
- The **Actions** run summary for the deploy workflow.

---

## How Automatic Deployment Works

The file `.github/workflows/deploy.yml` tells GitHub what to do:

1. **Trigger:** runs on every push to the `main` branch (and can also be run manually).
2. **Checkout:** pulls your repository files.
3. **Configure Pages:** sets up GitHub Pages.
4. **Upload artifact:** packages the whole static site.
5. **Deploy:** publishes it to GitHub Pages.

No build step, no dependencies, no paid services.

---

## Troubleshooting

### The site looks broken / CSS not loading
- Make sure GitHub Pages **Source** is set to **GitHub Actions** (not "Deploy from a branch" with a wrong folder).
- Confirm the workflow ran successfully in the **Actions** tab.
- All paths in this project are relative (e.g. `css/style.css`, not `/css/style.css`), so it works under `https://username.github.io/repo-name/`.

### Images don't show up
- Check that the filename in `data/projects.js` matches the actual file in `assets/images/` **exactly** (case-sensitive on GitHub Pages).
- Make sure the image was committed and pushed: `git add assets/images && git commit -m "Add images" && git push`.

### My new project doesn't appear
- Check `data/projects.js` for syntax errors (missing comma, missing quote, missing bracket).
- Open the browser console (F12 → Console) to see any JavaScript errors.
- Make sure the `id` is unique.

### The workflow fails
- Open the **Actions** tab and click the failed run to see the error.
- Make sure Pages is enabled and the source is set to **GitHub Actions**.
- Ensure the repository is public (or you have GitHub Pro/Team for private Pages).

### I want to use a custom domain
In **Settings → Pages → Custom domain**, enter your domain and follow GitHub's DNS instructions. This project will work fine with a custom domain because it uses relative paths.

### 404 page doesn't show on GitHub Pages
GitHub Pages automatically serves `404.html` from the root of your published site. This project includes one.

---

## Credits

- Designed and built for **Jay (Pala)**.
- Fonts: [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) & [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts.
- Built with plain HTML, CSS, and JavaScript.

---

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.  
You are free to personalize and use it for your own portfolio.
