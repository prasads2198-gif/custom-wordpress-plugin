# Product Management – Custom WordPress Plugin

### Product Catalogue | Product Presentation | Multi-Product Comparison

A lightweight, customizable WordPress plugin developed to manage, display, organize, and compare products without requiring WooCommerce.

The plugin provides a complete product catalogue management system using WordPress Custom Post Types, custom taxonomies, post metadata, shortcodes, REST API endpoints, AJAX-powered catalogue search, and an interactive product comparison interface.

Originally structured around eyewear products, the plugin supports configurable product specifications, brand-based filtering, collection management, customizable product cards, individual product pages, and side-by-side product comparisons.

It is designed to work with standard WordPress themes and page builders, including Hello Elementor and Elementor Free.

**Version:** 1.4.5  
**Platform:** WordPress  
**Developed by:** Prasad S

---

## 1. Project Overview

The Product Management plugin was developed to provide a custom product catalogue and comparison solution for WordPress websites that do not require traditional e-commerce functionality.

Unlike conventional e-commerce plugins, this solution focuses on product presentation, product information management, and comparison rather than transactions.

Administrators can manage products directly from the WordPress dashboard, organize them into collections, define product specifications, and display selected products across different website pages using shortcodes.

The frontend provides interactive product cards, individual product presentation pages, catalogue search and sorting, and a multi-product comparison drawer.

### Primary Objectives

- Develop a custom product management system inside WordPress.
- Eliminate the dependency on WooCommerce for catalogue management.
- Provide structured product information and specification management.
- Enable product listing through reusable shortcodes.
- Support brand and collection-based product organization.
- Build a dynamic product comparison interface.
- Provide customizable product card and individual product page layouts.
- Ensure responsive functionality across desktop, tablet, and mobile.
- Maintain compatibility with different WordPress themes and page builders.

---

## 2. Core Features & Functionalities

### A. Custom Product Management System

The plugin introduces a dedicated product management section within the WordPress administration dashboard.

It uses a custom post type to manage products independently of standard WordPress posts and pages.

**Administrative capabilities:**

- Create new products.
- Edit existing product information.
- Delete products.
- Manage product publishing status.
- Add featured product images.
- Manage product descriptions.
- Define brand and model information.
- Add product destination URLs.
- Organize products into collections.
- Manage individual product specifications.

**Technical implementation:**

- Custom Post Type: `aem_product`
- Custom Taxonomy: `aem_collection`
- Product metadata using WordPress post meta.
- WordPress administrative meta boxes.
- Custom product management interface.

### B. Structured Product Specifications

The plugin provides a dedicated product information system with 12 predefined specification fields.

**Core specifications:**

| Specification | Description |
|---|---|
| Product Type | Type of product |
| Shape | Product or frame shape |
| Style | Design and styling |
| Frame Material | Material used in the frame |
| Lens Material | Material used in the lens |
| Lens Technology | Lens technology information |
| Lens Colour | Lens colour |
| UV Protection | UV protection information |
| Purpose | Intended product purpose |
| Best For | Recommended usage |
| Fit | Fit information |
| Size | Product size |

In addition to the predefined fields, administrators can create custom specifications through the plugin settings.

This makes the product information structure adaptable to different catalogue requirements.

### C. Product Catalogue & Listing System

The plugin provides shortcode-based product listing functionality.

Administrators can display products across WordPress pages, posts, and supported page builder widgets without manually creating individual product cards.

**Catalogue features:**

- Display all published products.
- Display selected products using product IDs.
- Filter products by brand.
- Filter products by collection.
- Configure the number of displayed products.
- Configure grid columns.
- Enable pagination.
- Customize card appearance.
- Control product descriptions.
- Show or hide individual card actions.
- Configure responsive mobile columns.

### D. Product Card Customization

Three different product card presentation styles are available.

**Studio Style**

A dark, visually prominent product presentation layout designed for editorial and premium catalogue experiences.

**Minimal Style**

A simplified product card structure focused on product imagery, essential information, and clear actions.

**Editorial Style**

A content-focused product presentation layout with a different visual hierarchy and information arrangement.

