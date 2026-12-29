# Quantbado Tech | كوانت بادو تك

Public editorial content for https://quantbado.online/. No credentials or server configuration belong here.

Each article is one UTF-8 JSON file in `articles/`, named `<slug>.json`. Fields: `slug` (lowercase ASCII letters, digits and hyphens), `date` (YYYY-MM-DD), `category` (ai, win, mob, guides, sec), `title`, `description` (plain text), `intro` (plain text), `sections` (array of objects with `heading` and `paragraphs` array of plain text), `diagram` (three short Arabic labels), `sources` (array of objects with `title` and `url` using HTTPS), `related` (array of existing article slugs). No HTML, scripts or executable files. Only publish original reviewed content with real sources. Existing slugs must not be overwritten. The Windows publisher builds pages locally and updates navigation and sitemap.
