# Risij.uk Blog - Static HTML & CSS

This is a fully static blog website for Risij.uk, built using only pure HTML and CSS. It is designed to be lightweight, fast, SEO-friendly, and easy to maintain.

## Project Choices

- **Language:** English
- **Theme:** SilentBlog (Minimalist, clean, with a focus on content)
- **Font:** Inter (Sans-Serif for readability)
- **Tone of Voice:** Informative & Straightforward

## File Structure

- `index.html`: The main homepage of the blog.
- `offers.html`: A page dedicated to showcasing current offers, linking to articles.
- `news.html`: A news or updates page, similar in structure to the offers page.
- `about.html`: Contains information about the Risij.uk mission and team.
- `contact.html`: Provides contact information and a simple contact details section.
- `styles.css`: The single stylesheet containing all the CSS for the entire site. It is responsive and uses a mobile-first approach.
- `article-*.html`: Individual pages for each blog post. This project includes three template articles (`article-aldi-offers.html`, `article-tesco-offers.html`, `article-lidl-offers.html`) which can be duplicated and modified to create new posts.
- `README.md`: This file.

## Features

- **Purely Static:** No JavaScript, frameworks, or libraries. This ensures maximum performance and security.
- **Responsive Design:** Built with CSS Flexbox and Grid, the layout adapts seamlessly from mobile devices to desktops.
- **SEO Optimized:** Uses semantic HTML5 tags (`<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, `<footer>`), unique `<h1>` tags on each page, and meta descriptions/keywords.
- **Modern & Clean UI:** The "SilentBlog" theme provides a professional, distraction-free reading experience.
- **Maintainable CSS:** Uses CSS variables for colors and fonts, making it easy to customize the theme.

## How to Use

1.  **Clone/Download:** Get all the files into a local directory.
2.  **Open `index.html`:** Open the `index.html` file in your web browser to view the homepage.
3.  **To Add a New Article:**
    -   Duplicate one of the existing `article-*.html` files.
    -   Rename it to something relevant (e.g., `article-morrisons-deals.html`).
    -   Update the content inside the new file: title, meta tags, article body, etc.
    -   Add a link to your new article on the `index.html`, `offers.html`, and `news.html` pages in the articles section.
    -   Update the "Related Articles" sidebar in other articles to potentially include your new post.
