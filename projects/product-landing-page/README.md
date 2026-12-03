# Product Landing Page

**Educational front-end project | Amirhossein Goudarzi**

A product landing-page exercise with a Swiper carousel, navigation, product cards, a parallax-style section and a contact form layout.

## Technologies

HTML, CSS, JavaScript, Swiper, Font Awesome.

## Local setup

Run from this project directory with Node.js 22 (or a compatible Node.js version) and Python 3:

```bash
npm ci
python -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000. Internet access is needed for Font Awesome icons.

## Status and limitations

Static prototype. The contact form is deliberately non-submitting; navigation placeholders are retained. The project retains placeholder content and some incomplete interactions. It is not a production application, and accessibility and mobile compatibility have not been comprehensively verified.

## Source and portfolio cleanup

Original repository: [firstProject](https://github.com/Amirgz-83/firstProject).

Relative asset/CSS paths, descriptive page title, disabled demo contact submission and system-font fallback; Font Awesome is loaded from its versioned CDN instead of bundling fonts. Generated dependencies are excluded; the original npm manifest and lockfile are preserved. Third-party images and branding remain subject to their respective rights; redistribution permissions have not been verified.
