# Asnat Juma — Personal Portfolio

A responsive static portfolio website built with semantic HTML, modern CSS, and vanilla JavaScript.

## Project structure

```text
asnat-juma-portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   └── images/
│       └── portrait-placeholder.svg
└── README.md
```

## Run the website

1. Extract the ZIP file.
2. Open the `asnat-juma-portfolio` folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.
4. Keep the `css`, `js`, and `assets` folders in the same location as `index.html`.

## Add Asnat's real photograph

The amendment document refers to `assets/images/AsnatPhoto.jpg`, but that image was not included in the uploaded document. A clean SVG placeholder is supplied so the site works immediately.

To add the real portrait:

1. Copy the photograph into `assets/images/`.
2. Name it `AsnatPhoto.jpg`.
3. In `index.html`, find the hero image and change its `src` to:
   `assets/images/AsnatPhoto.jpg`
4. Update the `alt` text to accurately describe the actual photograph.

## Configure the contact email

The supplied JavaScript contained `reusr936@gmail.com` as the configured contact destination. This value has been preserved in `js/script.js`:

```js
const CONTACT_EMAIL = "reusr936@gmail.com";
```

Change it if the portfolio owner wants to receive messages at another address.

**Contact form limitation:** This is a static frontend form. It validates the visitor's inputs and opens their default email application using a `mailto:` link. It does not send, store, or process messages on a server. For production use, connect a secure backend or trusted form service and validate submissions server-side.

## Main improvements made

- Corrected malformed HTML, invalid attributes, missing IDs, and broken nesting.
- Corrected CSS selectors, custom-property names, invalid values, and responsive breakpoints.
- Rebuilt the mobile navigation with synchronised `aria-expanded` state, Escape-key support, and resize handling.
- Corrected the contact form fields so name, email, and message are all present and correctly named.
- Added a meaningful page title, description, semantic section labels, skip link, keyboard focus styles, and reduced-motion support.
- Kept the original portfolio identity, sections, green/teal visual direction, and learning-oriented intent.
- Added explanatory comments throughout the code for study and future maintenance.

## Before publishing

- Add the real portrait.
- Confirm that the contact email belongs to the portfolio owner.
- Replace sample project cards with real projects and working links.
- Test the page on mobile, tablet, and desktop.
- Connect a secure form backend if direct message delivery is required.
