
# Change Log
All notable changes to this project will be documented in this file.
 
The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).


---
## [1.3.2] - 2026-11-30

### Added
  Design Archive Page
    - New "Show Sector Column" switch, works the same way as "Show Typology Column".
    - When off: the Sector column is removed from the Project Archive table and the Sector field is hidden in the Design List.
    - Existing Sector values are kept and come back when the switch is turned on again.
    - Pages saved before this change keep showing the Sector column until the switch is turned off.
    - ACF field group updated in acf-json (existing field keys kept), needs Sync in ACF > Field Groups.

## [1.3.1] - 2026-11-26

### Added
  Design Category landing pages
    - Publish / Unpublish per category: "Landing page" column with row links in Designs > Categories, field on the add and edit forms.
    - Unpublished landing pages return a 404 to visitors, logged-in editors can still preview them (admin bar notice, noindex).
    - Unpublished landing pages are removed from the Yoast and core XML sitemaps, from menus, and from Landing Info Table links.
    - The category itself keeps working, Designs can still be assigned to it.
    - New categories start Unpublished, existing categories stay Published.
    - docs/design-category-landing-pages.md updated.

## [1.3.0] - 2026-11-26

### Added
  Fento WordPress Configuration plugin (1.3.0)
    - New setting in Fento > Single post pages to turn single post pages off and back on.
    - When off: post URLs redirect (301) to the posts list, category/tag/author/date archives redirect too.
    - When off: posts, categories, tags and authors are removed from the Yoast and core XML sitemaps, Yoast sitemap cache is cleared on save.
    - Post previews still work.

