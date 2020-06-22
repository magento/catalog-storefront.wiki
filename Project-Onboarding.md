# Local Development

There are multiple options to setup local development environment.
Please read the following documents to understand main concepts and choose the option that works best for you.

1. [Using Magento Cloud Docker DevBox](https://github.com/magento/catalog-storefront/wiki/Magento-Cloud-DevBox-for-Local-Development)
2. [DevBox from Andrii Lugoviy](https://github.com/magento/catalog-storefront/wiki/Andrii-Lugovyi-DevBox-for-Local-Development)
3. [Custom DevBox](https://github.com/magento/catalog-storefront/wiki/Custom-DevBox-for-Local-Development)

## Setup for web API/integration tests

Add parameter to dev/tests/api-functional/config/install-config-mysql.php.dist (notice that dashes used here)

```
'consumers-wait-for-messages'  => '0',
```

Copy dev/tests/integration and dev/tests/api-functional from storefront (ce and ee repos) into dev/tests/integration and dev/tests/api-functional accordingly.

Or you can update env.php to set this setting to "0":
```
    'queue' => [
        'consumers_wait_for_messages' => 0,
         ....
    ]
```

## Troubleshooting

### Docker services die unexpectedly

Check how much RAM you dedicate to Docker and whether other Docker services are running.
To be on safe side, it is recommended to dedicate 6 GB to docker when working with the project. This assumes no other services are running. If you run other Docker services, adjust accordingly.

### Docker services don't start

This may be caused by conflicts with other Docker services running on your machine.
Check if you run any other services and whether they try to use same resources.
One of the common resource conflict is port allocation.
Use `docker-compose.yml` as a reference for which ports are used by Magento DevBox and make sure they don't conflict with other running services.