# Config for a containerized WordPress dev environment with Xdebug + Devin agent container with Cypress

Development only! Don't use insecure credentials in production.

## Permission issues

Depending on your local environment you may run into issues modifying files on the host using your host user, while maintaining permissions for Apache to modify files via the container. If this is the case:

Get the group name of apache-created files on the host:
```
ls -l
```

Add your host user to the group:
```
sudo usermod -a -G [group name] [host username]
```

Log in and out to apply changes. Check you were added to the group:
```
groups
```

Then add group write (and execute, for directories) permissions to the files:
```
./setGroupPermissions.sh
```

(I encountered this problem on Linux but not on MacOs.)

## Linting

Install tooling:
```
composer install
npm install
```

### Lint PHP

```
vendor/bin/phpcs <path>
vendor/bin/phpcbf <path>
```
Or:
```
composer lint:php -- <path>
composer lint:php:fix -- <path>
```

### Lint CSS and JS

```
npm run lint:css -- "<path>/**/*.{css,scss}"
npm run lint:js -- "<path>/**/*.js"
```

## Devin container

Devin container config is in `.devcontainer/`.

`--group-add=33` puts the agent in the `http` group, so it can write to `wp-content` (`http:http`, group-write).

The container mounts only the workspace, at `/var/www/html`. It is not on the compose network, so `db` and the site are unreachable from inside it, and it has no access to `$HOME`, SSH keys, or the docker socket.

Image contains PHP, Node, Git, `phpcs`, Chrome and Cypress.

### Authentication

In Devin, open the workspace root and pick **Dev Containers: Reopen in Container**. The first session needs a login inside the container:

```
devin auth login --force-manual-token-flow
```

The Devin login will then be stored in a `devin-auth` volume on the host.

WordPress redirects to `localhost:8081`, which inside the container is the container itself. `postStartCommand` starts a `socat` forwarder so the host site is reachable at `localhost:8081` from inside — for `curl` and Cypress. Change the port in both places if your compose file uses another one.

### Deny list

`.devin/config.json` applies to both container and host.

Note that bypass mode overrides deny list.

### End-to-end tests

From the theme directory inside the container:

```
CYPRESS_BASE_URL=http://localhost:8081 npm run cy:run
```
