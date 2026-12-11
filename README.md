# cnpg-cluster

> **Archived (December 2026).** This chart is no longer maintained. The last
> release, `0.10.0`, stays available at `oci://ghcr.io/sharkops-io/charts/cnpg-cluster`.
> For new setups, write the CloudNativePG `Cluster`, `ObjectStore` and
> `ScheduledBackup` resources directly; the templates in this repository are a
> working starting point.

A Helm chart for one [CloudNativePG](https://cloudnative-pg.io) Postgres cluster
with continuous backups: WAL archiving and scheduled base backups to
S3-compatible storage through the Barman Cloud plugin, plus the small fixes
that keep those backups restorable on quiet databases.

It needs the CloudNativePG operator and its Barman Cloud plugin already
installed in the cluster.

## Install

```sh
helm install mydb oci://ghcr.io/sharkops-io/charts/cnpg-cluster --version 0.7.1 \
  --set backup.minio.endpoint=https://s3.example.com \
  --set backup.minio.bucket=pg-backups
```

With helmfile:

```yaml
repositories:
  - name: sharkops-io
    url: ghcr.io/sharkops-io/charts
    oci: true

releases:
  - name: mydb
    namespace: myapp
    chart: sharkops-io/cnpg-cluster
    version: 0.7.1
    values:
      - db-values.yaml
```

## What it creates

| Object | Purpose |
|---|---|
| `Cluster` | The Postgres cluster (`cluster.instances`, storage size and class, major version) |
| `ObjectStore` + `ScheduledBackup` | Barman Cloud WAL archive and a daily base backup (`backup.schedule`, CNPG's 6-field cron) |
| `barman-credentials` Secret, or an `ExternalSecret` | The S3 key pair; set `backup.minio.externalSecret.enabled` to pull it from a secret store instead of values |
| WAL-switch `CronJob` (+ Role, RoleBinding, ServiceAccount, ConfigMap) | Forces a WAL switch after each backup so it can be restored ([plugin-barman-cloud#652](https://github.com/cloudnative-pg/plugin-barman-cloud/issues/652)) |
| `NetworkPolicy` (opt-in) | Admits only the listed app pods to port 5432 |

## Key values

| Value | Default | Notes |
|---|---|---|
| `cluster.instances` | `2` | Postgres instances (primary + standbys) |
| `cluster.storage.size` / `.class` | `10Gi` / `longhorn-postgres-replica-storage-besteffort` | |
| `cluster.postgresql.major` | `18` | |
| `cluster.postgresql.archiveTimeout` | `30min` | CNPG's 5min default archives a full segment every five minutes on any active cluster |
| `cluster.postgresql.synchronous` | `{}` | Synchronous replication (Cluster `spec.postgresql.synchronous`). Empty is asynchronous; with 2 instances use `method: any`, `number: 1`, `dataDurability: preferred` (see `values.yaml`) |
| `cluster.resources` | `{}` | Postgres container requests/limits (Cluster `spec.resources`). Empty leaves the pods BestEffort; changing it rolls the instances |
| `backup.sidecarResources` | `{}` | Barman Cloud sidecar requests/limits (ObjectStore `spec.instanceSidecarConfiguration.resources`) |
| `backup.enabled` | `true` | `false` turns off WAL archiving, the scheduled backup and the WAL switch; the ObjectStore stays for `recovery` |
| `backup.serverName` | `""` | Folder under the bucket this cluster archives to; empty is the release name |
| `backup.schedule` | `0 2 0 * * *` | 6-field cron, seconds first |
| `backup.minio.endpoint` | `""` | S3-compatible endpoint URL. Set it for MinIO, RustFS, Ceph RGW, etc.; leave empty only for AWS S3 |
| `backup.minio.bucket` | `pg-backups` | |
| `backup.minio.externalSecret.enabled` / `.remoteKey` | `false` / `""` | Pull the S3 key pair from a secret store; `remoteKey` is required when enabled |
| `backup.retentionPolicy` | `7d` | |
| `recovery.enabled` / `.serverName` / `.targetTime` | `false` / `""` / `""` | Create the cluster from its backups (CNPG `bootstrap.recovery` through the plugin) instead of an empty database. See [Restoring](#restoring) |
| `walSwitch.schedule` | `0 1 * * *` | 5-field cron; keep it after `backup.schedule` if you change that |
| `networkPolicy.enabled` | `false` | `allowFromPods` lists the client pod selectors, same namespace only |

`values.yaml` explains the reasoning behind each default in its comments.

## Restoring

CNPG reads `recovery` only when it creates the Cluster, so a restore always
starts from no Cluster (and no PVCs) for that release.

**Disaster recovery, same release name**, so the app's Secret and Service
names don't change:

```yaml
recovery:
  enabled: true          # restores from the folder named after the release
backup:
  serverName: mydb-2     # a NEW folder for the restored cluster's own archive
```

The restored cluster cannot archive into the folder it restores from: the
Barman Cloud plugin refuses to archive into a folder that already holds WAL,
and the chart fails the render before that. Keep both settings after the
restore. Once `mydb-2` has a base backup older than `backup.retentionPolicy`,
delete the old folder from the bucket by hand: nothing prunes it any more.

**Restore test**, beside the live cluster:

```yaml
# a second release in ANOTHER namespace (the ObjectStore and credentials
# Secret have fixed names, so two releases in one namespace collide)
recovery:
  enabled: true
  serverName: mydb       # the release whose backups to test
backup:
  enabled: false         # archive nothing, schedule nothing
```

Check the data, then uninstall the release and delete its PVCs.
`recovery.targetTime` restores to a point in time instead of the latest WAL.

## Development

```sh
helm lint .
helm unittest --strict -f 'tests/*.yaml' .
```

CI runs both on every pull request through the shared
[sharkops-io/.github](https://github.com/sharkops-io/.github) workflows. A plain
`X.Y.Z` tag publishes that version to `oci://ghcr.io/sharkops-io/charts`.

## License

Apache License 2.0. See [LICENSE](LICENSE).
