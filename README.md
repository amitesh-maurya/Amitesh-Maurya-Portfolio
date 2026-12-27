# Amitesh Maurya: Portfolio

Personal portfolio and research site, live at [amiteshmaurya.com](https://amiteshmaurya.com).

It is a full-stack project: a Next.js site, a REST API behind it, and a private content management system used to publish everything on the site.

> The source code is in a private repository. This repository holds only this README and the license.
  
## What is on the site

| Section | What it contains |
| --- | --- |
| **Projects** | Selected work, each with its own detail page |
| **Case studies** | Longer write-ups of how a project was planned and built |
| **Blog** | Articles with a table of contents and reader comments |
| **Services** | What I offer |
| **Research** | Research projects, publications, a presentation and a page for collaboration |
| **Live demos** | Machine learning demos that run in the browser: object detection, face detection and a face recognition pipeline |
| **About** | Background, skills, experience and education |
| **Contact** | Separate forms for project inquiries and general messages |

Visitors can also leave a testimonial. It appears on the site only after it has been reviewed.

## Features

### For visitors

- Light and dark themes
- Responsive layout, from phones to wide screens
- Fast pages: content is rendered on the server and cached, then refreshed when something is published
- Search engine support: a sitemap, page metadata and social sharing previews

### For publishing

- A rich text editor for articles, case studies and project pages
- Drafts, with a preview of the page before it goes public
- A media library for images and video
- Page sections that can be shown, hidden and reordered by drag and drop
- Search engine settings for each page
- An inbox for contact messages and a review queue for testimonials

## Stack

| Area | Technologies |
| --- | --- |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript and JavaScript |
| **Styling** | Tailwind CSS 4 with custom design tokens, Radix UI, Framer Motion |
| **Editor** | Tiptap, with content stored as structured JSON |
| **Machine learning** | TensorFlow.js with COCO-SSD, face-api.js |
| **Backend** | Node.js, Express 5, MongoDB with Mongoose |
| **Storage and caching** | Cloudflare R2 for media, optional Redis cache |
| **Quality** | ESLint, Jest, GitHub Actions |
| **Hosting** | Vercel, with Vercel Analytics and Speed Insights |

## Architecture

```mermaid
flowchart LR
    V[Visitor] --> W[Next.js site]
    A[Admin] --> W
    W --> API[REST API]
    API --> DB[(MongoDB)]
    API --> M[(Media storage)]
    API --> C[(Cache)]
```

- **The site** renders pages on the server from published content and caches them. When content changes, only the affected pages are refreshed.
- **The API** owns all content, media and messages.
- **The admin area** talks to the API through the site's own server, so sign-in tokens are never readable by scripts in the browser.

## Security

- Sign-in with short-lived access tokens and rotating refresh tokens, and role-based access for admin actions
- All input is validated and sanitised on the server
- Rich text is checked against a list of allowed elements before it is saved, and rendered as components, never as raw HTML
- Uploaded files are checked by their actual contents, not by their file extension
- Rate limiting on the API, with stricter limits on sign-in and on public forms
- Standard HTTP security headers

## Contact

- Website: [amiteshmaurya.com](https://amiteshmaurya.com)
- LinkedIn: [linkedin.com/in/amitesh-maurya](https://www.linkedin.com/in/amitesh-maurya)
- GitHub: [github.com/amitesh-maurya](https://github.com/amitesh-maurya)
- Email: [aamiteshmaurya@gmail.com](mailto:aamiteshmaurya@gmail.com)

## License

MIT. See [LICENSE](LICENSE).