**Customizable card properties include:**

- Card background colour.
- Text and secondary text colours.
- Accent colour.
- Border colour.
- Border radius.
- Product image aspect ratio.
- Image fitting behaviour.
- Card spacing.
- Number of columns.
- Content padding.
- Product title typography.
- Brand typography.
- Description typography.
- Button visibility.
- Button labels.
- Button colours.
- Button hover states.

Administrators can configure these settings globally and override selected display options through shortcodes.

### E. Individual Product Pages

Every published product can have its own dedicated product presentation page.

The plugin includes a custom single-product template that retrieves product information and renders it using the configured layout settings.

**Available page layouts:**

1. **Full Width:** Uses the active theme header and footer while allowing the product page background to extend across the browser width.

2. **Boxed:** Displays product information inside a constrained and padded content area.

3. **Canvas:** Provides an independent product page presentation without the active theme header and footer.

**Individual product page customization includes:**

- Content maximum width.
- Outer padding.
- Top and bottom spacing.
- Page background.
- Content background.
- Heading and body typography.
- Product image aspect ratio.
- Image fitting behaviour.
- Specification layout.
- Specification columns.
- Button visibility.
- Buy Now button styling.
- Compare button styling.
- Responsive mobile presentation.

The Full Width layout is recommended for Hello Elementor installations.

### F. Multi-Product Comparison System

One of the primary features of this plugin is its interactive product comparison interface.

It allows visitors to select multiple products and compare their specifications in a centralized comparison drawer.

**Comparison functionality:**

- Add products to comparison.
- Remove selected products.
- Select up to six products.
- Display selected product thumbnails.
- Display product brand and model information.
- Expand the comparison workspace.
- Search available products.
- Filter available products by brand.
- Compare products side by side.
- Display selected specification fields.
- Highlight differing specification values.
- Navigate to individual product pages.
- Clear all selected products.
- Retain selected products using browser LocalStorage.

**Comparison interface structure:**

The comparison interface consists of two primary areas:

**Product Selection Panel**
- Displays available products.
- Shows product thumbnails and names.
- Provides add and remove controls.
- Supports product search.
- Supports brand filtering.
- Displays selection status.

**Comparison Workspace**
- Displays selected products in separate columns.
- Shows product images and names.
- Displays configurable specification rows.
- Uses sticky specification labels.
- Highlights differences between products.
- Supports horizontal scrolling.
- Adapts to smaller screens.

Administrators can configure which specifications appear in the comparison interface through the plugin settings.

The maximum comparison selection is configured through the frontend comparison script and defaults to six products.

### G. Catalogue Search & Sorting

The plugin includes a database-backed search and sorting system for product catalogues.

**Search functionality:**

- Search products by product name.
- Search products by brand.
- Update catalogue results dynamically.
- Use AJAX requests without requiring a complete page reload.

**Sorting options:**

- Default ordering.
- Latest products.
- Brand alphabetical order.
- Category alphabetical order.

Additional controls include configurable search visibility, sorting visibility, and search icon colour.

The search interface also includes responsive behaviour for smaller mobile screens.

### H. Shortcode Management System

The plugin uses WordPress shortcodes to make product presentation reusable across different website sections.

Available shortcodes include:

**1. Display all products**

`[eyewear_products]`

**2. Display products with custom columns and pagination**

`[eyewear_products columns="3" per_page="9" pagination="yes"]`

**3. Display products from a particular brand**

`[eyewear_products brand="Ray-Ban" columns="3"]`

**4. Display products from a particular collection**

`[eyewear_products collection="everyday-optical" columns="3"]`

**5. Display selected products**

`[eyewear_products ids="123,124,125"]`

**6. Customize card layout and button visibility**

`[eyewear_products style="studio" show_view="yes" show_buy="no" show_compare="yes"]`

**7. Display an individual product**

`[eyewear_product id="123"]`

**8. Display an individual product using its slug**

`[eyewear_product slug="product-slug"]`

**9. Display product collections**

`[eyewear_collections columns="3" show_count="yes"]`

**10. Display catalogue search and sorting controls**

