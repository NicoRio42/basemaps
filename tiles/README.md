## Maven

```shell
mvn clean package -DskipTests
```

```shell
java -jar target/*-with-deps.jar --download --force --area=monaco
```

By default this build profile emits the `roads` layer in hiking/MTB-only mode, preserving `sac_scale` and `mtb:scale` on trail features when those OSM tags are present. In this mode, `--download` only needs the OSM extract; Natural Earth, water/land polygons, landcover, qrank, and font encoding downloads are skipped. Other layer handlers remain in the codebase and can still be run explicitly with `--layer=<name>`.

## Docker

From the repository root, build the pipeline image:

```shell
docker build --tag basemaps:local ./tiles
```

Run a small build and persist both downloaded sources and the generated archive in
`tiles/data`:

```shell
mkdir -p tiles/data
docker run --rm \
  --user "$(id -u):$(id -g)" \
  --memory=2g --cpus=2 \
  --env JAVA_TOOL_OPTIONS=-Xmx1g \
  --volume "$PWD/tiles/data:/tiles/data" \
  basemaps:local \
  --download --force --area=monaco \
  --output=/tiles/data/monaco.pmtiles
```

See the root [README](../README.md#docker-hub-and-vps-deployment) for Docker Hub,
detached VPS deployment, and input-dependent resource sizing.
