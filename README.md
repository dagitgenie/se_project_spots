# Spots

Spots is a responsive, client-side profile and photo-card interface built with HTML, CSS and JavaScript.

[Live demo](https://dagitgenie.github.io/se_project_spots/)

![Spots profile and photo cards](images/spots-preview.png)

## Features

Edit a profile name and description, add cards by image URL, preview images, toggle likes and delete cards. Forms are validated; modals can be dismissed with Escape or an overlay click. The layout adapts to desktop and mobile screens and uses BEM-style CSS organization.

Changes are held in the browser for the current page session and reset on reload; this repository does not provide backend persistence.

## Run locally

Clone the repository with `git clone https://github.com/dagitgenie/se_project_spots.git`, then open `index.html` in a browser. No package installation or build step is defined. An internet connection is needed for the sample card images.

Styles are organized in `blocks/` and `pages/`, interaction code is in `scripts/`, and assets are in `images/` and `vendor/`.

## Testing

No automated test command is defined. Manually check the responsive layout, forms, cards and modals in desktop and mobile browsers.