### Updated
  News
    - News page list prints title and image without links when the single pages are off.
    - Home Page News Section links to the item on the News page (/news/#slug) when the single pages are off.
    - Old news URLs redirect to the item's anchor on the News page.
    - docs/news-item-pages.md updated.

## [1.2.9] - 2026-11-26

### Updated
  Design Archive Page
    - Typology column and field restored (text field labelled TYPOLOGY, existing values kept).
    - Added separate Sector column after Typology, showing terms from the new Sector field.
    - Added Sector field (design_sector taxonomy, multi select) to Design List, does not create or assign terms.
    - Typology and Sector are independent, no values migrated between them until the client confirms the Sector values.
    - Rows without a Sector show an empty cell, multiple sectors are comma separated.
    - ACF field group updated in acf-json (same field keys, existing data kept), needs Sync in ACF > Field Groups.

## [1.2.8] - 2026-11-26

### Updated
  Design Archive Page
    - Typology column renamed to Sector, field changed to a select (Residential, Commercial, Educational).
    - URL field renamed to Project Page, select an existing project page and its title and link are used automatically.
    - Project Page can now be cleared, Project Name is used for projects without a page and shows as plain text (no link).
    - Project Name still overrides the page title when filled, so existing names stay the same.
    - Rows linked to an unpublished or deleted project page now show as plain text instead of a broken link.
    - Year field changed from text to a select, years 2000 to current year (latest first) generated automatically in functions.php.
    - Existing saved years kept, any older year outside the range stays selectable.
    - ACF field group updated in acf-json (same field keys, existing data kept), needs Sync in ACF > Field Groups.
  Atrium Page
    - Story numbers now count from the oldest published story (oldest = 01, latest = highest number).
    - Sorting unchanged, latest story still shows at the top.
    - Numbers are based on all published stories, drafts and scheduled posts are not counted.
    - Added mulroy_get_atrium_number() in functions.php so all pages use the same numbering.
  Individual Atrium Page
    - Hero "ATRIUM 0X" number now matches the number on the Atrium page.
  Atrium Section HomePage
    - Story number now matches the Atrium page.

## [1.2.7] - 2026-11-24

### Updated

 - New custom plugin **Codigo Environment Colours** 
   - Distinguishes WordPress staging and production environments with admin colours and toolbar labels

## [1.2.6] - 2026-11-12

### Updated
  Home Page About Section
    - New "Heading Link" field: when set, the heading becomes a link with the arrow on hover, like the News and Studio headings.
    - New "Heading Hover Colour" field (Orange, Blue, Light blue, Grey; default Orange). Shown only when the heading has a link.
    - The text now sits in the right half with the left half empty, as in the Home Page News Section. The image (if any) goes below the text in the same column.
  main.css
    - New hover-grey class (light grey, --color-light) for page-bar headings.


---
## [1.2.5] - 2026-11-12

### Added
  News item pages (single.php)
    - Each news item now has its own page: hero (date letters, date and title over the image), then the editor text, then any Dynamic Blocks added in News > Edit.
    - Hero image: taken from a "Hero section" block if there is one, otherwise the featured image (orange background if neither).
    - Back arrow returns to where the visitor came from, or to the News page when opened from outside the site.
  inc/news.php
    - Helpers: mulroy_news_page_url(), mulroy_news_hero_image().

### Updated
  News page list (news-page.php + "load more")
    - Title and image now link to the news item's page; the arrow next to the title shows on hover again.
    - Both lists use one shared template: template-parts/news/list-item.php.
  Home Page News Section
    - Links go to the news item's page instead of /news/#anchor.
  components.php
    - New optional exclude_layouts arg (single.php skips 'hero_section', it prints its own hero).
  Right Only Text Paragraph
    - Can also take the text as an argument (used for the news editor text).

## [1.2.4] - 2026-11-12

### Updated
  Landing Hero (hero/landing.php)
    - "Scroll" arrow now moves down and up in a loop (1.4s), as in the Figma prototype. It stays still when the visitor has reduced motion turned on.

## [1.2.3] - 2026-11-12

### Updated
  Landing CTA Links (Contact & Project Enquiry)
    - New hover: the row fills with light grey (1st link) or blue (2nd link) and a thin arrow fades in, as in the Figma prototype.
    - Arrow is larger (1.75vw) and always visible on touch screens.
    - Text no longer turns grey on hover.

## [1.2.2] - 2026-11-12

### Updated
  Design Page
    - Fixed hero video showing only the first frame when opening a design page through Barba, it now plays without a refresh.

## [1.2.1] - 2026-11-09

### Added (starter content)
  inc/landing-seeder.php + inc/landing-seeds/home-extensions.php
    - Fills an empty category landing page with the Figma copy (text only, images added afterwards).
    - Admin: Designs > Categories > Edit > "Fill with starter content" (only shown while the page is empty).
    - WP-CLI: wp mulroy seed-landing home-extensions [--force]

## [1.2.0] - 2026-11-09

### Added
  Designs Taxonomies (inc/taxonomies.php)
    - Categories (design_category): Home Extensions, Basements, Renovations, Listed Buildings, Sustainable Architecture. Each one has a landing page at /architecture/<category>/.
    - Sectors (design_sector): Residential, Commercial, Educational. Admin only, no front-end page.
    - Default terms are created once, rewrite rules flushed automatically (MULROY_TAXONOMY_VERSION).
  Category Landing Page (taxonomy-design_category.php)
    - Built from the Dynamic Blocks field on the category itself (Designs > Categories > Edit).
  Dynamic Blocks (new layouts)
    - Landing Text Section: left/right heading, lead text, two text columns, full / right / no top line.
    - Landing Info Table: label + description rows, optional link per row.
    - Landing CTA Links: large link rows.
    - Landing Featured Projects: staggered project cards, automatic (projects in the current category) or hand-picked.
    - FAQ Section Global: same fields and accordion as the Legal FAQ, plus FAQPage schema.
    - Two Column Left Portrait and Right Landscape Image With Heading.

### Updated
  Hero Section: new short landing hero (hero/landing.php) on category pages, uses the same Heading / Hero Image fields.
  People Section: new Layout option (Default / Landing page 2 staggered). Existing pages unchanged.
  Right Only Content Block: description wrapper is skipped when empty, so it can be used as an image only block.
  components.php: accepts a post_id arg so blocks can be rendered from a term.
  header.php: Barba namespace "design-category" for category pages.



## [1.1.17] - 2026-11-09

### Updated
Hide the scrollbar across the whole site.


## [1.1.16] - 2026-11-06

### Updated
  Video Hero Section (Dynamic Blocks)
    - Added Media Source select field (Image, Upload Video, YouTube, Vimeo, Direct Video Link).
    - Added Video File, YouTube URL, Vimeo URL and Video Link fields shown based on the selection.
    - Added Autoplay, Loop, Muted and Show Controls options for every video type.
    - Removed old Video Url field, Image field now shows only when Image is selected.
    - Uploaded video and video link now follow the autoplay, loop, muted and controls options.
  Design Page
    - Video Hero Section now has the same media fields and options as the Dynamic Blocks hero.
    - Design video hero template updated to support image, uploaded video, YouTube, Vimeo and video link.
    - Added Number of Projects (One / Two) field to two_columns_big_image_right_small_image_left, two_columns_big_img_left_small_image_right and two_columns_big_img_left_landscap_img_right.
    - One project shows only the left project, two projects shows both (default).
    - Cleaned up the three two column templates.
  People Bio Page
    - Next and Prev buttons now work in a loop, next on the last person goes to the first and prev on the first person goes to the last.

## [1.1.15] - 2026-11-05

### Updated
  Design Page
    - add check for if project is not selected then nothing will show

## [1.1.14] - 2026-11-04

### Updated
  Studio and People Bio page transition
    - Fixed studio hero flash while going from studio page to bio page.
    - Fixed hero flash and instant scroll while going back from bio page with X button.
    - X button now uses Barba with a smooth fade and lands on the same person.
    - Browser back and forward buttons no longer flash the hero.
  Barba and Scroll
    - Barba timeout increased from 2s to 8s so slow pages do not fall back to full reload.
    - Browser scroll restoration set to manual on all pages.

## [1.1.13] - 2026-10-16

### Updated
  Design Archive Page
    - Update the hover image position.
    - Update there js code so the image will load faster preloader added.
  

## [1.1.12] - 2026-10-15

### Updated
  Design Page
    - Hero Carousel Section hover arrow color change from black to white.
  Atrium Section HomePage
    - Update the design alignment
  Indvidual Atrium page
    - Number now appear in hero section automatically according to there published date.
    

## [1.1.11] - 2026-10-08

### Updated
- Merged developer changes into the main branch.
  - Restored the original `CHANGELOG.md` file.
  - Removed unnecessary Docker configuration changes and phpMyAdmin-related files to preserve the shared server configuration.

## [1.1.10] - 2026-10-08

### Updated
 - Developer changes merged
    - Design Archive Page
      - Update the design according to figma
      - Add JS for the hover effect on that page.
    - Design Page
      - Link in the carousel section is not working added variable for that.

## [1.1.9] - 2026-10-06

### Updated
- Developer changes merged
    - Preloader Update
      - Homepage hero description added to preloader as well.
    - ACF Changing
      - Convert all the text area field into Editor field to have a ability to link any text in the descrioption.
    - Atrium Section & Atrium Page
      - Atrium section new design update implemeted.
      - Story Number now come according to the publication date both on homepage and atrium page
    


## [1.1.8] - 2026-10-06

### Updated

 - Remove deprecated files
   - template-parts/components/design/hero_section.php

### Added

  - Shared component renderer to dynamically load SEO background images


## [1.1.7] - 2026-10-06

### Updated

 - **Hero sections – SEO and image improvements**
  - Added proper semantic **H1 headings** to the Home and Studio hero sections, allowing search engines to correctly identify the page titles while keeping the existing SVG-based design unchanged.
  - Updated the hero SVG lettering to be treated as decorative content.
  - Improved the heading hierarchy on the Home page by changing the secondary hero heading to an **H2**.
  - Replaced CSS background images with WordPress-generated `<img>` elements using `wp_get_attachment_image()`, providing responsive `srcset`/`sizes` markup and better image optimisation.
  - Added fallback support for hero images provided as direct URLs.
  - Optimised hero images for LCP by using eager loading and high fetch priority.

## [1.1.6] - 2026-10-06

### Added

 - Home `about` section

## [1.1.5] - 2026-10-06

### Updated

- **Refactor: Shared ACF component rendering**
  - Refactored repeated ACF flexible content rendering across page and single templates.
  - Added a shared component renderer to dynamically load template parts based on the ACF layout name.
  - Removed duplicated component conditionals from individual templates.
  - Moved page-specific components into the shared component structure.
  - Consolidated repeated legal page component rendering into shared templates.
  - Refactored repeated post navigation into a reusable template part.
  - Standardised component file naming and organisation.
  - Reduced duplicated code and simplified the process of adding new ACF components.

## [1.1.4] - 2026-10-05

### Updated

- Deployment script: 
   - Staging and Production environment



## [1.1.3] - 2026-10-02

### Updated

- HTML image tags across all site

## [1.1.2] - 2026-10-03

### Fixed

- Design images object cover

### Updated

- Admin area: Design columns titles
- Refactored theme CSS structure by moving styles from `style.css` into a dedicated stylesheet, leaving `style.css` for WordPress theme metadata only.

## [1.1.1] - 2026-10-03

### Added

- Deployment script


## [1.1.0] - 2026-10-02

### Updated

- Project templates & content structure

  - Refactored project templates to improve code consistency and reuse shared project components.

  - Updated hero templates to use the shared project card structure where appropriate.

  - Improved video hero handling, including proper poster image support and image fallback when no video is available.

  - Updated the project content structure so the WordPress post title can be used as the actual project title.

  - Added support for a separate project subtitle, replacing the previous approach where the article-style subtitle was incorrectly stored as the WordPress post title.

  - Updated project heading output so the correct project title can be used as the primary H1.

  - Prepared project templates for the title/slug migration, improving compatibility with Yoast SEO and WordPress-generated URLs.

  - Removed reliance on the legacy project_title field from the updated project templates.


## [1.0.2] - 2026-07-24

### Updated

- Load remote uploads


## [1.0.1] - 2026-07-24

### Added

- Fento plugin

## [0.0.3] - 2023-10-21

### Updated

- PATHS AND URLS in .md files

## [0.0.2] - 2023-10-20

### Added

- wp-config.php to Wordpress root and WP-CLI

## [0.0.1] - 2023-10-19

### Added

- Adding DOCKER
