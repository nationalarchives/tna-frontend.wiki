## Using with npm

Install the frontend package from NPM with:

```sh
npm install @nationalarchives/frontend
```

### CSS

From here, you have access to include the SCSS files from the package so you can compile the package yourself:

```css
// OPTIONAL: Override any variables
@use "node_modules/@nationalarchives/frontend/nationalarchives/variables/assets" with (
  $tna-font-path: "/MY_CUSTOM_FONTS_PATH",
  $fa-font-path: "/MY_CUSTOM_FONT_AWESOME_PATH"
);
@use "node_modules/@nationalarchives/frontend/nationalarchives/variables/grid" with (
  $largest-container-width: 1337px
);
@use "node_modules/@nationalarchives/frontend/nationalarchives/variables/typography" with (
  $body-font-size-px: 17
);

// Include all the styles
@use "node_modules/@nationalarchives/frontend/nationalarchives/all";

// ...or just include a single component
@use "node_modules/@nationalarchives/frontend/nationalarchives/components/tabs";
```

...or you can copy any of the compiled CSS files into your distribution:

- `node_modules/@nationalarchives/frontend/nationalarchives/all.css`
- `node_modules/@nationalarchives/frontend/nationalarchives/all.css.map`
- `node_modules/@nationalarchives/frontend/nationalarchives/components/tabs.css`
- `node_modules/@nationalarchives/frontend/nationalarchives/components/tabs.css.map`

If you build the SCSS with `sass --load-path=node_modules ...` then you can remove all the "node_modules/" from the paths above, instead simply importing `@nationalarchives/frontend/nationalarchives/all.css`.

### JavaScript

```JavaScript
// Import all the JavaScript
import "node_modules/@nationalarchives/frontend/nationalarchives/all.mjs";

// ...or import just the JavaScript for a single component
import "node_modules/@nationalarchives/frontend/nationalarchives/components/tabs/tabs.mjs";
```

...or you can copy any of the compiled JavaScript files into your distribution:

- `node_modules/@nationalarchives/frontend/nationalarchives/all.js`
- `node_modules/@nationalarchives/frontend/nationalarchives/all.js.map`
- `node_modules/@nationalarchives/frontend/nationalarchives/components/tabs.js`
- `node_modules/@nationalarchives/frontend/nationalarchives/components/tabs.js.map`

## Using the compiled files

Each release (as of `v0.1.21-prerelease`) should contain a ZIP of the package.

Find the release you want on the `tna-frontend` [releases page](https://github.com/nationalarchives/tna-frontend/releases) and download the package from the "Assets" dropdown.

## Using with a hosted solution

The `@nationalarchives/frontend` package is available on [jsdelivr.com](https://www.jsdelivr.com/package/npm/@nationalarchives/frontend).

While you can use the CSS and JavaScript from there, the font files which includes the icon font will have to be hosted from your web application.

As a result, **using a hosted solution is not the preferred method for using the `tna-frontend` library**.

### All components and styles

Include the CSS in the `<head>` element of your page:

```html
<link href="https://cdn.jsdelivr.net/npm/@nationalarchives/frontend@0.1.18-prerelease/nationalarchives/all.css" rel="stylesheet" integrity="sha384-6Egfw6aX1Jrwuf+APn+BMPswroudkIQ6StU095OPkNCKLEzj7ksWGmYxjend8P7g" crossorigin="anonymous">
```

#### JavaScript

Add the JavaScript to the end of your page just before your closing `</body>` tag:

```html
<script src="https://cdn.jsdelivr.net/npm/@nationalarchives/frontend@0.1.18-prerelease/nationalarchives/all.js" integrity="sha384-sBkiMlxl9svXopGxNSMVAdALjzyvh6sQHp+21PE3LGfTxAEbG4EIpK" crossorigin="anonymous"></script>
<script>
  // Initialise all TNA components
  window.TNAFrontend.initAll();
</script>
```

...or use the module syntax:

```
<script type="module">
  import { initAll } from "https://cdn.jsdelivr.net/npm/@nationalarchives/frontend@0.1.18-prerelease/nationalarchives/all.js";
  initAll();
</script>
```

### Specific components

```html
<link href="https://cdn.jsdelivr.net/npm/@nationalarchives/frontend@0.1.18-prerelease/nationalarchives/components/tabs.css" rel="stylesheet" integrity="sha384-hkx4svJn1A7pWYlzaDRMmtIBBijZdEop+M1Y/H4Hdg8aAqZRJHG56RokLk/eqJYl" crossorigin="anonymous">
```

#### JavaScript

```html
<!-- JavaScript for a single component -->
<script src="https://cdn.jsdelivr.net/npm/@nationalarchives/frontend@0.1.18-prerelease/nationalarchives/components/tabs.js" integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" crossorigin="anonymous"></script>
```