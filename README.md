# Payal Singh | Business Analyst Portfolio

A personal portfolio website showcasing my experience in business analysis, data analysis, process improvement and workflow automation.

**Live site:** https://payalsinggh29.github.io

## Profile 

I'm Payal Singh a Business Data Analyst with 2 years of hands-on experience in data analysis, financial reporting, data visualization, and stakeholder engagement where I have delivered HR and Payroll system improvement initiatives for the City of Onkaparinga and Infosys and a Master of Business Analyst graduate. I turn complex datasets into clear, actionable insights using Power BI, SQL, Excel, Tableau, Python, and R. I believe in continuous learning, and staying hands-on with evolving technologies.

## Features

- Clean, modern layout with a **light / dark theme toggle** (remembers the visitor's choice)
- Hero with an "open to roles" status, clear calls to action and the tools I work with
- **Impact strip** with headline numbers
- **Case studies** written as Problem → What I did → Result, with filter buttons
- **Dashboards** gallery with live, interactive dashboards
- "How I work" process, grouped skills, experience timeline, education and certifications
- Contact section with email, copy-email button, LinkedIn and CV
- Responsive on desktop, tablet and mobile; respects "reduce motion" settings

## Built With

- HTML5 and plain CSS (no framework, no build step)
- [Inter](https://fonts.google.com/specimen/Inter) font from Google Fonts
- [Feather Icons](https://feathericons.com/) (inlined as SVG, so nothing extra loads)
- Hosted on [GitHub Pages](https://pages.github.com/)

The whole site is a single `index.html` file.

## Project Structure

```
payalsinggh29.github.io/
├── index.html                  # The entire website
├── README.md                   # This file
├── assets/
│   ├── profile.png             # Profile photo
│   └── Payal_Singh_Resume.pdf  # CV used by the Download CV buttons
└── dashboards/
    ├── kmart-sales.html        # Interactive dashboard
    └── thumbs/kmart-sales.jpg  # Card preview image (about 800x500)
```

## Run Locally

1. Download or clone this repository.
2. Double-click `index.html` to open it in your browser.

An internet connection is needed so the Tailwind, AOS and icon files can load.

## Deploy on GitHub Pages

1. Create a **public** repository named `payalsinggh29.github.io`.
2. Upload `index.html`, `README.md` and the `assets` folder.
3. Go to **Settings → Pages**.
4. Under **Branch**, select `main` and `/ (root)`, then click **Save**.
5. After 1–2 minutes, your site is live at `https://payalsinggh29.github.io`.

## Customise

| What to change | Where to find it in `index.html` |
|---|---|
| Colours (both themes) | Search for `--accent` near the top of the file |
| Headline numbers | Search for `IMPACT STRIP` |
| Add a case study | Search for `TO ADD A CASE STUDY` and copy one `<article class="case">` block |
| Add a dashboard | Search for `TO ADD A DASHBOARD` and follow the steps |
| Experience, skills and education text | Edit the matching section (`id="experience"`, `id="skills"`, and so on) |
| Icons | Copy the SVG for an icon from [feathericons.com](https://feathericons.com/) |

## Contact

- Email: payalsingh.ps29@yahoo.com
- LinkedIn: [linkedin.com/in/payalsinggh](https://www.linkedin.com/in/payalsinggh)
- Location: Adelaide, South Australia

## License

© Payal Singh. All rights reserved. Please don’t copy the personal content (text, photos or CV) from this site. The layout is yours to learn from.
