# Trailr Helm chart

Requires Helm 3, Kubernetes with Traefik, and the published Trailr images.

## Published chart

Each release tag `vX.Y.Z` publishes the chart as an OCI artifact at
`oci://ghcr.io/leonardjouve/charts/trailr`, version `X.Y.Z`.

```powershell
helm install trailr -n trailr oci://ghcr.io/leonardjouve/charts/trailr --version X.Y.Z
```


## Install

Create a namespace

```powershell
kubectl create namespace trailr
```

Create the Neo4j Secret before installing. Its name is `neo4j-auth`; the username must be `neo4j`.

```powershell
kubectl create secret generic neo4j-auth -n trailr --from-literal=username=neo4j --from-literal=password=change-me
```

Install the helm chart

```powershell
helm install trailr -n trailr oci://ghcr.io/leonardjouve/charts/trailr --version X.Y.Z
```

## Bootstrap Neo4j

The preprocessing workflow publishes `trails.zip` on each GitHub release. To initialize a fresh Neo4j volume from it, enable the bootstrap init containers:

```powershell
helm install trailr -n trailr oci://ghcr.io/leonardjouve/charts/trailr --version X.Y.Z --set neo4jBootstrap.enabled=true
```

The chart downloads `trails.zip` from the GitHub release matching its `appVersion` (`releases/download/vX.Y.Z/trails.zip`). It extracts the wanderwege, veloland, wanderland, mtbland and skitouren node and relationship CSV files, and runs `neo4j-admin database import full` before Neo4j starts. It records successful completion on the Neo4j data volume, so replacement pods do not repeat the import.

Override the source with `neo4jBootstrap.url`. To verify the download, set `neo4jBootstrap.sha256` to the release asset digest; both GitHub's `sha256:<digest>` format and a bare hexadecimal digest are accepted. The importer limits Neo4j's off-heap memory to `neo4jBootstrap.maxOffHeapMemory`, which defaults to `1G`.

This chart's bootstrap expects a `trails.zip` that contains all five networks' CSVs, so tag a release with the updated `Preprocess` workflow before installing or upgrading the chart. The import runs once per data volume: to pick up a newly added network in an existing deployment, delete the PVC (and with it the old database) so the statefulset re-bootstraps.

Bootstrap refuses to overwrite an existing database. When replacing an existing disposable database, first stop Neo4j and delete its PVC:

```powershell
kubectl scale statefulset trailr-neo4j -n trailr --replicas=0
kubectl delete pvc data-trailr-neo4j-0 -n trailr
helm upgrade trailr -n trailr oci://ghcr.io/leonardjouve/charts/trailr --version X.Y.Z --set neo4jBootstrap.enabled=true
kubectl scale statefulset trailr-neo4j -n trailr --replicas=1
```

Deleting the PVC permanently deletes the current Neo4j database. To inspect bootstrap failures, use:

```powershell
kubectl logs -n trailr trailr-neo4j-0 -c download-import
kubectl logs -n trailr trailr-neo4j-0 -c import-database
```

## Trail tiles

The API serves vector tiles at `/tiles/{z}/{x}/{y}.pbf` and needs a tiles
directory at startup. A `download-tiles` init container fetches
`trails-tiles.zip` from the GitHub release into a pod-local volume, moves the
extracted `{z}/{x}/{y}.pbf` tree to the volume root, and the API container
serves it read-only via `TILES_DIR=/tiles`, so tiles are loaded at runtime and
each pod re-downloads and unpacks the archive when it starts. The volume
survives container restarts within the same pod (e.g. a node reboot), so the
init container skips the download when a complete extraction is already
present and wipes the volume first otherwise. Newer tiles come with a newer
chart version.

The default source is `trails-tiles.zip` of the GitHub release matching the
chart `appVersion` (`releases/download/vX.Y.Z/trails-tiles.zip`), so a
published chart always
serves the tiles of its own release. Override it with `tilesBootstrap.url`. To
verify the download, set `tilesBootstrap.sha256` to the asset digest; both
GitHub's `sha256:<digest>` format and a bare hexadecimal digest are accepted.
Deploy this chart revision before any release whose image
requires `TILES_DIR`; pods started with an older chart crash-loop because the
API demands the variable.
