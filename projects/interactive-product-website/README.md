# Interactive Product Website

**Educational front-end project | Amirhossein Goudarzi**

A product interface with theme switching, dynamically loaded product and footer content, and a mock customer feedback form.

## Technologies

HTML, CSS, JavaScript, Tailwind CSS configuration, JSON Server.

## Local setup

Run from this project directory with Node.js 22 (or a compatible Node.js version) and Python 3:

```bash
npm ci
npm run json
```

Keep the mock API running on port 3000. In a separate terminal, from the same directory:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Open http://localhost:8000. Run only one API project at a time because they share port 3000. Use fictional data only; POST requests modify `db.json` locally. Restore the original empty submission collection before sharing changes. Remote image URLs require internet access and may stop working.

## Status and limitations

Uses a local mock API for product and footer content and customer submissions. The Tailwind configuration and original stylesheet are included; Tailwind compilation is not required for the supplied CSS. The project retains placeholder content and some incomplete interactions. It is not a production application, and accessibility and mobile compatibility have not been comprehensively verified.

## Source and portfolio cleanup

Original repository: [secondProject](https://github.com/Amirgz-83/secondProject).

Descriptive page title, removal of previous form submissions from the mock database, JSON request headers and successful-submission field reset. Generated dependencies are excluded; the original npm manifest and lockfile are preserved. Third-party images and branding remain subject to their respective rights; redistribution permissions have not been verified.
