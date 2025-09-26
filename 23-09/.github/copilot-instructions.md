# Copilot Instructions for This Project

## Project Overview
This is a static web project for "Cuppon", a coupon/deals landing page. The project uses HTML, Bootstrap 5, custom CSS, and Font Awesome. There is no backend or build system; all files are static and served as-is.

## Key Files & Structure
- `index.html`: Main landing page with Bootstrap-based layout, cards for deals, a newsletter form, and a footer.
- `assets/css/style.css`: Custom styles for branding and layout tweaks.
- `assets/img/`: Contains all images used in the cards and branding.
- `script.js`: Placeholder for JavaScript (currently empty or minimal).

## Patterns & Conventions
- **Bootstrap 5** is used for layout, grid, and components. Prefer Bootstrap classes for responsiveness and spacing.
- **Custom styles** should go in `assets/css/style.css`. Avoid inline styles in HTML.
- **Images** are referenced with relative paths from the `assets/img/` directory.
- **Card components** follow a consistent structure: image, title, description, location, price (old/new), and are grouped in a Bootstrap grid.
- **Newsletter form** is present but not connected to any backend. If adding JS, keep it unobtrusive and in `script.js`.

## Developer Workflow
- No build or test steps are required. Open `index.html` directly in a browser to view changes.
- For new features, copy existing card or section patterns for consistency.
- Use Bootstrap and Font Awesome CDN links as in `index.html` for any new pages.

## Integration & Dependencies
- Bootstrap 5 and Font Awesome are loaded via CDN. No local installation or npm is used.
- No backend, API, or dynamic data. All content is static.

## Examples
- To add a new deal, duplicate a card `<div class="col-md-4">...</div>` in the cards section of `index.html`.
- To add custom styles, edit `assets/css/style.css` and reference classes in your HTML.

## Additional Notes
- Keep markup semantic and accessible (use headings, alt text, etc.).
- Maintain visual consistency with the provided images and Bootstrap theme.
- If adding interactivity, keep JavaScript minimal and unobtrusive.

---
For questions or major changes, review the structure of `index.html` and `assets/css/style.css` for project conventions.