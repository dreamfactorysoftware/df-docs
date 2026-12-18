---
sidebar_position: 3
title: Docker Installation
id: docker-installation
description: Install DreamFactory with Docker and docker-compose. Includes MySQL, Redis, and sample PostgreSQL database setup — get a full API platform running in minutes.
keywords: [Docker, docker-compose, DreamFactory installation, container deployment, NGINX, PHP, MySQL, Redis]
difficulty: beginner
---

# Docker installation

Our Docker container includes everything you need to run DreamFactory, including Ubuntu, PHP 8.3+, and the NGINX web server. It also includes all required PHP extensions and a sample Postgres Database. With these tools you can begin experimenting with the latest DreamFactory version as quickly as you can spin up the container!

## Prerequisites

- Git
  - See: https://www.github.com
- Docker
  - See: https://docs.docker.com/installation
- Docker Compose
  - See: https://docs.docker.com/compose/install

## Overview

The DreamFactory docker application is set up to use docker-compose. To build and deploy the application, follow these steps:

  1. Clone the [docker repo](https://github.com/dreamfactorysoftware/df-docker.git)

    ```
    cd ~/repos (or wherever you want the clone of the repo to be)
    git clone https://github.com/dreamfactorysoftware/df-docker.git
    cd df-docker
    ```
  
  2. Edit the docker-compose.yml file (optional)

    The docker-compose yaml file has default settings for installing DreamFactory, but you may wish to edit the persistent or sample database details, usernames and passwords, or ports to access the application. You must edit the docker-compose file prior to building and running DreamFactory for these changes to take effect.

  3. Build images with `docker-compose build`

    :::caution Backup your APP_KEY
    Running this after an initial deployment rebuilds the entire application unless you save and re-use the APP_KEY as described below.
    :::

  4. Start containers with `docker-compose up -d`
  
    This command spins up 4 containers:
    ```
    df-docker-web
      - The DreamFactory application and web portal.
    mysql:8.0
      - A MySQL container for the system database.
    redis
      - A Redis instance used for caching.
    aa8y/postgres-dataset
      - A PostGreSQL Database with over 100k records for testing.
    ```

    Your terminal output should look like this:
    ![docker-compose up -d terminal output](/img/docker-install/docker-compose-up-terminal-output.png)

  5. Access the Admin UI

    By default, docker-compose is on localhost port 80. To access the application, open `http://localhost` or `http://127.0.0.1` in a browser window.
    
    The first time docker-compose is executed, it may take a few minutes to load and accept traffic. If port 80 is taken by another application, edit the docker-compose yaml file to use a different port (e.g. 8080) and return to step 3 above.

    Once the web server is live, a splash screen displays briefly:

    ![docker splash screen](/img/docker-install/docker-compose-splash-page.png)

    Continue waiting for the application to load and do not click back or refresh at this time. Occasionally the page loads before the DB migrations are completed. If that happens a light red screen with an error message displays. In that case it is safe to allow the jobs to finish and refresh the page. After a few minutes the **Create a System Administrator** page displays:

    ![docker create admin page](/img/docker-install/initial-login-create-admin-page.png)

    Complete the required fields and DreamFactory is ready to use!

## Persisting system database configs

After you have spun up your DreamFactory instance, you should save the APP_KEY value from the .env file located in the web container's /opt/dreamfactory directory. This can be done with the following command while DreamFactory is running:

  `docker-compose exec web cat .env | grep APP_KEY`

A few lines of output are display, but only need to copy the APP_KEY itself (everything after `APP_KEY=` through the final `=` sign).

![app key output](/img/docker-install/app-key-output.png)

Should you ever need to rebuild, set this value as the APP_KEY value in the docker-compose.yml file.  Uncomment the line in services -> web -> environment and paste your key from the above output, wrapped in single quotes.  This allows the new build to access the previous encrypted settings and prevent data loss and errors in the application.

![app key in docker-compose](/img/docker-install/app-key-docker-compose.png)

:::caution Backup your docker-compose file
If you've overridden other defaults such as database settings or ports, ensure that you backup your entire docker-compose file and compare your old values with the latest file. Skipping this step will lead to issues when upgrading.
:::

## Testing data

We mount a PostGres container with over 100k records to test without connecting your own data sets. To utilize the container, use the following connection details:

  To retrieve the host IP, run: `docker inspect <container-id for postgres> | grep "IPAddress"`

  ```
  Host: The docker IP from above
  Port: 5432
  Database Name: dellstore
  Username: postgres
  Password: root_pw
  ```

Use the settings above to add a new Database API Connection. This generates a fully documented and secure API from the PostGres container.

## Adding a commercial license

If you have received a license key and package files from DreamFactory, see [Activating Your License](activating-your-license.md) to apply them to your Docker instance.

## Installing Oracle Drivers

To enable Oracle database connectivity in your DreamFactory Docker container, see the [Installing Additional Drivers](installing-additional-drivers.md#enabling-oracle-in-docker) guide for detailed instructions on installing Oracle Instant Client and the PHP OCI8 extension in Docker containers.

## Upgrading your Docker instance

### Updating PHP only

The DreamFactory image gets PHP from the DreamFactory base image. To pick up a PHP security fix without changing your DreamFactory version, rebuild the container. The change you make to the `Dockerfile` first depends on the base image your df-docker version uses. For the October 2026 PHP fixes, follow [Docker: we rebuilt the base image](/Security/php-cve-2026-109618-109619#docker-we-rebuilt-the-base-image) in the PHP security advisory.

Two rules apply to every PHP rebuild:

- Set `APP_KEY` in `docker-compose.yml` before you rebuild. A new container without it generates a new key, and stored service passwords stop working.
- Build with `docker compose build --pull --no-cache web`. Without these flags, Docker reuses cached layers and you keep the old PHP.
- Pass your current DreamFactory version, for example `--build-arg BRANCH=7.5.0`. The `Dockerfile` clones DreamFactory from `master` unless you name a version, so a `--no-cache` rebuild without it upgrades DreamFactory to the latest release.

:::warning[Keep the base image and the df-docker version together]
The entrypoint in each df-docker release starts a specific PHP-FPM version. df-docker 7.4.0 and 7.5.0 use PHP 8.3 (`df-base-img:v7`). df-docker 7.6.0 and later use PHP 8.5 (`df-base-img:7.6`, `:7.7` or `:7.8`). Changing the `FROM` line between images with the same PHP version is safe. Changing it to an image with a different PHP version stops the container from starting.
:::

### Upgrading DreamFactory

As new features and enhancements are added to DreamFactory, you may want to upgrade to a newer version. To install a newer version of DreamFactory, you should:

  1. Backup your existing environment
    
    As a best practice, you should back up your files and system database before attempting to upgrade to a new version.  This includes extracting your `APP_KEY` from the existing docker container (see the Persisting system database configs section above).
  
  2. Update your repo with `git pull` and `git tag --list` to see the tagged versions available.

  3. Stop the DreamFactory container without deleting it with `docker-compose stop` (this brings the instance offline until the upgrade is complete).

  4. Check out the newer tagged version with `git checkout tags/{version}`.

    The df-docker version does not choose the DreamFactory version. The `Dockerfile` clones DreamFactory from `master` unless you pass a version, so add `--build-arg BRANCH={version}` to the build command in step 7 to install a specific release.

  5. Add the `APP_KEY` to the docker-compose file (see above for instructions).

    :::tip Ensure that you enclose the `APP_KEY` with single quotes.
    :::
  
  6. Modify any other settings in docker-compose as needed for your environment (compare the old docker-compose file with the new one as needed).

  7. Save your changes and rebuild the container with `docker-compose build --pull web` followed by `docker-compose up -d`. The `--pull` flag fetches the latest DreamFactory base image, which carries PHP security updates. Without it, Docker reuses the cached base image.

  8. Double-check that all services are running as expected with `docker-compose ps`.

    If any of the containers are not in a good state, you can view the logs with `docker-compose logs web` (or whatever container had the error).
  
  9. Once the containers are all up and running, check if the system DB schema needs a migration with `docker-compose exec web php artisan migrate:status`.  The output should look similar to this:

    ![artisan migrate:status](/img/docker-install/docker-artisan-migrate-status.png)

    If any rows don't show `Ran` for the job, you must manually run the migration with `docker-compose exec web php artisan migrate`.
  
  10. The final step is to clear the configuration and cache with:

    ```
    docker-compose exec web php artisan config:clear

    docker-compose exec web php artisan cache:clear
    ```

    After clearing the cache, open DreamFactory and verify the environment is operational.

## DreamFactory 8.0 settings {#dreamfactory-80-settings}

PHP-FPM does not see the container environment, so the entrypoint writes these settings to `/opt/dreamfactory/.env` on every start when they are set in the `web` service's `environment`. Change them in `docker-compose.yml` and run `docker compose up -d`.

| Variable | Default | Meaning |
|---|---|---|
| `DF_LOGIN_MAX_ATTEMPTS` | `5` | Failed logins per account and client address within the window; `0` turns this limit off |
| `DF_LOGIN_MAX_ATTEMPTS_PER_IP` | `100` | Failed logins per client address across all accounts within the window; `0` turns this limit off |
| `DF_LOGIN_DECAY_SECONDS` | `60` | Length of the failed login window in seconds |
| `DF_LOGIN_TRUSTED_PROXIES` | empty | Addresses or CIDR ranges of the proxies or load balancers in front of the container. Both DreamFactory's failed login limits and nginx count clients behind them by `X-Forwarded-For` |
| `DF_NGINX_LOGIN_RATE` | `10r/s` | Sign-in and password requests per client address that nginx accepts, per second (`10r/s`) or per minute (`600r/m`); `0` or `off` turns it off |
| `DF_NGINX_LOGIN_BURST` | `20` | Requests above the rate accepted at once from one address; `0` or `off` accepts none |
| `DF_NGINX_LOGIN_CONN` | `10` | Sign-in and password requests, and requests with HTTP Basic credentials, in progress at the same time from one address; `0` or `off` turns it off |
| `DF_APP_ROLE_FALLBACK` | `false` | `true` gives a user with no role for the app in use the role of their earliest role assignment for another app, during a move to roles per app |
| `DF_FILE_ALLOW_APPLICATION_DIRECTORIES` | `false` | `true` allows local file services rooted inside `/opt/dreamfactory` outside `storage/` and `public/` |
| `DF_SCRIPTING_DISABLE` | empty | Script engines to turn off: `all`, or names such as `php`, `nodejs`, `python`. Set `false` to turn them back on |
| `DF_JWT_REFRESH_TTL` | `20160` | Minutes a session can be refreshed; also how long its session record is kept |

The container's nginx passes only `/index.php` to PHP-FPM, and PHP reads its settings from `php.ini` and `conf.d` only (no `.user.ini`). If you mount your own site configuration over `/etc/nginx/sites-available/dreamfactory.conf`, start from the one in the df-docker repository so that it keeps these rules and the sign-in request limits. The load-balance compose file (`docker-compose.yml-load-balance`) sets `DF_LOGIN_TRUSTED_PROXIES` to its load balancer's address. With several DreamFactory containers, keep the shared Redis cache so the failed login counters are shared.

Upgrading from 7.x, read [Upgrading to DreamFactory 8.0](/upgrades-and-migrations/upgrading-to-dreamfactory-8.0).

## Platform-specific instructions

The containerized application should be compatible with any platform that supports docker and docker-compose, but depending on your system configuration, you may need to edit the `docker-compose.yml` to meet your needs.

  ### Mac M-series processors

  The docker containers were built on amd64 architecture.  Docker Desktop for Mac allows you to specify the platform, even if you are running an M-Series (M1/M2/M3) processor, by adding `platform: linux/amd64` to each service in the`docker-compose.yml` file.
  
  e.g.
  ```
  version: '3'
  services:
    mysql:
      platform: linux/amd64
      environment:
      ...
      ...
    redis:
      platform: linux/amd64
      image: redis
      ...
      ...
    web:
      platform: linux/amd64
      depends_on:
        - mysql
      environment:
      ...
      ...
  ```
  
  After adding the platform setting, you can deploy the application on MacBook M-series processors using the instructions above.