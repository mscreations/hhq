# hhq Helm chart

Deploys HappyHome Quest, optionally alongside one or more plugins
(e.g. billtracker-plugin) running as **sidecar containers in the same pod**,
so hhq reaches them over `localhost:<port>` instead of a separate Service.

This chart lives alongside the plain kustomize manifests in `../k8s` - use
whichever deployment method suits your setup. Neither depends on the other.

## Install

From a local checkout:

```sh
helm install hhq deploy/helm/hhq -n hhq --create-namespace -f my-values.yaml
```

Or from the published OCI chart (see the top-level README's "Versioning &
releases" section) - `--version` is required, there's no floating `latest`:

```sh
helm install hhq oci://ghcr.io/mscreations/charts/hhq --version 1.2.0 \
  -n hhq --create-namespace -f my-values.yaml
```

Use `oci://ghcr.io/mscreations/charts/hhq-dev` instead for a dev-channel build.

## Secrets you must create yourself

This chart never templates a Secret with real credentials - only
`existingSecret`-style name references. Create these in the release
namespace before installing (see `../k8s/secret-example.yaml` for the
field/key reference each one needs):

| values.yaml key                        | Default name        | Required keys                                            |
|-----------------------------------------|----------------------|-----------------------------------------------------------|
| `hhq.existingSecrets.app`               | `hhq-app-secrets`    | `ENCRYPTION_KEY` (required) - the initial parent account(s) come from `bootstrap.parents` instead of a key here |
| `hhq.existingSecrets.smtp`              | `hhq-smtp`           | `SMTP_HOST`, `SMTP_USER`, `SMTP_PASSWORD`                  |
| `hhq.existingSecrets.db`                | `myapp-postgres-app` | `host`, `port`, `dbname`, `user`, `password` (CNPG shape)  |
| `hhq.extraMounts[].secretName`          | (unset)              | One key per file referenced by a `parents[].password_file` or `calendars[].password_file` (see below) |
| `bootstrap.external`                    | (unset)              | A raw volume source (Secret, ConfigMap, PVC, etc) containing the bootstrap JSON files, if using `bootstrap.external` instead of the inline lists (see below) |
| `plugins[].existingSecret.app`          | (unset)              | Plugin-specific, e.g. `ENCRYPTION_KEY` for billtracker-plugin |
| `plugins[].existingSecret.db`           | (unset)              | Only needed if that plugin's `useHhqDbSecret: false` - `host`, `port`, `dbname`, `user`, `password` (CNPG shape) |

## Bootstrap config files

hhq reads `parents.json` / `children.json` / `chores.json` /
`assignments.json` / `calendars.json` / `plugins.json` from `CONFIG_DIR`
(default `/config`) on every startup - see this repo's top-level
`CLAUDE.md` for the full field reference. This chart sources them as
follows:

- `bootstrap.parents` / `bootstrap.children` / `bootstrap.chores` /
  `bootstrap.assignments` / `bootstrap.calendars` - plain YAML lists in
  `values.yaml`, rendered into a ConfigMap. This is safe even for `parents`
  and `calendars`, since each entry's password (and `parents`' username)
  should be given as `password_file`/`email_file` (a path into a Secret
  mounted via `hhq.extraMounts`, see below) rather than a plain
  `password`/`email` field - the same convention billtracker-plugin's
  `bills.json` uses. Setting both the plain and `_file` form on the same
  entry/field is a startup-time bootstrap error.
- `hhq.extraMounts` - mounts one or more existing Secrets (created outside
  this chart, never templated here) into the hhq container, for the
  password/username files `bootstrap.parents[].password_file` and
  `bootstrap.calendars[].password_file` point at. Same shape as a plugin's
  `extraMounts` (see below). Applies regardless of which bootstrap mode is
  in use.
- `plugins.json` is generated automatically from `.Values.plugins` - you
  never write it by hand, and it's always mounted at `CONFIG_DIR/plugins.json`
  on top of whichever bootstrap mode you're using below.

