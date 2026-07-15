# Protomaps Basemaps

Build a cartographic "basemap" PMTiles from OpenStreetMap + other datasources, plus MapLibre styles for displaying them in a browser.

To get started, check out some basic examples:

* [display markers on a map](https://maps.protomaps.com/examples/basic.html)
* [change the map theme and language](https://maps.protomaps.com/examples/theme_language.html)
* [sandwich data between map layers](https://maps.protomaps.com/examples/data_sandwich.html)

This repository is organized into parts:

* `app`: A single-page app, [https://maps.protomaps.com](https://maps.protomaps.com) for viewing and downloading basemap builds.
* `tiles/`: A [Planetiler](https://github.com/onthegomap/planetiler) build profile that generates `planet.pmtiles` from OpenStreetMap and Natural Earth in 2-3 hours on a modest computer.
* `styles/`: A TypeScript package that generates [MapLibre GL](http://github.com/maplibre) styles, in multiple color themes, that can be used via `npm` or exported as JSON.

Assets such as fonts and sprites are hosted and downloadable at the [basemaps-assets](https://github.com/protomaps/basemaps-assets) repository.

## Development

You will need [Java 21+](https://github.com/onthegomap/planetiler/blob/main/CONTRIBUTING.md) and [Maven](https://maven.apache.org/install.html) installed, which is available in most package managers.

Generate and inspect a basemap PMTiles of any named area:

1. Clone this repository.

```shell
git clone git@github.com:protomaps/basemaps.git
```
2. change to the `tiles` directory, download dependencies and compile the JAR:

```shell
cd basemaps/tiles
mvn clean package
```
3. Download and generate `monaco.pmtiles` in the current directory:

```shell
java -jar target/*-with-deps.jar --download --force --area=monaco
```

This fork defaults to a hiking/MTB-oriented `roads` tileset: only trail-like `path`, `track`, `footway`, `bridleway`, and `steps` linework is emitted, and `sac_scale` / `mtb:scale` tags are preserved when present. The original layer logic is still available by explicitly passing `--layer=<name>`.

4. Switch to the `app/` directory to run the map frontend:

```shell
cd app
nvm use
npm ci
npm run dev
```

The locally generated pmtiles can be fetched from http://localhost:5173/monaco.pmtiles

5. Linting to apply code formatting

```shell
mvn spotless:apply
```

## Docker Hub and VPS deployment

The Docker image runs the `tiles/` pipeline as a batch job. It generates a PMTiles
archive and then exits; it does not expose a web service or serve the generated
archive. Keep `/tiles/data` on persistent storage so that output files and downloaded
source extracts survive the container and can be reused on the next run.

### Build and test the image

Run these commands from the repository root:

```shell
export DOCKERHUB_USER="your-docker-hub-user"
export IMAGE="$DOCKERHUB_USER/basemaps"
export TAG="$(git rev-parse --short HEAD)"

docker build --pull --tag "$IMAGE:$TAG" ./tiles
docker run --rm "$IMAGE:$TAG" --version
```

The image uses Java 21 and contains only the built application and its runtime. The
`tiles/.dockerignore` file prevents local data, generated tiles, and Maven artifacts
from being sent to the Docker build context.

### Push to Docker Hub

Create the `basemaps` repository in your Docker Hub account first, then authenticate
and push an immutable revision tag. Optionally also update `latest`:

```shell
docker login
docker push "$IMAGE:$TAG"

docker tag "$IMAGE:$TAG" "$IMAGE:latest"
docker push "$IMAGE:latest"
```

Use a private Docker Hub repository if the image should not be public. The VPS must
run `docker login` before pulling a private image.

### Run on a VPS

Install [Docker Engine](https://docs.docker.com/engine/install/) on the VPS, then run
the pipeline in a detached container. Replace the image name and tag with the values
you pushed:

```shell
export IMAGE="your-docker-hub-user/basemaps"
export TAG="the-pushed-git-revision"

mkdir -p "$HOME/basemap-data"
docker pull "$IMAGE:$TAG"
docker run --detach \
  --name basemaps-monaco \
  --user "$(id -u):$(id -g)" \
  --memory=2g --cpus=2 \
  --env JAVA_TOOL_OPTIONS=-Xmx1g \
  --volume "$HOME/basemap-data:/tiles/data" \
  "$IMAGE:$TAG" \
  --download --force --area=monaco \
  --output=/tiles/data/monaco.pmtiles

docker logs --follow basemaps-monaco
```

After the process exits successfully, the result is
`$HOME/basemap-data/monaco.pmtiles`. Check the final status with
`docker inspect basemaps-monaco --format '{{.State.ExitCode}}'`; exit code `0` means
the build completed. Remove the stopped container with
`docker rm basemaps-monaco`. Do not configure an automatic restart policy for this
batch job, because a restart begins the generation command again.

To generate another Geofabrik area, change both `--area` and the output filename.
The default profile generates the hiking/MTB-oriented `roads` layer. Pass
`--layer=<name>` to select a different layer. The `--download` option downloads the
required OSM extract into the mounted data directory; omit it and use
`--osm-path=/tiles/data/sources/file.osm.pbf` when supplying your own extract.

### Minimum system resources

Resource use depends primarily on the size of the input `.osm.pbf`, so there is no
single minimum that applies to every area. A practical minimum for the Monaco smoke
test above is:

| Resource | Smallest practical VPS | How to size larger builds |
| --- | --- | --- |
| CPU | 2 vCPU | More cores reduce generation time; 2 is functional, not a performance target. |
| Memory | 2 GB total, with a 1 GB Java heap | Keep at least 0.5 times the input `.osm.pbf` size available as free RAM. Leave memory outside the Java heap for the OS, direct buffers, and memory-mapped files. |
| Disk | 10 GB local SSD | After accounting for the image, input, and final PMTiles file, keep at least 1 GB plus 5–10 times the input `.osm.pbf` size free for temporary data. Prefer SSD/NVMe rather than network-backed or magnetic storage. |
| Network | Outbound HTTPS | Required by `--download`; bandwidth and transfer time grow with the selected extract. |

The RAM and disk formulas come from the upstream
[Planetiler usage requirements](https://github.com/onthegomap/planetiler#usage).
Treat 2 GB RAM and 10 GB disk as a small-area starting point only, not enough for an
arbitrary country or planet build. For example, an 8 GB input implies at least 4 GB
of free RAM and roughly 41–81 GB of free working disk before allowing for the input,
container image, and final archive; an 8 GB RAM VPS with `JAVA_TOOL_OPTIONS=-Xmx4g`
is a safer starting configuration.

For a full-planet run, use a substantially larger machine. The existing
[`planet` Make target](tiles/Makefile) allocates a 24 GB Java heap and uses disk-backed
memory mapping, so the host needs more than 24 GB total RAM plus SSD space sized with
the formula above. Always set both the container limit (`--memory`) and a smaller JVM
heap (`JAVA_TOOL_OPTIONS=-Xmx...`); if they are equal, the operating system can kill
the process when off-heap and memory-mapped usage pushes the container over its limit.

## Licensing and Attribution Guidelines

Summary:

* All code is BSD-3
* Map design is CC0
* Tilesets are ODbL, attribute OSM
* We like shoutouts!
* Name your fork, commercial product or service something different

We kindly request that you attribute the Protomaps project if you use the basemap styles unmodified or with additions, but you are not required to do so. The visual design copyright of the maps is released under a [Creative Commons Zero (CC0) license](https://creativecommons.org/publicdomain/zero/1.0/) to eliminate ambiguity around derivative or combined works of map styling code, and to publish software, such as NPM packages, under the standard BSD-3 license.

The tilesets that power the Protomaps basemap are [Produced Works of the OpenStreetMap dataset](https://osmfoundation.org/wiki/Licence/Community_Guidelines/Produced_Work_-_Guideline) under the [Open Database License](https://www.openstreetmap.org/copyright). Web maps and native apps that use this Produced Work must visibly attribute © OpenStreetMap - for example, in the corner of the map display. If your map only uses the Map Styles with non-OpenStreetMap tilesets, this attribution is not required.

Example web map corner attribution:

```html
<a href="https://github.com/protomaps/basemaps">Protomaps</a> © <a href="https://openstreetmap.org">OpenStreetMap</a>
```

Tilesets also include data from [Natural Earth](https://www.naturalearthdata.com) and other sources, which does not require corner attribution. Other data sources your map uses may require additional attribution: See [LICENSE_DATA.md](/LICENSE_DATA.md).

Depending on map style, MIT-licensed icons may also be included from the [Tangram Icons repository](https://github.com/tangrams/icons/issues).

The software in this repository is made available under a [BSD 3-Clause License](/LICENSE.md), and includes license notices related to Protomaps LLC, Mapzen, and the Linux Foundation. You must retain these license notices in software source code derived from this repository.

If you distribute a modified “fork” of these basemap styles or tilesets, or provide a tiles API based on them, you must name your product or service something different from Protomaps. Free and unmodified redistributions of tiles and styles are permitted to use the name. No restrictions apply to the underlying technology `.pmtiles` which is an [open specification in the public domain.](https://github.com/protomaps/PMTiles#license)

These guidelines are subject to change with the addition of other open datasets. Any questions can be addressed to [support@protomaps.com](mailto:support@protomaps.com).