`[eyewear_product_toolbar]`

The plugin also provides a shortcode library within its administrative settings.

Additional administrative conveniences include copyable product-specific shortcodes in the Products list and collection-specific shortcodes in the Collections list.

### I. Plugin Settings & Configuration

The plugin includes a dedicated settings interface organized into five tabs.

| Settings Tab | Configuration |
|---|---|
| Product Cards | Card layouts, colours, typography, images and responsive settings |
| Product Pages | Individual product page layouts and presentation |
| Buttons & Comparison | Button styling, hover effects and comparison appearance |
| Specifications | Core and custom specifications and comparison fields |
| Shortcode Library | Reusable catalogue shortcode examples |

**Additional settings functionality:**

- Collapsible settings panels.
- Accessible tab navigation.
- Active tab retention after saving.
- Sticky save area.
- Responsive settings interface.
- Independent button hover customization.
- Global product presentation controls.

The settings system merges previously stored configuration with default values, helping retain existing configuration when new settings are introduced.

---

## 3. Technical Architecture

The plugin is developed using native WordPress APIs and frontend web technologies.

| Technology | Implementation |
|---|---|
| PHP | Plugin logic and WordPress integration |
| WordPress APIs | Plugin hooks, actions, filters and administration |
| Custom Post Types | Product management |
| Custom Taxonomies | Product collection management |
| Post Meta API | Product information and specifications |
| Shortcode API | Reusable frontend product components |
| REST API | Product data retrieval |
| AJAX | Dynamic catalogue search and sorting |
| JavaScript ES6+ | Comparison interface and frontend interactions |
| CSS3 | Product cards, comparison layouts and responsive styling |
| LocalStorage | Comparison selection persistence |
| HTML5 | Product presentation and interface structure |

### WordPress Integration

The plugin integrates with several WordPress core systems.

**Custom Post Type API**

Registers the `aem_product` post type to manage product records independently.

**Taxonomy API**

Registers the `aem_collection` taxonomy for organizing products into collections.

**Post Meta API**

Stores brand, model, product URLs, descriptions, core specifications, and additional custom specifications.

**Shortcode API**

Registers reusable frontend components for product grids, individual products, collections, and catalogue controls.

**REST API**

Provides a product retrieval endpoint for the comparison interface.

**AJAX**

Handles database-backed catalogue searching and sorting.

**Settings API and WordPress Options**

Stores and retrieves plugin configuration through the `aem_settings` option.

---

## 4. REST API Implementation

The plugin exposes a custom REST API endpoint for retrieving published product information.

**Endpoint:**

`/wp-json/aem/v1/products`

The endpoint returns structured product data, including:

- Product ID.
- Product title.
- Product permalink.
- Featured image URL.
- Product destination URL.
- Brand.
- Model.
- Product description.
- Assigned collections.
- Core specifications.
- Custom specifications.

**Supported query parameters:**

- `brand` – Filter products by brand.
- `collection` – Filter products by collection slug.
- `ids` – Retrieve selected product IDs.

The comparison interface uses this endpoint to load product data dynamically.

The frontend uses the returned product information to generate the selection panel and comparison table.

---

## 5. AJAX Implementation

The plugin includes an AJAX-powered catalogue search and sorting mechanism.

The catalogue interface sends requests to the WordPress AJAX endpoint using the registered action:

`aem_catalog_search`

**Request parameters include:**

- Search keyword.
- Sorting preference.
- Brand.
- Collection.
- Products per page.
- Product card style.
- Security nonce.

The server processes the request, retrieves matching published products, renders the corresponding product cards, and returns the updated HTML.

The frontend then updates the product grid without requiring a complete page reload.

Additional implementation details include:

- Debounced search input.
- AbortController for cancelling previous requests.
- AJAX loading indicators.
- Search error handling.
- Dynamic result counts.

---

## 6. Security & WordPress Development Practices

The plugin incorporates several WordPress security practices.

**Nonce Verification**
- Verifies administrative product update requests.
- Validates catalogue AJAX requests.

**Capability Checks**
- Uses WordPress user permissions before allowing product metadata updates.

