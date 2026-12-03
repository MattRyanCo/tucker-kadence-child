# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Added the missing closing brace to the rule that hides gallery captions on single car posts. Without it, any rule added after it in `style.css` would have been ignored.

## [1.0.3] - 2026-12-03

### Added

- Lightbox for image galleries on single car posts. Gallery links with the class `gallery-car-lightbox` now open in Magnific Popup, as `front-car-lightbox` links already do on the front page. Each gallery is its own lightbox group, so the arrow keys move between images in that gallery only.
- Styles for `a.tucker-cars-gallery` links: black, larger text, no underline, and maroon (`#800000`) on hover.

### Changed

- Magnific Popup now loads on single car posts as well as the front page.
- Text in the Kadence "show more" block on car pages is now black.
- Gallery captions are hidden on single car posts. The caption text is still used in the lightbox.

## [1.0.2] - 2026-12-02

### Added

- Hover captions for the front page car gallery. Inside a `.car-hover` wrapper, each image's MLA caption fades in as a dark overlay when the image is hovered over or has keyboard focus. Clicks pass through the overlay to the image link.
- Lightbox for the front page car gallery. Magnific Popup 1.1.0 is loaded from the cdnjs CDN on the front page only. Links with the class `front-car-lightbox` open in a lightbox, with arrow-key navigation between images, and the image's MLA caption is used as the lightbox caption.
- Styles for the car post link (`.car-post-link`) at the end of lightbox captions: white and underlined, `#ff8a8a` on hover or focus. The link is hidden in the front page hover overlay, which can't be clicked.

## [1.0.1] - 2026-11-10

### Added

- Initial release of the Kadence child theme for tuckerclub.org.
- Child stylesheet loaded after Kadence's, with its modified time as the version so browsers fetch changes straight away.
- Default Kadence global colour palettes for the site.
- Default Kadence theme options: 1920px content width, Helvetica Neue 17px base font, an empty Kadence header (the header is built with blocks) and the transparent header turned on.
- Helvetica Neue web font (`fonts/`), registered with Kadence and Kadence Blocks, with an Arial, sans-serif fallback for the base font.
- Home page styles: no minimum height on the top row, and the "Symbol of Safety" logo set in a white oval centred on the black navigation bar so it overlaps the red row below on screens 768px and wider.
- Footer styles: small grey text, white links without underlines, and the theme's highlight colour on hover or focus.
- Cars gallery page styles: tighter caption padding, a 2px gap between images and padding around each gallery item.
- A small "↗" arrow after links that open in a new tab (`target="_blank"`).
- Less padding on the Log In/Out navigation links.
