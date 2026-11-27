# Moyo relay server

A relay server stores and syncs the chats of the accounts that name it. It holds no key that
opens them. This repository holds the compose file and its image,
`ghcr.io/mrtolkien/moyo-server`, for 64-bit Intel and ARM machines. The image's tag `latest` is the
newest release, and each release also has a tag of its own, such as `0.4.0`.

## Run it

1. Copy [`compose.yaml`](compose.yaml) into a new project, for example in Synology's Container
   Manager, or in a folder with `docker compose`.
2. Put your account ID after `MOYO_OWNERS=`. Moyo shows it in Settings, under Account. Several
   accounts go in one line, separated by commas.
3. Start the project. The container's log shows the server's address and how to connect a device.

The server uses the host's network: UDP port 4321 must be reachable for the sync, and its page is
on `http://127.0.0.1:4320/`, for the machine itself only.

## Settings

Both settings are environment variables of the compose file:

- `MOYO_OWNERS` names the accounts that own the server. The server lets them in, and their Moyo
  app shows the server's facts and can update it.
- `MOYO_AUTO_UPDATE` is on unless it is `off`. Set it to `off` to install a release only when its
  owner asks, from the app or the page.

## Let someone else in

The server stores only for the accounts that it lets in. Let another account in with:

```sh
docker exec moyo-server moyo-server allow <account ID>
```

`docker exec moyo-server moyo-server status` lists the accounts that it stores for, and their size.

## Updates

The server checks for a new release every hour. It installs only a release that we signed, and it
goes back to the version before when a release does not start. Its data stays in the volume
`moyo-server-data`: removing the container keeps it.