**Input Sanitization**
- Uses appropriate sanitization functions for submitted values.
- Sanitizes product URLs.
- Sanitizes search and filtering parameters.

**Output Escaping**
- Uses WordPress escaping functions when rendering product information and administrative fields.

**Direct Access Protection**
- Prevents direct execution of plugin PHP files outside the WordPress environment.

**Frontend Data Handling**
- Escapes dynamically rendered product information before inserting it into comparison interface HTML.

These practices provide a foundation for secure WordPress plugin development. The complete deployment should still undergo security testing in the target WordPress environment.

---

## 7. Responsive Design & Theme Compatibility

The plugin includes responsive styles for product catalogues, individual product pages, and the comparison interface.

**Desktop**
- Multi-column product grids.
- Side-by-side comparison.
- Expanded comparison workspace.
- Configurable content widths.

**Tablet**
- Adjustable catalogue columns.
- Responsive descriptions.
- Flexible product layouts.

**Mobile**
- One or two product columns.
- Stacked product card layouts.
- Single-column individual product pages.
- Responsive specification rows.
- Horizontal comparison scrolling.
- Compact comparison controls.
- Mobile search interaction.

### Theme & Page Builder Compatibility

The plugin is designed to integrate with WordPress themes and page builders without requiring a dedicated e-commerce theme.

The implementation includes:

- Scoped CSS classes using the `aem-` prefix.
- Custom single-product template.
- Theme header and footer integration.
- Canvas layout support.
- Responsive styles for Hello Elementor.
- Shortcode integration with Elementor Free HTML and shortcode widgets.

Theme-specific styles, Elementor global styles, caching, and optimization plugins may still require individual testing and adjustments.

---

## 8. Project Structure

```text
product-management-wp-plugin/
│
├── product-management.php
│
├── assets/
│   ├── aem-admin.css
│   ├── aem-admin.js
│   ├── aem.css
│   ├── aem.js
│   └── index.php
│
├── templates/
│   ├── index.php
│   └── single-aem_product.php
│
├── .gitignore
├── LICENSE
├── README.md
└── readme.txt
```

### File Responsibilities

**product-management.php**
- Main plugin entry point.
- Plugin initialization.
- Custom post type registration.
- Taxonomy registration.
- Product metadata management.
- Product data retrieval.
- Shortcode registration.
- REST API implementation.
- AJAX catalogue functionality.
- Plugin settings management.
- Product page rendering.
- WordPress administrative integration.

**assets/aem.css**
- Frontend product card styling.
- Product catalogue layouts.
- Individual product presentation.
- Comparison drawer styling.
- Comparison table layout.
- Responsive frontend styling.

**assets/aem.js**
- Product comparison selection.
- Comparison drawer controls.
- Product selection management.
- Comparison table generation.
- Product search and brand filtering.
- LocalStorage persistence.
- REST API product retrieval.
- Responsive comparison interactions.

**assets/aem-admin.css**
- WordPress administrative interface styling.
- Product information fields.
- Plugin settings interface.
- Responsive administration layouts.

**assets/aem-admin.js**
- Administrative shortcode copy functionality.
- Clipboard integration.
- Copy interaction feedback.

**templates/single-aem_product.php**
- Custom individual product page template.
- Full Width, Boxed and Canvas layout handling.
- Theme header and footer integration.
- WordPress head and footer hooks.

---

## 9. Installation & Configuration

### Requirements

| Requirement | Version |
|---|---|
| WordPress | 6.0 or newer |
| PHP | 7.4 or newer |
| WooCommerce | Not required |
| Elementor | Optional |

### Installation Steps

1. Download the plugin ZIP file.
2. Log in to the WordPress administration dashboard.
3. Navigate to Plugins → Add New Plugin.
4. Select Upload Plugin.
5. Upload `product-management-wp-plugin.zip`.
6. Install and activate the plugin.
7. Navigate to Settings → Permalinks.
8. Click Save Changes once to refresh rewrite rules.
9. Open Product Management → Settings.
10. Configure product cards, individual product pages, comparison settings, and specifications.

### Adding Products

