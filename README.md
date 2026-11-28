# Royal Palm Eatery — Pure HTML5 Website

## Project Name and Description
**Royal Palm Eatery** is a multi-page restaurant and dining website built strictly with semantic HTML5. The project showcases document architecture, accessible navigation, multi-folder relative paths, structured food menus in data tables, and a complete table reservation/application form without any CSS, JavaScript, or external frameworks.

## Pages Included
- `index.html` — Homepage featuring restaurant highlights, signature dishes, welcome media, and introductory steps.
- `about.html` — Our culinary story, chef profiles, and core dining values organized using a description list.
- `services.html` — Accessible data table presenting the full menu categories, dietary tags, and pricing, plus catering services.
- `blog.html` — Food news articles, seasonal recipes, and behind-the-scenes chef stories.
- `contact.html` — Location address, telephone/email links, operating hours, and contact details.
- `pages/application.html` — Comprehensive table reservation and event inquiry form located in a child directory to demonstrate parent-folder (`../`) relative paths.

## HTML Features Used
- **Document & Metadata Structure:** `<!DOCTYPE html>`, `<html lang="en">`, `<meta charset="UTF-8">`, viewport configuration, and unique `<title>` elements per page.
- **Semantic Landmarks:** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>`.
- **Text & List Semantics:** Logical `<h1>`–`<h2>` headings, paragraphs, `<strong>`, `<em>`, unordered lists (`<ul>`), and description lists (`<dl>`, `<dt>`, `<dd>`).
- **Links & Cross-Folder Paths:** Internal relative page links, cross-folder paths (`../index.html`), and email links (`mailto:`).
- **Media & Figures:** Food photography figures (`<figure>`) with descriptive `alt` text and `<figcaption>`, plus an HTML5 `<audio>` player with controls.
- **Accessible Data Table:** `<table>` with `<caption>`, `<thead>`, `<tbody>`, and `<th scope="col">` headers.
- **Accessible Forms:** `<form>`, explicit `<label for="...">` bindings, input types, and submission controls.

## What I Learned
- How semantic elements create clear, readable document structures without visual styling.
- How relative paths work when navigating between root files and subfolders (`pages/`).
- How accessibility features like table headers and form labels make websites usable for everyone.

## Challenges Encountered
- **Cross-Folder Linking:** Ensuring links inside `pages/application.html` correctly use `../` to access root assets.
- **Form Constraint Validation:** Configuring input attributes so browsers properly validate details without JavaScript.

## Resources and Media Licences / Attributions
- **W3C Nu HTML Checker:** [https://validator.w3.org/nu/](https://validator.w3.org/nu/) — Used for validating all HTML documents.
- **MDN Web Docs:** [https://developer.mozilla.org/](https://developer.mozilla.org/) — Reference for semantic elements and form attributes.
- **Images & Media:** Original or open-source public domain sample assets used for restaurant figures and audio.