The goal of this document:
- provide details about the left amount of work for [Phase 1](https://github.com/magento/catalog-storefront/wiki#scope-for-phase-1)
- create milestones 


### Existing Catalog GraphQL Coverage

**Note:** all items related to GQL Coverage sections related only to SF API. The same tasks have to be done in scope of GraphQL Server part (see [diagram](https://github.com/magento/catalog-storefront/wiki/Services-responsibilities#diagram))

1. Complex products & product options
- Downloadable product
- Bundle product
- Configurable product
- Gift Card product
- Grouped product
- Custom Options
- Shopper Input (entered) options
2. Product Variants
3. Url Rewrites 
4. Product Reviews (only "GET" API)
- reviews
- rating summary
5. Linked Products 
- related_products
- upsell_products
- crosssell_products
6. Price Books
- special price
- tier prices
- price range
7. Catalog (product and category) permissions
8. Media Gallery (unified approach)

### Search w/ Layered Navigation
1. Search API
2. Layered Navigation

### gRPC compatibility for Storefront APIs

1. gRPC Server
- gRPC server for Storefront Application
- Stateful application with Roadrunner for Storefront Application
- setup gRPC server on Cloud (P.SH)
- setup gRPC server on Jenkins
2. GQL server (nodejs)
-  gRPC client: send gRPC request to SF API
- setup GraphQL server (nodejs) on Jenkins

### Node.js implementation of GraphQL Schema
Map all existing SF API and from "Complex products & product options" 
TODO: verify whole GQL schema to answer "what resolvers should be mapped"