1. Open Product Management in the WordPress dashboard.
2. Navigate to Products.
3. Select Add New Product.
4. Enter the product title.
5. Upload the featured product image.
6. Add brand and model information.
7. Enter the product description.
8. Add the Buy Now destination URL.
9. Complete the product specifications.
10. Assign the relevant collection.
11. Publish the product.

### Displaying Products

Copy the required shortcode and insert it into a WordPress page using an Elementor Shortcode widget or another shortcode-compatible area.

---

## 10. Version History

The current PHP plugin header declares version **1.4.5**.

The documented development milestones include:

| Version | Major Improvements |
|---|---|
| 1.2.0 | Copyable product and collection shortcodes, button labels and improved card styles |
| 1.3.0 | Tabbed settings interface and independent button hover customization |
| 1.3.1 | Responsive catalogue controls and mobile description visibility |
| 1.4.0 | Responsive product page improvements, 12th core specification and Canvas template hooks |
| 1.4.1 | AJAX catalogue search, sorting and comparison appearance settings |
| 1.4.2 | Improved comparison picker, table sizing and mobile typography |

The included WordPress readme documents these milestones through version 1.4.2. The PHP plugin header identifies the current code version as 1.4.5.

---

## 11. Important Implementation Notes

This plugin is a product catalogue and presentation solution, not a complete e-commerce platform.

**Included functionality:**
- Product administration.
- Product catalogue.
- Product collections.
- Product specifications.
- Individual product pages.
- Product comparison.
- AJAX search and sorting.
- Shortcode-based integration.
- Customizable presentation settings.

**Not included:**
- Shopping cart.
- Checkout.
- Payment processing.
- Order management.
- Shipping management.
- Inventory or stock management.
- WooCommerce integration.

The Buy Now action directs visitors to the configured product destination URL. It does not process purchases within the plugin.

---

## 12. Future Development Scope

Potential improvements for future releases include:

**Product Management**
- Bulk product import and export.
- Additional product metadata types.
- Advanced product filtering.
- Improved bulk editing.
- Additional catalogue presentation layouts.

**Comparison System**
- Configurable comparison limits.
- Shareable comparison URLs.
- Comparison history.
- Improved comparison accessibility.
- Additional comparison templates.

**Integration**
- Additional REST API operations.
- External product feed integration.
- Third-party affiliate platform integrations.
- Enhanced page builder compatibility.

**Performance**
- Catalogue query optimization.
- Improved caching strategies.
- Lazy loading enhancements.
- Asset loading optimization.

**Testing & Maintenance**
- Automated WordPress integration testing.
- Cross-theme compatibility testing.
- PHP compatibility testing.
- JavaScript functional testing.
- Security review and performance testing.

---

## 13. Key Development Highlights

- Developed a custom WordPress plugin without WooCommerce dependency.
- Implemented Custom Post Types and custom taxonomies.
- Built structured product metadata management.
- Developed reusable WordPress shortcodes.
- Integrated a custom REST API endpoint.
- Implemented AJAX-powered catalogue search and sorting.
- Developed an interactive multi-product comparison system.
- Built dynamic comparison tables using JavaScript.
- Implemented browser LocalStorage for comparison persistence.
- Developed customizable product cards and individual product templates.
- Created an administrative settings interface with five configuration tabs.
- Implemented responsive product catalogues and comparison layouts.
- Integrated WordPress nonce verification, capability checks, sanitization, and output escaping.
- Improved compatibility with Hello Elementor and Elementor Free.

---

## 14. License

This project is licensed under the **GNU General Public License v2.0 or later (GPL-2.0-or-later)**.

See the [LICENSE](LICENSE) file for complete licensing information.

---

## 15. Author

**Prasad Sontakke**

WordPress Development | PHP | JavaScript | HTML5 | CSS3

GitHub: [@prasads2198-gif](https://github.com/prasads2198-gif)

---

*Product Management is a custom WordPress plugin demonstrating practical implementation of WordPress APIs, PHP development, frontend JavaScript, database-backed product management, REST API integration, AJAX functionality, shortcode architecture, and responsive interface development.*
