## Maven

```shell
mvn clean package -DskipTests
```

```shell
java -jar target/*-with-deps.jar --download --force --area=monaco
```

By default this build profile emits the `roads` layer in hiking/MTB-only mode, preserving `sac_scale` and `mtb:scale` on trail features when those OSM tags are present. In this mode, `--download` only needs the OSM extract; Natural Earth, water/land polygons, landcover, qrank, and font encoding downloads are skipped. Other layer handlers remain in the codebase and can still be run explicitly with `--layer=<name>`.

## Docker

```
docker build -t protomaps/basemaps .
```

```
docker run -v ./data:/tiles/data --rm -it protomaps/basemaps --output=data/monaco.pmtiles --area=monaco
```
