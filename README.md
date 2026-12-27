<a id="top"></a>

<div align="center">

<img src="assets/images/Logo.webp" alt="V1 Portfolio logo" width="80" height="80">

<h1>V1 Portfolio</h1>

<p><strong>A fast, framework-free portfolio that shows clients and employers what Muhammad Tanveer Abbas builds on the web.</strong></p>

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0EA5E9?style=flat-square" alt="License: MIT"></a>
</p>

<p>
  <a href="https://tanveer-v1-portfolio.netlify.app/"><img src="https://img.shields.io/badge/Live_app-00C7B7?style=for-the-badge&logo=netlify&logoColor=white" alt="Live app"></a>
</p>

<a href="https://tanveer-v1-portfolio.netlify.app/"><img src="docs/images/og.png" alt="V1 Portfolio: Web developer and designer portfolio without frameworks" width="100%"></a>

<p>
  <a href="#features"><img src="https://api.iconify.design/lucide/sparkles.svg?color=%23F59E0B" width="14" height="14" alt=""> Features</a> ·
  <a href="#setup"><img src="https://api.iconify.design/lucide/rocket.svg?color=%23EF4444" width="14" height="14" alt=""> Setup</a> ·
  <a href="#structure"><img src="https://api.iconify.design/lucide/folder-tree.svg?color=%230EA5E9" width="14" height="14" alt=""> Structure</a> ·
  <a href="#case-study"><img src="https://api.iconify.design/lucide/book-open.svg?color=%2310B981" width="14" height="14" alt=""> Case study</a> ·
  <a href="#learnings"><img src="https://api.iconify.design/lucide/lightbulb.svg?color=%23F97316" width="14" height="14" alt=""> Learnings</a>
</p>

</div>

<a id="overview"></a>

## <img src="https://api.iconify.design/lucide/info.svg?color=%230EA5E9" width="22" height="22" alt=""> Overview

**Problem:** Visitors need to see who Muhammad Tanveer Abbas is, what he builds, and how to reach him, quickly, on any device.

**Solution:** V1 Portfolio takes a page request, serves plain HTML, CSS and JavaScript from Netlify, and returns a fast, responsive page with the dark or light theme the visitor chose last time.

> [!NOTE]
> Status: live. Last verified on 23 December 2026.

<a id="features"></a>

## <img src="https://api.iconify.design/lucide/sparkles.svg?color=%23F59E0B" width="22" height="22" alt=""> Features

| Feature | What you can do | What you get |
|---|---|---|
| <img src="https://api.iconify.design/lucide/sun-moon.svg?color=%23F59E0B" width="14" height="14" alt=""> **Theme toggle** | Switch between dark and light | The choice is saved in localStorage and a cookie, and follows you across pages and open tabs |
| <img src="https://api.iconify.design/lucide/menu.svg?color=%230EA5E9" width="14" height="14" alt=""> **Mobile menu** | Open the menu on a small screen | A mini menu that closes on link click or outside tap |
| <img src="https://api.iconify.design/lucide/mouse-pointer-2.svg?color=%2310B981" width="14" height="14" alt=""> **Smooth anchors** | Jump to Intro, Expertise or Contact | Native CSS smooth scrolling with a fixed-header offset, instant for reduced-motion users |
| <img src="https://api.iconify.design/lucide/zap.svg?color=%23F97316" width="14" height="14" alt=""> **Zero build step** | Open index.html or serve the folder | The site runs with no install, no bundler and no dependencies |
| <img src="https://api.iconify.design/lucide/layout-grid.svg?color=%2306B6D4" width="14" height="14" alt=""> **Projects page** | Browse four project cards | Each card shows stack tags, a live preview link and a GitHub link |
| <img src="https://api.iconify.design/lucide/search.svg?color=%233B82F6" width="14" height="14" alt=""> **Share-ready metadata** | Paste a link anywhere | Canonical, Open Graph and X tags, JSON-LD, sitemap.xml, robots.txt and llms.txt |
| <img src="https://api.iconify.design/lucide/smartphone.svg?color=%2314B8A6" width="14" height="14" alt=""> **Installable manifest** | Add the site to a home screen | site.webmanifest with 32, 192 and 512 pixel icons and theme colors |
| <img src="https://api.iconify.design/lucide/monitor-smartphone.svg?color=%2322C55E" width="14" height="14" alt=""> **Responsive layout** | Read on a phone, tablet or desktop | Fluid sections, a fixed header and 44 pixel touch targets |
| <img src="https://api.iconify.design/lucide/unlink.svg?color=%23EF4444" width="14" height="14" alt=""> **404 page** | Open a missing address | A styled not found page with a real 404 status, two ways back, and noindex |

