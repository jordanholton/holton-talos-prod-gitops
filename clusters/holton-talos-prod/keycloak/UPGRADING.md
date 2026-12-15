# Upgrading Keycloak

The chart version in `helmrelease.yaml` is pinned on purpose. Keycloak minor
releases (26.7 → 26.8) migrate the database schema on first start. After that the
old version can't run against the database. Two different minors must never run
side by side either: a rolling update with `replicas: 2` would do exactly that.
Patch releases (26.8.1 → 26.8.2) can roll normally.

## Minor or major upgrade (expect a few minutes of downtime)

```sh
CTX=admin@holton-talos-prod

# 1. Back up the keycloak database. A rollback means restoring this dump.
PRIMARY=$(kubectl --context $CTX -n cnpg-system get pod \
  -l cnpg.io/cluster=holton-prod-postgres-1,cnpg.io/instanceRole=primary -o name)
kubectl --context $CTX -n cnpg-system exec "$PRIMARY" -c postgres -- \
  pg_dump -Fc keycloak > keycloak-$(date +%Y%m%d-%H%M).dump
ls -lh keycloak-*.dump    # check that it isn't empty; it holds secrets, so keep it private

# 2. Stop Flux from rolling the StatefulSet, then stop Keycloak (downtime starts).
flux --context $CTX suspend helmrelease keycloak -n flux-system
kubectl --context $CTX -n keycloak scale statefulset keycloak-keycloakx --replicas=0
kubectl --context $CTX -n keycloak wait --for=delete pod -l app.kubernetes.io/name=keycloakx --timeout=180s

# 3. Merge the version bump to main, then let Flux pick it up.
flux --context $CTX reconcile source git flux-system
flux --context $CTX resume helmrelease keycloak -n flux-system   # runs the helm upgrade, back to 2 replicas

# 4. Watch: pod 0 migrates the schema, then pod 1 joins.
kubectl --context $CTX -n keycloak get pods -w
kubectl --context $CTX -n keycloak logs keycloak-keycloakx-0 | grep -iE 'migrat|started|error'
```

## Verify

```sh
kubectl --context $CTX -n keycloak get sts keycloak-keycloakx \
  -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
curl -s https://sso.holton.xyz/realms/tools-holton-xyz-internal/.well-known/openid-configuration | jq .issuer
# Both pods should be in one cache cluster: look for a view with 2 members.
kubectl --context $CTX -n keycloak logs keycloak-keycloakx-1 | grep -i 'view'
```

Then sign in to the admin console and open the tools-holton-xyz-internal realm.

## Rollback

You can't downgrade the image in place. To go back: suspend the HelmRelease, scale to 0,
restore the dump into the `keycloak` database with `pg_restore --clean --if-exists -d keycloak`,
revert the commit, then resume.

## History

- 2026-12: chart 2.6.0 (Keycloak 25.0.0) → 7.4.0 (Keycloak 26.8.2).
  - Changed the cache stack from `kubernetes` (DNS_PING) to the chart's default, `jdbc-ping`.
  - Changed `KEYCLOAK_ADMIN*` to `KC_BOOTSTRAP_ADMIN_*`.
  - Set `http.relativePath: "/"`, so the health probes match the root path.
  - Removed env vars that duplicated what the chart already sets.