```yaml
bootstrap:
  calendars:
    - name: Mom's Fastmail
      provider: fastmail
      username: mom@fastmail.com
      password_file: /secrets/calendars/mom-fastmail-password
    - name: Dad's iCloud
      provider: icloud
      username: dad@icloud.com
      password_file: /secrets/calendars/dad-icloud-password

hhq:
  extraMounts:
    - name: calendars
      secretName: hhq-calendar-passwords
      mountPath: /secrets/calendars
      items:
        - key: mom-fastmail-password
          path: mom-fastmail-password
        - key: dad-icloud-password
          path: dad-icloud-password
```

### Alternative: an externally-managed bootstrap directory

Instead of the inline lists above, `bootstrap.external` mounts an
already-populated directory (any raw Kubernetes volume source - a Secret,
ConfigMap, PVC, hostPath, etc, managed entirely outside this chart) directly
at `bootstrap.configDir`, containing whichever of `parents.json`/
`children.json`/`chores.json`/`assignments.json`/`calendars.json` you need.
This is **mutually exclusive** with `bootstrap.parents`/`children`/`chores`/
`assignments`/`calendars` above - `helm template`/`helm install` fails if
both are set. `plugins.json` is still auto-generated by this chart and
mounted on top, regardless of which mode you use.

```yaml
bootstrap:
  external:
    secret:
      secretName: hhq-bootstrap-files
```

```sh
kubectl create secret generic hhq-bootstrap-files \
  --from-file=parents.json --from-file=calendars.json -n hhq
```

## Plugin sidecars

Add entries to `plugins:` to run a plugin (e.g. billtracker-plugin) as an
extra container in the same pod as hhq:

```yaml
plugins:
  - name: billtracker
    image:
      repository: ghcr.io/mscreations/billtracker-plugin
      tag: latest
    port: 8090
    useHhqDbSecret: true          # reuse hhq's own DB secret (common case)
    existingSecret: billtracker-app-secrets   # must contain ENCRYPTION_KEY
    bootstrapFiles:
      bills.json: |
        [{"name": "Electric", "amount": 128.43, "schedule": "monthly", "day_of_month": 5}]
```

Only hhq gets a Kubernetes Service - plugin containers are reachable
exclusively via `localhost:<port>` from within the pod, matching
billtracker-plugin's own "no Ingress, server-to-server only" trust model.

Set `useHhqDbSecret: false` and provide `host`/`port`/`dbname`/`user`/`password`
keys on the plugin's own `existingSecret` if a plugin should use a separate
database instead of sharing hhq's.

For secret material a plugin needs as a *file* rather than an env var (e.g.
billtracker-plugin's `*_PASSWORD_FILE`-style options), add `extraMounts` -
each entry mounts an existing Secret (created outside this chart, never
templated here) into that plugin's container only:

```yaml
plugins:
  - name: billtracker
    ...
    env:
      SIMPLEFIN_PASSWORD_FILE: /secrets/simplefin/password
    extraMounts:
      - name: simplefin
        secretName: billtracker-simplefin
        mountPath: /secrets/simplefin
        items:
          - key: password
            path: password
```

## Extra manifests

`extraManifests` renders arbitrary additional Kubernetes objects alongside
this chart's own resources - useful for things this chart doesn't model
directly (a NetworkPolicy, an ExternalSecret, a second Ingress, etc):

```yaml
extraManifests:
  - apiVersion: v1
    kind: ConfigMap
    metadata:
      name: hhq-extra-example
      namespace: "{{ .Release.Namespace }}"
    data:
      foo: bar
```

Each entry is passed through `tpl`, so quoted string fields can reference
chart template values/functions (`{{ .Release.Namespace }}`,
`{{ include "hhq.fullname" . }}`, etc).

## Ingress

Enable exactly one (or neither, for cluster-internal-only access):

```yaml
ingress:
  enabled: true
  className: nginx
  host: hhq.example.com

# or

httpRoute:
  enabled: true
  annotations: {}   # optional, added to the HTTPRoute's metadata
  parentRefs:
    - name: my-gateway
      namespace: gateway-system
  hostnames: ["hhq.example.com"]
```