<a id="setup"></a>

## <img src="https://api.iconify.design/lucide/rocket.svg?color=%23EF4444" width="22" height="22" alt=""> Setup

**You need:** a modern browser, plus Python 3 or Node.js if you want to serve the folder locally.

```bash
git clone https://github.com/MuhammadTanveerAbbas/V1-Portfolio.git
cd V1-Portfolio
```

There is no install step: no package.json, no dependencies and no build. Serve the folder and open it:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000. You should see the TANVEER header, the name banner and the theme toggle.

<details>
<summary><strong>All commands</strong></summary>

| Command | What it does |
|---|---|
| `python3 -m http.server 8000` | Serves the site at http://localhost:8000 |
| `npx serve .` | Alternative static server if Node.js is installed |

There is no build, lint, typecheck or test command to run.

</details>

<details>
<summary><strong>Troubleshooting</strong></summary>

| Problem | Cause | Fix |
|---|---|---|
| The page stays blank | JavaScript is off, so the inline script that reveals the page never runs | Enable JavaScript |
| Custom fonts do not load | fonts.cdnfonts.com is blocked or offline | Nothing breaks: the font stacks fall back to system fonts |
| The theme resets on every visit | localStorage and cookies are both blocked, for example in strict private mode | Allow cookies for the site |

</details>

<a id="usage"></a>

## <img src="https://api.iconify.design/lucide/mouse-pointer-click.svg?color=%2310B981" width="22" height="22" alt=""> Usage

1. Open the live site or index.html.
2. Move through the page with the header links: Intro, Expertise, Projects, Contact.
3. Press the sun or moon button to switch theme. It is remembered on the next visit.
4. Open Projects to browse the four cards, each with a live Preview and a GitHub link.
5. Reach out from Contact (email, LinkedIn, GitHub, X), also repeated in the footer.

### Featured projects

