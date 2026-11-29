# aiostreams

![Version: 0.2.0](https://img.shields.io/badge/Version-0.2.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: rolling](https://img.shields.io/badge/AppVersion-rolling-informational?style=flat-square)

AIOStreams combines Stremio addons and lets you filter, sort, and customize streams.

**Homepage:** <https://github.com/raefon/kdlhost-charts/tree/main/charts/aiostreams>

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://raefon.github.io/kdlhost-charts/ | common | ~0.3.0 |

## Configuration

Set `env.BASE_URL` to the public URL of the instance. AIOStreams also requires a persistent `SECRET_KEY` with 64 hexadecimal characters. Create a Kubernetes Secret and pass it through `envFrom`, for example:

```yaml
envFrom:
  - secretRef:
      name: aiostreams-secrets
```

The secret must contain a `SECRET_KEY` key. Generate a key with `openssl rand -hex 32`. Keep the same key across restarts; changing it makes previously stored encrypted configurations unreadable.

The chart creates a 1 GiB PVC mounted at `/app/data` by default. Configure ingress under `ingress.main` when exposing the addon outside the cluster; Stremio requires HTTPS for remote addons.
