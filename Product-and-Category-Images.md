❗ This is a draft.

# Asset Management - High-Level Vision

An images is one of asset types, so here term "asset" is used to mean "image".
Same is true for videos.

Asset Management is responsibility of [DAM](https://en.wikipedia.org/wiki/Digital_asset_management).
Magento is a client of DAM system(s) in this case.

Image manipulation is responsibility of either DAM or CDN.
This includes resizing, rotation, watermarking and so on.

Magento back office (Magento Admin) provides existing functionality of uploading images for projects that don't need asset management on the level of DAM systems.

Responsibility of Magento store-front is to serve URLs of original assets.
Magento store-front should not be aware of asset management functionality.

# Scenarios

## Backoffice Scenarios

### Assign an image to a product (using DAM integration)

This is a future desired scenario, provided here for better understanding of the future picture.

1. Admin opens product edit page
2. Admin uses asset picker UI (provided as part of DAM integration) to select necessary image
3. Admin clicks "Save"
  * Image is linked to the product as provided by DAM
  * Image path relative to DAM base URL is stored as image path
  * Asset is assigned to the product in DAM

### Assign an image to a category

Similar to the product edit scenario

## Store-Front Scenarios

### Display an image on product details or products list page

1. Client (GraphQL server) requests product details (including images) from the SF application.
2. SF application returns full image URL of the original image

## Synchronization from Backoffice to Store-Front

Concepts:

1. Store-Fronts stores only original image URLs
2. Image URLs support image manipulation by parameters (e.g., `https://some.domain.com/media/catalog/product/1/2/3.jpg?w=100&h=100`)
  2.1. Image transformation is performed by CDN. The URLs passed from the Backoffice to Store-Front are CDN-based.
  2.2. Image transformation can be done by web server on the Magento side (e.g., Store-Front), but this looks less efficient than using a CDN. Benefits of this approach are not clear. Such scenario is assumed useful for development scenarios only.
3. Image types (`small`, `thumbnail`, etc) are included in the information stored on Store-Front side.
