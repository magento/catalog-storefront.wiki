Here is a minimum required list of repositories that need to be installed for the project

```
sources:
  ce:
    repo: https://github.com/magento/magento2.git
    branch: develop-storefront
  ee:
    repo: https://github.com/magento/partners-magento2ee.git
    branch: develop-storefront
  catalogStorefrontCe:
    repo: https://github.com/magento/catalog-storefront-ce.git
    branch: develop
  catalogStorefrontEe:
    repo: https://github.com/magento/catalog-storefront-ee.git
    branch: develop
  saasExport:
    repo: https://github.com/magento/saas-export.git
    branch: develop-storefront
  # "saasExport" dependencies:
  dataSolutionsServicesId:
    repo: https://github.com/magento/data-solutions-services-id.git
    branch: develop-storefront
  magentoServicesConnector:
    repo: https://github.com/magento/magento-services-connector.git
    branch: develop-storefront
```

Source (for internal use only): правильний сорс код (репо): https://git.corp.adobe.com/ecp/magento-repos/blob/cloud/sources.yaml 