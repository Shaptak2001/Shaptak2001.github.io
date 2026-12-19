# Shaptak Saha — Developer Portfolio

A fast, responsive, zero-dependency personal portfolio website built for **GitHub Pages** (`https://shaptak2001.github.io/cv`).

## Features
- **Dark & Light Mode Toggle** (saved in browser localStorage)
- **Interactive Terminal Card** showcasing your core stack
- **Filterable Project Cards** (All / Full-Stack / Backend & DB / AI & ML)
- **CV Download Button** (just drop your `Shaptak_Saha_CV.pdf` into the root folder)
- **Copy-to-Clipboard Email** & static-friendly contact form

## How to Publish on GitHub Pages (Free)
1. Go to GitHub and create a new **public** repository named exactly:
   `cv`
2. Upload `index.html`, `styles.css`, `script.js`, and your `Shaptak_Saha_CV.pdf` to the root of the repository.
3. Go to **Settings → Pages**, set **Source** to `Deploy from a branch`, choose `main` / `/ (root)`, and click **Save**.
4. In 1–2 minutes, your portfolio will be live at **https://shaptak2001.github.io/cv**.

## Quick Customizations
- **Project Repo Links:** In `index.html`, replace the `https://github.com/Shaptak2001` links on each project card with the direct repository URLs.
- **Contact Form Backend (Optional):** To receive form submissions without opening an email app, create a free endpoint at [Formspree](https://formspree.io) and set `<form action="YOUR_URL" method="POST">`.
