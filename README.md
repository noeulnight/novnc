# noVNC Docker Image

This repository builds a Docker image that includes `noVNC` and `websockify`.

The container proxies traffic to a target VNC server and allows key noVNC behavior to be configured through environment variables at runtime.

Published image:

```text
ghcr.io/noeulnight/novnc:latest
```

## Included

- `noVNC v1.6.0`
- `websockify v0.13.0`
- Credential injection using `VNC_USERNAME` and `VNC_PASSWORD`
- Runtime support for `AUTOCONNECT` and `VIEW_ONLY`

## Environment Variables

| Name | Default | Description |
| --- | --- | --- |
| `VNC_SERVER` | `localhost:5900` | Target VNC server address |
| `VNC_USERNAME` | `""` | VNC username passed to noVNC |
| `VNC_PASSWORD` | `""` | VNC password passed to noVNC |
| `AUTOCONNECT` | unset | Enables noVNC autoconnect |
| `VIEW_ONLY` | unset | Enables noVNC view-only mode |

If `VNC_USERNAME` or `VNC_PASSWORD` is set, the noVNC credentials object is injected in the following form:

```js
credentials: { username: VNC_USERNAME, password: VNC_PASSWORD }
```

## Build

```bash
docker build -t ghcr.io/noeulnight/novnc:latest .
```

## Run Example

```bash
docker run --rm -p 6080:6080 \
  -e VNC_SERVER=host.docker.internal:5900 \
  -e VNC_USERNAME=my-user \
  -e VNC_PASSWORD=my-password \
  -e AUTOCONNECT=true \
  ghcr.io/noeulnight/novnc:latest
```

Open `http://localhost:6080` in a browser to access the noVNC UI.

## How It Works

- On startup, the container runs `/root/noVNC/utils/novnc_proxy --vnc ${VNC_SERVER}`.
- If `VNC_USERNAME` or `VNC_PASSWORD` is present, the container patches upstream noVNC `app/ui.js` at runtime so credentials are supplied from environment variables.
- `AUTOCONNECT` and `VIEW_ONLY` are applied using the same runtime patching approach.
