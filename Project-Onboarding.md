# Local Development

## Initial Setup

### Prerequisites

1. PHP
1. Composer
1. GitHub token
1. Docker
1. mutagen.io

### Setup

1. Clone https://github.com/magento-architects/storefront-cloud-project.git and switch to corresponding feature branch branch.
```
git clone -b <branch> git@github.com:magento-architects/storefront-cloud-project.git
```
Base branch is `production`.
Add environment variable `GITHUB_TOKEN` to access necessary repositories: `export GITHUB_TOKEN=<your_token>`.

2. Follow https://devdocs.magento.com/cloud/docker/docker-mode-developer.html instructions to generate the project and start DevBox.

* Make sure Docker has at least 6GB of RAM.
* Skip step 1 about "application template". This repo is a ready project.
* `auth.json` is not needed for ECP project, skip this step.
* `composer install` clones all specified Magento repos (see [.magento.env.yaml](https://github.com/magento-architects/storefront-cloud-project/blob/production/.magento.env.yaml) or [composer.json](https://github.com/magento-architects/storefront-cloud-project/blob/production/composer.json)), this may take a while.
   * If you don't have all required environment dependencies, you can try to run Composer with `--ignore-platform-reqs`. This step is needed mostly do download and link the repositories.

3. Add `127.0.0.1 magento2.docker` to hosts file

Magento should be available at https://magento2.docker/

#### Steps summary

For Mac OS:
```
# Clone project
mkdir sf-app && cd sf-app
git clone -b <branch> git@github.com:magento-architects/storefront-cloud-project.git .

# Set GitHub token env var
echo 'export GITHUB_TOKEN=<your_token>' >> ~/.bash_profile
source ~/.bash_profile

# Build project
composer install
./vendor/bin/ece-docker build:compose --mode=developer --sync-engine=mutagen --with-cron

# Start DevBox
docker-compose up -d
./mutagen.sh
 
# wait a little bit for files to sync, or next steps can fail

# Deploy Magento application to DevBox 
docker-compose run deploy cloud-deploy
docker-compose run deploy cloud-post-deploy

# Add DevBox Magento domain to hosts
sudo -- sh -c "echo '127.0.0.1 magento2.docker' >> /etc/hosts"
```

Updated steps for Mac OS (not tested):
```
# Clone project
mkdir sf-app && cd sf-app
git clone -b <branch> git@github.com:magento-architects/storefront-cloud-project.git .

# Set GitHub token env var
echo 'export GITHUB_TOKEN=<your_token>' >> ~/.bash_profile
source ~/.bash_profile

# Clone repositories and dependencies
composer install

# Start DevBox
docker-compose up -d
./mutagen.sh

# wait a little bit for files to sync, or next steps can fail

# Update dependencies on real environment
docker-compose run deploy composer install --no-scripts

# Deploy Magento application to DevBox
docker-compose run deploy cloud-deploy
docker-compose run deploy cloud-post-deploy

# Add DevBox Magento domain to hosts
sudo -- sh -c "echo '127.0.0.1 magento2.docker' >> /etc/hosts"
```

Please contribute to help provide steps summary for other OS.

## Project branches

* https://github.com/magento/catalog-storefront ecp-513
* https://github.com/magento/catalog-storefront-ee develop
* https://github.com/magento/saas-export ECP-513
* https://github.com/magento-architects/magento2ce 2.3.4-develop-storefront
* https://github.com/magento-architects/magento2ee 2.3.4-develop-storefront
* https://github.com/magento-architects/magento-services-connector master
* https://github.com/magento-architects/data-solutions-services-id master

These branches are for https://github.com/magento/catalog-storefront/issues/15.

## Setup for web API tests

Add parameter in evn.php.
```
'catalog-store-front' => [
    'connections' => [
        'default' => [
            'protocol' => 'http',
            'hostname' => 'localhost',
            'port' => '9200',
            'username' => '',
            'password' => '',
            'timeout' => 3
        ]
    ],
    'timeout' => 60,
    'alias_name' => 'catalog_storefront',
    'source_prefix' => 'catalog_storefront_v',
    'source_current_version' => 1
],
'queue' => [
    'amqp' => [
        'host' => 'localhost',
        'port' => '5672',
        'user' => 'guest',
        'password' => 'guest',
        'virtualhost' => '/'
    ],
    'consumers_wait_for_messages' => 0,
],
```

Add parameter to dev/tests/api-functional/config/install-config-mysql.php.dist (notice that dashes used here)

```
'consumers-wait-for-messages'  => '0',
```

Copy dev/tests/integration and dev/tests/api-functional from storefront (ce and ee repos) into dev/tests/integration and dev/tests/api-functional accordingly.

## Consumers needed to be run for development
* bin/magento queue:consumers:start storefront.catalog.data.consume
* bin/magento queue:consumers:start storefront.catalog.product.update
* bin/magento queue:consumers:start catalog.export.consumer
* bin/magento queue:consumers:start storefront.catalog.category.update

No need to run these consumers in tests