| Project | Stack | Links |
|---|---|---|
| **Validax** | HTML, CSS, JavaScript | [Preview](https://validax.netlify.app/) · [GitHub](https://github.com/MuhammadTanveerAbbas/Validax-Email-Validation) |
| **CineSearch** | React, Tailwind, TMDB | [Preview](https://cinesearch-movies.vercel.app/) · [GitHub](https://github.com/MuhammadTanveerAbbas/CineSearch) |
| **MacBook Animation** | React, Tailwind, Three.js | [Preview](https://macbook-animation.vercel.app/) · [GitHub](https://github.com/MuhammadTanveerAbbas/Macbook-Animation) |
| **AI Summarizer** | React, Tailwind, Web API | [Preview](https://url-ai-summarizer.vercel.app/) · [GitHub](https://github.com/MuhammadTanveerAbbas/ai-summarizer-app) |

<a id="architecture"></a>

## <img src="https://api.iconify.design/lucide/network.svg?color=%2306B6D4" width="22" height="22" alt=""> Architecture

```mermaid
flowchart LR
    U["Visitor"] --> B["Browser"]
    B --> N["Netlify static hosting"]
    N --> S["HTML, CSS and JavaScript pages"]
    B --> F["CDNFonts font CSS"]
    B --> T["localStorage and cookie"]
```

| Area | Tool and version | Role |
|---|---|---|
| Framework | None (vanilla) | Three static pages, no component framework |
| Language | HTML5, CSS3, JavaScript | Markup, one shared stylesheet, theme and menu logic |
| Data | localStorage and a cookie | Stores the theme choice, the cookie is the fallback |
| Services | Netlify | Hosts the live site. Without it the site is not online |
| Fonts | CDNFonts | Serves Devil Breeze and Bimbo. Without it the fallback stacks apply |

**Security:** There is no server, no database and no secrets. Everything ships as static files, and the only data stored is the visitor's theme choice.

<a id="structure"></a>

## <img src="https://api.iconify.design/lucide/folder-tree.svg?color=%230EA5E9" width="22" height="22" alt=""> Structure

```text
V1-Portfolio/
    index.html                  Home: banner, intro, expertise, contact, footer
    404.html                    Not found page, served by Netlify for missing URLs
    pages/
        projects.html           Four project cards with preview and GitHub links
    assets/
        css/
            style.css           All layout, theme and responsive styles
        js/
            theme.js            Applies and saves the dark or light theme
            app.js              Comment noting that anchor scrolling is CSS-only
        icons/
            favicon.svg         Real favicon, white square with the logo
            favicon-32x32.png   Tab icon
            apple-touch-icon.png  iOS home screen icon
            icon-192.png        Manifest icon
            icon-512.png        Manifest icon
        images/
            Logo.webp           Logo used in this README header
            og-image.png        1200 by 630 social card
    docs/
        images/
            og.png              Social card copy for this README (generated)
    site.webmanifest            PWA name, colors and icons
    robots.txt                  Allows all crawlers, points to the sitemap
    sitemap.xml                 Lists the two public pages
    llms.txt                    Short map of the site for AI agents
    README.md                   This file
    LICENSE                     MIT license
```

### <img src="https://api.iconify.design/lucide/file-code.svg?color=%23F97316" width="18" height="18" alt=""> Key files

| File | What it does | Why it exists | How it connects |
|---|---|---|---|
| `index.html` | Home page with banner, intro, expertise, contact and footer, plus the inline menu and footer-glow script | The single landing page | Loads style.css and theme.js, links to projects.html |
| `pages/projects.html` | Projects page with an inline SVG icon sprite and four cards | Shows real shipped work with live links | Reuses style.css and theme.js from the parent folder |
| `404.html` | Not found page with the giant 404, ghost word art and two ways back | Netlify serves it for any missing URL, with a real 404 status | Uses root-absolute paths because it can be served at any depth, sets noindex, and is kept out of sitemap.xml |
| `assets/css/style.css` | Reset, header, navigation, theme toggle, mobile menu, light theme, sections, typography, contact, signature, responsive rules, projects page, footer, 404 page, 1232 lines in 18 commented sections | One stylesheet keeps every page visually identical | Linked from all three pages |
| `assets/js/theme.js` | Reads localStorage, then a cookie, else prefers-color-scheme, toggles body.light-theme, updates the theme-color meta, saves the choice, syncs tabs with the storage event | The theme must not flash or reset between pages | Loaded on every page before the inline reveal script |
| `assets/js/app.js` | Documents that anchor scrolling lives in CSS (scroll-behavior and scroll-padding-top) | Keeps the decision visible | Not referenced by either page |
| `site.webmanifest` | App name, short name, colors and 32, 192, 512 icons | Makes the site installable | Linked in every head |
| `robots.txt` | Allows all crawlers and points at the sitemap | Keeps pages discoverable | Read by crawlers at the site root |
| `sitemap.xml` | Lists / and /pages/projects.html | Tells search engines which pages are public | Referenced from robots.txt |
| `llms.txt` | H1 name, summary blockquote, page and link sections | Optional aid for AI agents | Served at the site root |

<a id="tech-stack"></a>

## <img src="https://api.iconify.design/lucide/layers.svg?color=%233B82F6" width="22" height="22" alt=""> Tech stack

| Tool | Role |
|---|---|
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-original.svg" width="20" height="20" alt="HTML5"> **HTML5** | Page structure for every page |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-original.svg" width="20" height="20" alt="CSS3"> **CSS3** | One shared stylesheet with custom properties and media queries |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg" width="20" height="20" alt="JavaScript"> **JavaScript** | Theme persistence, mobile menu, footer glow |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" width="20" height="20" alt="Git"> **Git** | Version control |
| <img src="https://api.iconify.design/skill-icons/github-light.svg" width="20" height="20" alt="GitHub"> **GitHub** | Hosts the repository |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/netlify/netlify-original.svg" width="20" height="20" alt="Netlify"> **Netlify** | Static hosting for the live site |

<a id="how-it-works"></a>

## <img src="https://api.iconify.design/lucide/workflow.svg?color=%2314B8A6" width="22" height="22" alt=""> How it works

1. **Request:** the browser loads index.html. The head links the manifest, the CDN fonts and style.css. An inline style that hides the page until the scripts run holds it back, so the wrong theme never flashes.
2. **Theme:** theme.js runs at the end of the body. It reads localStorage, then the cookie, then prefers-color-scheme, toggles `body.light-theme`, updates the theme-color meta, and saves the choice on click.
3. **Reveal:** an inline script restores visibility and opacity, wires the mobile mini menu, and adds the pointer glow to the footer wordmark.
4. **Navigation:** anchor scrolling is CSS-only, `scroll-behavior: smooth` with `scroll-padding-top: 4.5rem`, with an instant jump for reduced-motion users.
5. **Projects:** pages/projects.html repeats the same head, theme script and footer, then renders four static cards that link to a live preview and a repository each.
6. **Failure:** if localStorage throws (private mode), theme.js falls back to the cookie. If the CDN fonts fail, the font stacks fall back to system fonts.

<a id="case-study"></a>

## <img src="https://api.iconify.design/lucide/book-open.svg?color=%2310B981" width="22" height="22" alt=""> Case study

**Context:** Muhammad Tanveer Abbas, a web developer and designer, needed a personal portfolio that shows his work and contact details without a framework or a build pipeline.

**Problem:** The site has to load fast on any device, keep one visual identity across every page, and remember each visitor's theme between visits.

**Constraints:** Static hosting on Netlify, plain HTML, CSS and JavaScript, no dependencies, no package manager.

**Approach:** Three static pages that share one stylesheet and one theme script, a manifest with icons for installability, and full social and search metadata.

| Decision | Chosen | Alternative | Reason | Cost of this choice |
|---|---|---|---|---|
| Framework | None, vanilla HTML, CSS and JS | React or Next.js | Three static pages need no runtime or build | Markup repeats across pages, no components |
| Styling | One shared style.css | Per-page styles | Every page looks identical and the file is cached once | A single 1232-line file to navigate |
| Theme storage | localStorage with a cookie fallback | localStorage only | Storage can throw, for example in private mode, so the cookie keeps the choice | The theme lives in two places and must stay in sync |
| Menu logic | Inline script on every page | Shared file in assets/js | Nothing extra to load for a small site | The same code is duplicated and can drift |
| Project icons | Inline SVG symbol sprite | Icon font or image files | No extra request, and icons inherit currentColor | Long markup inside the page |

**Outcome:** No metrics were measured. What works today: the pages share the theme across tabs, the site installs from the manifest, and the metadata, sitemap and robots file describe the public pages.

<a id="learnings"></a>

## <img src="https://api.iconify.design/lucide/lightbulb.svg?color=%23F97316" width="22" height="22" alt=""> Learnings

| Challenge | What I learned | What I would change |
|---|---|---|
| The theme is stored twice, in localStorage and a cookie | Two sources need one read order, localStorage first, then the cookie | Hide storage behind one small function with one key |
| The menu and footer glow script is copied into every page | Shared behavior copied per page drifts apart over time | Move it into assets/js and load it once |
| One stylesheet has grown to 1232 lines | Section comment banners keep a long file navigable | Split into base, components and page styles if it grows further |
| Fonts come from a third-party CDN | External CSS can fail, so the font stacks must carry the design | Self-host the two fonts if offline rendering matters |

<a id="deployment"></a>

## <img src="https://api.iconify.design/lucide/cloud-upload.svg?color=%230EA5E9" width="22" height="22" alt=""> Deployment

The site is static, so the folder deploys as-is. It is live on Netlify:

```bash
# Optional, with the Netlify CLI installed
netlify deploy --prod --dir .
```

Then check:

1. [ ] Home and Projects open, and the theme toggle sticks after a reload.
2. [ ] assets/images/og-image.png, robots.txt, sitemap.xml and llms.txt resolve at the root.
3. [ ] Both pages show their own title and canonical URL in the page source.
4. [ ] A made-up URL shows 404.html with a 404 status, and its header, buttons and footer all work.

<a id="limitations"></a>

## <img src="https://api.iconify.design/lucide/triangle-alert.svg?color=%23F59E0B" width="22" height="22" alt=""> Limitations

1. There is no server, database or form backend, so the contact links open email or social apps instead of sending a message in place.
2. The Projects cards are static markup, so adding a project means editing pages/projects.html by hand.
3. Fonts load from fonts.cdnfonts.com, so offline use falls back to system fonts.
4. The header and footer are duplicated in all three HTML files, so a change must be made in each one.

<a id="contributing"></a>

## <img src="https://api.iconify.design/lucide/git-pull-request.svg?color=%2322C55E" width="22" height="22" alt=""> Contributing

Make one focused change per pull request. There is no automated test suite, so open every page, toggle the theme and check the Projects links before opening one. Report security issues privately to muhammadtanveerabbas.contact@gmail.com.

<a id="license"></a>

## <img src="https://api.iconify.design/lucide/scale.svg?color=%233B82F6" width="22" height="22" alt=""> License

Released under the MIT license. See [LICENSE](LICENSE).

<a id="community"></a>

## <img src="https://api.iconify.design/lucide/users.svg?color=%2314B8A6" width="22" height="22" alt=""> Community

<a href="https://github.com/MuhammadTanveerAbbas/V1-Portfolio"><img src="https://api.iconify.design/lucide/star.svg?color=%23F59E0B" width="14" height="14" alt=""> Star the repo</a> ·
<a href="https://github.com/MuhammadTanveerAbbas/V1-Portfolio/issues"><img src="https://api.iconify.design/lucide/message-circle.svg?color=%230EA5E9" width="14" height="14" alt=""> Feature requests</a> ·
<a href="https://github.com/MuhammadTanveerAbbas/V1-Portfolio/releases"><img src="https://api.iconify.design/lucide/rocket.svg?color=%23EF4444" width="14" height="14" alt=""> Releases</a> ·
<a href="https://muhammadtanveerabbas.vercel.app"><img src="https://api.iconify.design/lucide/globe.svg?color=%2310B981" width="14" height="14" alt=""> Website</a> ·
<a href="https://tanveer-resume.netlify.app"><img src="https://api.iconify.design/lucide/file-text.svg?color=%23F97316" width="14" height="14" alt=""> Resume</a> ·
<a href="https://github.com/muhammadtanveerabbas"><img src="https://api.iconify.design/skill-icons/github-light.svg" width="16" height="16" alt=""> GitHub</a> ·
<a href="https://x.com/m_tanveerabbas"><img src="https://api.iconify.design/simple-icons/x.svg?color=%2394A3B8" width="14" height="14" alt=""> X</a> ·
<a href="https://linkedin.com/in/muhammadtanveerabbas"><img src="https://api.iconify.design/logos/linkedin-icon.svg" width="15" height="15" alt=""> LinkedIn</a> ·
<a href="https://github.com/MuhammadTanveerAbbas/V1-Portfolio/pulls"><img src="https://api.iconify.design/lucide/code.svg?color=%2306B6D4" width="14" height="14" alt=""> Contribute</a>
