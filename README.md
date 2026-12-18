# Gil Voremberg | WolfTrot007

A personal portfolio in plain HTML and CSS. Open `index.html` in a browser, edit a file, save, and refresh the tab. No installation, server or build step needed.

## First edits

- `index.html` holds the homepage. `<title>` is the browser tab, `<h1>` is the visible heading, and `<p>` is a paragraph. A closing tag puts the slash **before** the name: `</p>`. Comments between `<!--` and `-->` are invisible on the rendered page, but public in source.
- `style.css` controls both pages. Try changing `--gold` at the top to `#ffb998` and refreshing. `.entry` selects each block with `class="entry"`. The `@media` rules near the bottom stack columns on smaller screens.
- `images/` contains the wolf icon and two original pixel landscapes. Clicking the scene checks a box. CSS uses `:checked` to reveal the second image. The Rust excerpt uses HTML's built-in `<details>` disclosure.
- `linux-gaming.html` is a reading list, not a finished article. The comment below the main heading marks where to put your writing. A link such as `<a href="#tirith">[1]</a>` jumps to the item with `id="tirith"`.

## Before publishing

1. Expand the short GitHub bio in your own words. Add your background, what you want to work on next, and a contact route you want public. A profile link alone may not let a stranger send a message.
2. The Rust snippet is an early exercise. Add substantial work and describe a problem you personally tackled, your decision and what happened. Duplicate the whole `div` with `class="entry"` for another project.
3. For the graduate track, write your own opinion article (roughly 1,000–2,000 words). Cite papers you've actually read at the claims they support. Keep the reference list in sync, rename the reading labels and check the one-click link on the homepage.
4. Review the pages on a laptop and phone. After publishing to GitHub Pages, check the live URL in a private window before submitting it.
