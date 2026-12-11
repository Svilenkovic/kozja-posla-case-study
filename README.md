<a href="https://www.kozjaposla.com/"><img src="media/cover.jpg" alt="Kozja posla, home page on a laptop and a phone" width="100%"></a>

# Kozja posla

A Croatian portal about wine, food, travel and theatre, moved from Wix to its own static site with all 193 articles on their old addresses.

**[kozjaposla.com](https://www.kozjaposla.com/)** · [Case study](https://svilenkovic.com/portfolio/kozja-posla) · [Srpski](README.sr.md)

> [!NOTE]
> Client project. The source code belongs to the client and stays in a private repository. This page describes what I built and how.

<table>
  <tr><td><b>Client</b></td><td>Kozja posla</td></tr>
  <tr><td><b>Industry</b></td><td>Portal about wine, food and travel</td></tr>
  <tr><td><b>Location</b></td><td>Croatia</td></tr>
  <tr><td><b>Type</b></td><td>Article portal</td></tr>
  <tr><td><b>My role</b></td><td>Redesign, development, migration, hosting and maintenance</td></tr>
  <tr><td><b>Stack</b></td><td>Python generator, Static HTML, WebP, RSS, JSON-LD</td></tr>
</table>

## About the project

Kozja posla is a personal portal with articles about wine, food, travel and theatre, written since 2023. It ran on Wix and moved to a site of its own, without losing anything Google already knew.

With three years of articles, the main risk in a move is broken links, so every one of the 193 articles kept its exact address, and so did the categories. Old Wix list pages and sitemaps redirect to the new archive and sitemap, and before launch I checked the Wix sitemap against ours article by article. The new design is a dark photo magazine, but the article body sits on a white page with black text, which the author asked for.

## What I built

- All 193 articles moved from Wix to the same addresses
- Redirects from old Wix list pages and sitemaps to the new archive
- Eight categories, an archive by year and search that runs in the browser
- A dark photo magazine design with a white reading page for the article body
- Every photo in three WebP sizes, so phones download only the one they need
- RSS and a sitemap built with every update

## Results

| | Performance | Accessibility | Best practices | SEO |
| :-- | :-: | :-: | :-: | :-: |
| Mobile | 99 | 100 | 100 | 100 |
| Desktop | 100 | 100 | 100 | 100 |

Lighthouse, lab test of the live site, December 2026.

## Screenshots

<table>
  <tr>
    <td width="68%" valign="top"><img src="media/desktop.webp" alt="Kozja posla, home page on a 1440 px screen"></td>
    <td width="32%" valign="top"><img src="media/mobile.webp" alt="Kozja posla, home page on a phone"></td>
  </tr>
</table>

---

<sub>Built by [D. Svilenković](https://svilenkovic.com).</sub>
