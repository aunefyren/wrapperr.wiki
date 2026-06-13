Hosting Wrapperr using Docker is probably the easiest option.

Docker sets up the environment, but afterward I recommend reading the start of the '[Essential configuration options](https://github.com/aunefyren/wrapperr#essential-configuration-options)' section for an explanation of the Wrapperr functionality/admin page! 

Docker images are pre-built, but you might want to change the Dockerfile. The `Dockerfile` and `entrypoint.sh` live in the root of this repo. It's a really simple configuration, so modify it as preferred and then build it. If you just want to launch the [pre-built image](https://github.com/aunefyren/wrapperr/pkgs/container/wrapperr) of Wrapperr, simply execute this docker command, pulling the image from the GitHub Container Registry and exposing it on port ```8282```:

```
$ docker run -p '8282:8282' --name 'wrapperr' ghcr.io/aunefyren/wrapperr:latest
```

It should now be accessible on: ```http://localhost:8282```

<br>
<br>

If you use Docker Compose you could do something like this in your ```docker-compose.yml```:

```yaml
services:
    wrapperr:
        image: ghcr.io/aunefyren/wrapperr:latest
        container_name: wrapperr
        ports:
            - '8282:8282'
        restart: unless-stopped
```

And launch the file with:

```
$ docker-compose up
```

<br>
<br>

## Configuration with environment variables

A subset of deploy-level options can be set with environment variables, which the container forwards to Wrapperr as startup flags. A variable only overrides the value in `config.json` when it is explicitly set, and the value is then persisted, so most users configure these once (or just use the admin page instead).

Variables use `UPPER_SNAKE_CASE` (for example `APPLICATION_URL`, `TIMEZONE`, `PLEX_AUTH`). See the full list in the '[Startup flags & environment variables](https://github.com/aunefyren/wrapperr#startup-flags--environment-variables)' table in the README.

```yaml
services:
    wrapperr:
        image: ghcr.io/aunefyren/wrapperr:latest
        container_name: wrapperr
        ports:
            - '8282:8282'
        environment:
            TIMEZONE: America/New_York
            PLEX_AUTH: "true"
        restart: unless-stopped
```

> Boolean values must be quoted in Compose (`"true"` / `"false"`), otherwise YAML turns them into booleans and Docker rejects the non-string value.

<br>
<br>

## Persisting the config & running as a user (volume, PUID/PGID)

To keep your configuration, cache and posters between container restarts, mount a volume for `/app/config`:

```yaml
services:
    wrapperr:
        image: ghcr.io/aunefyren/wrapperr:latest
        container_name: wrapperr
        ports:
            - '8282:8282'
        volumes:
            - './config:/app/config'
        environment:
            PUID: 1000
            PGID: 1000
        restart: unless-stopped
```

By default the container starts as root, takes ownership of `/app/config`, and then drops privileges to UID/GID `1000:1000` before running Wrapperr. Set `PUID` / `PGID` to match the user that owns the mounted folder on the host so Wrapperr can read and write to it. Find your IDs with `id -u` and `id -g`.

If you instead start the container with `--user` (for example `docker run --user 1000:1000 ...`), the entrypoint runs as that user directly and ignores `PUID` / `PGID`; in that case make sure the mounted folder is already writable by that user.
