# Rally Base Frontend

**Educational front-end project | Amirhossein Goudarzi**

A motorsport-themed landing page with a video introduction, image gallery, searchable content cards and an FAQ panel. The page uses HTML, CSS and vanilla JavaScript; no backend is required.

## Run locally

From this project directory, with Python 3 installed:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000. Click Search and type `title-1` (or any part of a card title); clear the field to restore all cards. Use Forward in the gallery and FAQ in the footer to try the other interactions.

## Scope and limitations

This is a learning prototype with placeholder text and links, not a production motorsport website. No accounts, payments, server-side search or real contact service are provided. Mobile and accessibility coverage is not comprehensive. Third-party image and video redistribution rights have not been independently verified; confirm permission or replace these assets before public publication.

## Source and portfolio cleanup

Original repository: [fifthProject](https://github.com/Amirgz-83/fifthProject).

The `imges` directory was renamed to `images`, references were updated, and the page title and search behavior were improved. The video was re-encoded to 960-pixel width and audio removed for a smaller muted preview; the original video is retained in the source archive. Generated dependencies are excluded. The original npm manifest and lockfile are retained for historical reference; neither Bootstrap nor live-server is required for the supplied page.
