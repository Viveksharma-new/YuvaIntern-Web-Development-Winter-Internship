# YuvaIntern — Web Development Winter Internship

![Internship](https://img.shields.io/badge/YuvaIntern-Web%20Development%20Winter%20Internship-1D4ED8?style=flat)
![Duration](https://img.shields.io/badge/Duration-4%20Weeks%20(Dec%202026)-0F172A?style=flat)
![Progress](https://img.shields.io/badge/Progress-4%2F4%20Weeks%20Completed-10B981?style=flat)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-222222?style=flat&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat&logo=visualstudiocode&logoColor=white)

Central repository documenting all weekly tasks, source code, screenshots, performance audits, and reports for the **YuvaIntern Web Development Winter Internship** (`02-Dec-2026` – `30-Dec-2026`).

**Live Portfolio Website:** [https://viveksharma-new.github.io/vivek-portfolio/](https://viveksharma-new.github.io/vivek-portfolio/)  
**Deployment Repository:** [https://github.com/Viveksharma-new/vivek-portfolio](https://github.com/Viveksharma-new/vivek-portfolio)

---

## Weekly Progress Tracker

| Week | Task Title | Folder / Link | Status |
| :--- | :--- | :--- | :--- |
| **Week 1** | Build the Page Structure (Semantic HTML5 Portfolio) | [`week1/`](./week1) | Completed |
| **Week 2** | Style It with CSS (Responsive Layout) | [`week2/`](./week2) | Completed |
| **Week 3** | Add JavaScript (Interactive Features) | [`week3/`](./week3) | Completed |
| **Week 4** | Publish Your Website (GitHub Pages & PageSpeed Audit) | [`week4/`](https://github.com/Viveksharma-new/vivek-portfolio) &bull; [Live Site](https://viveksharma-new.github.io/vivek-portfolio/) | Completed |

---

## Repository Structure

```text
YuvaIntern-Web-Development-Winter-Internship/
├── README.md                                              # Main internship overview & progress tracker
├── week1/
│   ├── index.html                                         # Multi-section semantic HTML5 portfolio
│   ├── screenshot_week1_index.html.png                    # Full-page browser output screenshot
│   └── Week1_WebDev_Internship_Report_Vivek_Kumar.docx    # Week 1 submission report
├── week2/
│   ├── index.html                                         # Updated HTML5 portfolio linked to Google Fonts & CSS
│   ├── style.css                                          # Dark glassmorphism CSS3 stylesheet & media queries
│   ├── Screenshot/                                        # Desktop & mobile DevTools verification screenshots
│   └── Week2_WebDev_Internship_Report_Vivek_Kumar.docx    # Week 2 submission report
├── week3/
│   ├── index.html                                         # Interactive portfolio with theme toggle & validation markup
│   ├── style.css                                          # Theme-aware CSS variables (dark/light) & floating button styles
│   ├── script.js                                          # Vanilla JS interactivity (theme, email check, back-to-top)
│   └── Week3_WebDev_Internship_Report_Vivek_Kumar.docx    # Week 3 submission report
└── week4/
    ├── PageSpeed-Insights-12-27-2026_11_03_PM-desktop.jpg # Desktop PageSpeed Insights audit screenshot
    ├── PageSpeed-Insights-12-27-2026_11_03_PM-mobile.jpg  # Mobile PageSpeed Insights audit screenshot
    └── Week4_WebDev_Internship_Report_Vivek_Kumar.docx    # Week 4 final deployment & audit report
```

---

## Weekly Breakdown

### Week 1: Build the Page Structure ([Open Folder](./week1))

- **Objective:** Set up Visual Studio Code, review the [MDN HTML Basics Guide](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax), and construct a multi-section personal portfolio (`index.html`) using semantic HTML5.
- **Key Highlights:**
  - Implemented **23 distinct HTML5 tags** (covering all required tags: `<header>`, `<nav>`, `<section>`, `<img>`, `<ul>`, `<form>`, and `<footer>`).
  - Built Header & Navigation menu, About Me, Technical Skills list, 3 Featured Project cards (`<article>`), and an accessible Contact form (`name`, `email`, `message` with `required` validation).
  - Added descriptive `alt` attributes to **4/4 images** for accessibility.

<details>
<summary><strong>Click to view Week 1 Browser Preview & MDN Summary</strong></summary>

<br>

> **HTML Tags, Attributes, and Semantic Elements:**
> HTML (HyperText Markup Language) defines the structure of web pages using tags, attributes, and semantic elements. HTML tags are angle-bracket keywords (such as `<h1>` and `<p>`) that enclose content to tell the browser how to interpret and display it. Attributes sit inside an element's opening tag as name-value pairs (like `href`, `src`, or `alt`) to provide extra configuration, links, or accessibility metadata. Semantic elements (including `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>`) clearly describe the meaning and role of the content they wrap rather than only its appearance—improving search engine optimization, code readability, and screen-reader accessibility.

![Week 1 Portfolio Browser Screenshot](./week1/screenshot_week1_index.html.png)

</details>

---

### Week 2: Style It with CSS ([Open Folder](./week2))

- **Objective:** Style the portfolio with an external stylesheet (`style.css`), Google Fonts, interactive hover states, responsive CSS Grid/Flexbox layouts, and mobile viewport fixes via Chrome DevTools.
- **Key Highlights:**
  - Designed a dark slate glassmorphism theme using centralized `:root` CSS custom properties, `backdrop-filter: blur(12px)` cards, and Google Fonts (**Plus Jakarta Sans** & **Inter**).
  - Implemented responsive CSS Grid for the 3 project cards (**3 columns** on desktop &rarr; **2 columns** at `<= 900px` &rarr; **1 column** at `<= 640px`) paired with internal Flexbox card alignment (`margin-top: auto`).
  - Audited on **iPhone SE (`375×667`)** and **Pixel 7 (`412×915`)** in Chrome DevTools, fixing fixed-width image overflow, `<textarea cols="45">` container breakout, uneven card link alignment, and mobile button sizing.

---

### Week 3: Add JavaScript ([Open Folder](./week3))

- **Objective:** Study the [MDN JavaScript First Steps Guide](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting) and implement three interactive features in `script.js`.
- **Key Highlights:**
  - **Dark / Light Mode Toggle (`#theme-toggle`):** Switches `data-theme="light"` on `document.documentElement` to apply light-mode CSS tokens and saves user preference in `localStorage` (`"portfolio-theme"`).
  - **Contact Form Email Validation (`#contact-form`):** Uses `event.preventDefault()`, whitespace trimming, and regex validation (`/^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/`) to block empty or malformed emails with live error clearing on `input`.
  - **Scroll-Triggered "Back to Top" Button (`#back-to-top`):** Passive `scroll` listener reveals the fixed button when `window.scrollY > 300` and smoothly returns to the top via `window.scrollTo({ top: 0, behavior: "smooth" })`.

<details>
<summary><strong>Click to view Week 3 MDN JavaScript Summary</strong></summary>

<br>

> **Variables, Functions, and Events in JavaScript:**
> JavaScript brings interactivity to web pages through three foundational concepts: variables, functions, and events. Variables are named storage containers declared with `let` or `const` that hold dynamic values—such as a user's selected theme, form input text, or scroll position—so scripts can read and update state during execution. Functions are reusable blocks of code that accept input parameters, run defined logic (like validating an email pattern), and return results on demand without repeating code. Events are browser signals triggered by user actions or system changes—such as `click`, `submit`, `input`, or `scroll`—which event listeners detect to execute functions dynamically.

</details>

---

### Week 4: Publish Your Website ([Open Folder](./week4) | [Live Website](https://viveksharma-new.github.io/vivek-portfolio/))

- **Objective:** Publish the complete HTML, CSS, and JavaScript portfolio live for free using [GitHub Pages](https://docs.github.com/en/pages/quickstart), verify on laptop and smartphone, audit with [Google PageSpeed Insights](https://pagespeed.web.dev/), and define 5 next technical improvements.
- **Deployment Links:**
  - **Live URL:** [https://viveksharma-new.github.io/vivek-portfolio/](https://viveksharma-new.github.io/vivek-portfolio/) *(HTTPS enforced)*
  - **Source Repository:** [https://github.com/Viveksharma-new/vivek-portfolio](https://github.com/Viveksharma-new/vivek-portfolio)
- **Google PageSpeed Insights Results (`27-Dec-2026`):**

| Metric / Category | Mobile | Desktop |
| :--- | :---: | :---: |
| **Performance** | `91 / 100` | `100 / 100` |
| **Accessibility** | `100 / 100` | `100 / 100` |
| **Best Practices** | `100 / 100` | `100 / 100` |
| **SEO** | `100 / 100` | `100 / 100` |
| **First Contentful Paint (FCP)** | `1.2 s` | `0.3 s` |
| **Largest Contentful Paint (LCP)** | `1.8 s` | `0.4 s` |
| **Total Blocking Time (TBT)** | `0 ms` | `0 ms` |
| **Cumulative Layout Shift (CLS)** | `0.171` | `0.002` |
| **Speed Index** | `1.3 s` | `0.4 s` |

- **Next 5 Planned Improvements:**
  1. Eliminate Mobile CLS (`0.171` &rarr; `< 0.05`) using explicit layout dimensions and fallback font metric `size-adjust`.
  2. Replace external placeholder images with locally hosted compressed **WebP** screenshots (`loading="lazy"`, `fetchpriority="high"` on hero avatar).
  3. Self-host subsetted `.woff2` fonts with `font-display: swap` to eliminate render-blocking external CSS requests.
  4. Connect the contact form to a live static-compatible endpoint (Formspree / Web3Forms) using async `fetch()`.
  5. Add OS-level `prefers-color-scheme` and `prefers-reduced-motion` support, a skip-to-content link, Open Graph metadata, and JSON-LD `Person` schema.

---

## How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Viveksharma-new/YuvaIntern-Web-Development-Winter-Internship.git](https://github.com/Viveksharma-new/YuvaIntern-Web-Development-Winter-Internship.git)
   ```
2. **Open the repository folder:**
   ```bash
   cd YuvaIntern-Web-Development-Winter-Internship
   ```
3. **Run any week's task:**
   - Open the desired week folder (e.g., `week1/`, `week2/`, or `week3/`) and double-click `index.html`, **or**
   - Open the folder in **VS Code** and launch it using the **Live Server** extension.

---

## Author

- **Name:** Vivek Kumar
- **Internship:** Web Development Winter Internship — YuvaIntern
- **GitHub:** [@Viveksharma-new](https://github.com/Viveksharma-new)
- **Live Portfolio:** [viveksharma-new.github.io/vivek-portfolio](https://viveksharma-new.github.io/vivek-portfolio/)
