# postgres — restoring a backup

Base backups run nightly at 03:30 and WAL is archived continuously, both to
Swiss Backup, both kept 30 days. This is how to restore them into a throwaway
cluster next to the live one, either as a rehearsal or to pull data back out.

A restore always brings back the whole cluster, every app's database at once.

Last rehearsed 2026-12-29: backup under 2 minutes, restore about 85 seconds.
All 15 databases dumped cleanly. The rwbyadv3 and rwbyadv3_preprod tables were
compared with live by content hash and matched, apart from the unlogged
`river_leader`.

```sh
export KUBECONFIG=$(git rev-parse --show-toplevel)/talos/out/kubeconfig
```

Spell out `clusters.postgresql.cnpg.io`. Plain `cluster` can resolve to the
MySQL operator's CRD, which answers "not found".

## 1. Take a fresh backup (optional)

Skip this to restore from the last nightly.

```sh
kubectl create -f - <<'EOF'
apiVersion: postgresql.cnpg.io/v1
kind: Backup
metadata:
  name: postgres-manual
  namespace: postgres
spec:
  cluster:
    name: postgres
  method: plugin
  target: prefer-standby
  pluginConfiguration:
    name: barman-cloud.cloudnative-pg.io
    parameters:
      barmanObjectName: postgres-backup
EOF
kubectl -n postgres get backups.postgresql.cnpg.io postgres-manual -o json \
    | jq '.status | {phase, endWal}'
```

Wait for `completed`, then for the archive to reach `endWal`. The backup cannot
be restored without that segment:

```sh
kubectl -n postgres exec postgres-1 -c postgres -- \
    psql -XAtc 'select last_archived_wal from pg_stat_archiver'
```

`postgres-1` is the primary today; `kubectl -n postgres get
clusters.postgresql.cnpg.io postgres` says which one is now.

## 2. Restore into a throwaway cluster

**Do not add a `spec.plugins` block.** The live cluster has one with
`isWALArchiver: true`; copied here, it would point this cluster's WAL at the
live archive. The store is only read, through `externalClusters`.

`imageName` and `shared_preload_libraries` have to match `cluster.yaml`.
`longhorn-ci` is the one class that reclaims its volume on delete, and it keeps
the restore off the NVMe that etcd and the live databases use.

```sh
kubectl create -f - <<'EOF'
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: restore-test
  namespace: postgres
spec:
  instances: 1
  imageName: ghcr.io/tensorchord/cloudnative-vectorchord:18.6-1.1.1
  postgresql:
    shared_preload_libraries:
    - vchord.so
    parameters:
      max_connections: "200"
  bootstrap:
    recovery:
      source: live
  externalClusters:
  - name: live
    plugin:
      name: barman-cloud.cloudnative-pg.io
      parameters:
        barmanObjectName: postgres-backup
        serverName: postgres
  storage:
    size: 20Gi
    storageClass: longhorn-ci
  affinity:
    nodeSelector:
      node-role.kubernetes.io/control-plane: ""
  resources:
    requests:
      cpu: 250m
      memory: 1Gi
    limits:
      memory: 2Gi
EOF
kubectl -n postgres get clusters.postgresql.cnpg.io restore-test -w
```

It restarts once on the way to `Cluster in healthy state`, and a startup probe
failure in the events before that is normal.

This recovers to the latest archived WAL. To stop earlier, for example just
before a bad `DELETE`, set a target under `recovery`. **Not rehearsed yet:**

```yaml
    recovery:
      source: live
      recoveryTarget:
        targetTime: "2026-12-29T11:00:00Z"
```

## 3. Check it

Dumping to `/dev/null` reads every row of every table:

```sh
for d in $(kubectl -n postgres exec restore-test-1 -c postgres -- psql -XAtc \
    'select datname from pg_database where datallowconn and not datistemplate'); do
  kubectl -n postgres exec restore-test-1 -c postgres -- \
      pg_dump -d "$d" -f /dev/null && echo "$d ok"
done
```

Unlogged tables come back empty, because Postgres does not write them to WAL.
Today those are River's `river_leader` and `river_client*`, and substrate's
`worker_outbox_*`.

## 4. Clean up

```sh
kubectl -n postgres delete clusters.postgresql.cnpg.io restore-test
kubectl -n postgres get pods,pvc | grep restore-test    # expect nothing
```

Check the name before pressing enter: the live cluster is `postgres`, in the
same namespace.

## Not covered

- Point-in-time recovery, as above.
- Starting an app against a restored copy.
- Rebuilding after losing the Kubernetes cluster. The rehearsal used the
  operator, plugin and S3 credentials already running. A rebuild needs those
  back first, which means the SOPS PGP key from outside the cluster.
