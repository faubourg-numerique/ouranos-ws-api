# OURANOS-WS API

## WoT policy deployment

The API processes deployment requests in its own PHP runtime. The YAML extension must be enabled in that runtime, and `composer install` from `src/` installs the Symfony YAML component. The Docker image includes both dependencies.

On a package-based installation, use the YAML extension matching the PHP version used by Apache or PHP-FPM, for example `php8.1-yaml` for PHP 8.1.

The host configured in `WOT_SERVER_HOST` runs system and Docker Compose commands over SSH. It needs the WoT Compose project and the configured SSH user's existing permissions to update the APISIX and OPA files and run Docker Compose.
