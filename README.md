# Mohammed Fuzail — Personal Website

A single-page, responsive portfolio built with HTML and CSS. No build step or JavaScript is required.

## Preview locally

From this folder, run

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

Open http://127.0.0.1:8765/ in your browser. Press Ctrl+C in that terminal to stop the server. If the port is already in use, choose another port and update the URL.

## Edit the content

Open `index.html` in a text editor. The header contains the name, tagline and social links. The five paragraphs are inside the About me section. The footer contains the copyright text. Save your changes and refresh the browser.

## Replace the profile image

The included `assets/profile.webp` is an MF initials placeholder. Replace it with your own WebP photograph using the same filename. The image is cropped to a 52 × 52 pixel circle without stretching. In `style.css`, adjust `object-position: 50% 35%` under `.profile-photo` to position the face within the circle. If you use a different filename or format, update the image's `src` in `index.html`.

## Change the colours

Edit the variables in the `:root` block at the top of `style.css`. The background, text, secondary text, divider and keyboard focus colours are shared throughout the page. Update the theme-color meta tag in `index.html` if you also want to change the browser's theme colour.

## Add projects later

When you have a project ready to share, add a section inside `main` after the About me section. Use a heading, a short description and a link to the actual project. For example, the following is a template to edit before adding

```html
<section class="projects" aria-labelledby="projects-heading">
  <h2 id="projects-heading">Projects</h2>
  <article>
    <h3>Project name</h3>
    <p>Describe what the project does and what you contributed.</p>
    <a href="https://example.com">View project</a>
  </article>
</section>
```

Replace the example URL with your project link. Add spacing and link styles in `style.css` when the section is introduced.

## Files

- `index.html` — page content and metadata
- `style.css` — theme, layout and responsive styles
- `assets/` — profile image, favicon and locally hosted Inter font

Inter is distributed under the license in `assets/Inter-LICENSE.txt`.
