# Local Development

There are multiple options to setup local development environment.
Please read this document to understand main concepts and choose the option that works best for you.

## Using Magento Cloud Docker DevBox

This is official Magento DevBox developed originally for Magento Cloud scenarios.
Based on Docker Compose.

Pros:
- official Magento image, has will continue to have Magento support, including compatibility with any Magento changes
- close to production state of the application in Magento Cloud

Cons:
- more oriented for testing scenarios, though `developer` mode is in progress and will be improving

As part of this project, it is currently recommended for:

1. testing purposes
2. DevBox track (should be announced soon)

### Initial Setup

#### Prerequisites

1. PHP
1. Composer
1. GitHub token
1. Docker
1. mutagen.io

#### Setup

1. Clone https://github.com/magento-architects/storefront-cloud-project.git and switch to corresponding feature branch branch.
```
git clone -b <branch> git@github.com:magento-architects/storefront-cloud-project.git
```
Base branch is `production`.
Add environment variable `GITHUB_TOKEN` to access necessary repositories: `export GITHUB_TOKEN=<your_token>`.
Follow https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line to generate your token.

2. Follow https://devdocs.magento.com/cloud/docker/docker-mode-developer.html instructions to generate the project and start DevBox.

* Make sure Docker has at least 6GB of RAM.
* Skip step 1 about "application template". This repo is a ready project.
* `auth.json` is not needed for ECP project, skip this step.
* `composer install` clones all specified Magento repos (see [.magento.env.yaml](https://github.com/magento-architects/storefront-cloud-project/blob/production/.magento.env.yaml) or [composer.json](https://github.com/magento-architects/storefront-cloud-project/blob/production/composer.json)), this may take a while.
   * If you don't have all required environment dependencies, you can try to run Composer with `--ignore-platform-reqs`. This step is needed mostly do download and link the repositories.

3. Add `127.0.0.1 magento2.docker` to hosts file

Magento should be available at https://magento2.docker/

##### Steps summary

For Mac OS.
Create an executable file `init_project.sh` with the following content:
```
#!/usr/bin/env bash

set -ex

# Clone project
mkdir "$1" && cd "$1"
git clone -b "$3" git@github.com:magento-architects/storefront-cloud-project.git .

# Set GitHub token env var
set +x
export GITHUB_TOKEN=$2
echo "export GITHUB_TOKEN=$2" >> ~/.bash_profile
set -x

# Clone repositories and dependencies
composer install --ignore-platform-reqs

# Start DevBox
docker-compose up -d
./mutagen.sh

# wait a little bit for files to sync, or next steps can fail
set +x
while [[ ! -z $(mutagen list | grep Status: | grep -v 'Watching for changes') ]]
do
  echo "Waiting: files are syncing..."
  sleep 1
done
echo "Files are synced. Proceed."
set -x

# Update dependencies on real environment
docker-compose run deploy composer install --no-scripts

# Deploy Magento application to DevBox
docker-compose run deploy cloud-deploy
docker-compose run deploy cloud-post-deploy

# Add DevBox Magento domain to hosts
sudo -- sh -c "echo '127.0.0.1 magento2.docker' >> /etc/hosts"
```

Review and adjust the script if needed and run as following:
```
./init_project.sh <project-dir> <github-token> <branch>
```
- `<project-dir>` - new dir where the project will be located. The script creates it.
- `<github-token>` - your GitHub token
- `<branch>` - feature branch of this repository

Please contribute to help provide scripted steps for other OS.

## DevBox from Andrii Lugoviy

Based on Docker Compose.

See https://github.com/duhon/magento-docker/tree/storefront for the version adjusted for this project.
Look at https://github.com/duhon/magento-docker/tree/storefront#how-to-install as it already includes information necessary for this project.

Pros:
- repositories linking is adjusted for development scenarios: files are linked and so can be directly committed to corresponding repos)

Cons:
- file structure does not correspond to production state
- dependencies of packages are not taken into account

As part of this project, it is currently recommended for:
1. development based on Magento 2.4 (issue #17 and related tickets)

## Custom Setup

If you like your DevBox the most, feel free to use it (with some limitations, see bellow).
In this case, the project still needs to be composed.
And, again, there are multiple options for this.

### `app-based` Code Structure

You can use a script for linking files from multiple repos into Magento working folder.
Find script here https://github.com/magento/partners-magento2ee/blob/2.4-develop/dev/tools/build-ee.php
Though it is part of EE, it can link arbitrary repositories.
See https://github.com/duhon/magento-docker/blob/storefront/clone_repos for an example usage for this project.

### Composer-based Structure

Use Composer repository `type`=`path` to compose your `composer.json` to link repositories.
See an example in https://github.com/magento/storefront-cloud-project/blob/ECP-513/composer.json.
Limitation of this method is files not included in any package, won't be linked in an easy setup.

### Limitations

This approach should not be used for tickets on the DevBox track, as in this track we will require you to use Magento Cloud DevBox.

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