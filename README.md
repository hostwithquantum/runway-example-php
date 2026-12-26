

# Runway Example php App

This is an example app demonstrating how to deploy a php app
to [runway](https://www.runway.horse/).

* clone this repo, and navigate into that directory
* `runway app create`
* `runway app deploy`
* `runway open`

You can then deploy changes by `git commit`ing them, and running `runway app
deploy` again.

This is the [Symfony Demo Application](https://github.com/symfony/demo),
created with `composer create-project symfony/symfony-demo my_project`
(demo `v3.2.0`, Symfony `8.2`, PHP `8.4` or newer).

### PHP Extensions

The buildpack enables every extension that `composer.json` requires. The demo
already requires `ext-pdo_sqlite`. We add `ext-pdo` (`pdo_sqlite` does not load
without it) and `ext-zlib` (needed to unpack the Sass binary during the build):

```sh
composer require ext-pdo ext-zlib
```

### Webserver and PHP-FPM setup

We also configure some defaults for the buildpack in `project.toml`:
```toml
[ build ]
  [[ build.env ]]
    name="BP_PHP_SERVER"
    value="nginx" # we want nginx, with php-fpm
  [[ build.env ]]
    name="BP_PHP_ENABLE_HTTPS_REDIRECT"
    value="false" # no http-to-https redirects, the runway platform handles that
  [[ build.env ]]
    name="BP_PHP_WEB_DIR"
    value="public" # standard web directory for a symfony app
  [[ build.env ]]
    name="BP_COMPOSER_INSTALL_OPTIONS"
    value="" # reset composer options, standard is --no-dev
```

([more options are available](https://paketo.io/docs/howto/php/) but this is
 all we need for symfony)

We also tell nginx to fallback to the `index.php`, by putting a
`symfony-server.conf` into `.nginx.conf.d`:
```
location / {
    # try to serve file directly, fallback to index.php
    try_files $uri /index.php$is_args$args;
}
```

### Assets

The demo uses AssetMapper. The assets must be compiled during the build, so we
add one command to `post-install-cmd` in `composer.json`:

```patch
--- a/composer.json
+++ b/composer.json
         "post-install-cmd": [
-            "@auto-scripts"
+            "@auto-scripts",
+            "@php bin/console asset-map:compile"
         ],
```

### Runtime Config

We also need to set `APP_ENV` to `prod` during runtime:
* `runway app config set APP_ENV=prod`

