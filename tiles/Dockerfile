# syntax=docker/dockerfile:1

# Stage 1: build the self-contained application JAR.
FROM maven:3-eclipse-temurin-21-alpine AS build
WORKDIR /tiles

# Download dependencies in a separate layer so source-only changes rebuild quickly.
COPY pom.xml ./
RUN mvn --batch-mode --no-transfer-progress dependency:go-offline

# Tests and formatting checks run as part of the Maven build.
COPY eclipse-formatter.xml ./
COPY src ./src
RUN mvn --batch-mode --no-transfer-progress clean verify \
  && cp target/*-with-deps.jar /tmp/protomaps-basemap.jar

# Stage 2: keep Maven, source code, and build artifacts out of the runtime image.
FROM eclipse-temurin:21-jre-alpine
WORKDIR /tiles

COPY --from=build /tmp/protomaps-basemap.jar /tiles/protomaps-basemap.jar

# Passing no arguments is safe and prints usage; pipeline arguments are appended
# directly to this entrypoint by `docker run`.
ENTRYPOINT ["java", "-jar", "/tiles/protomaps-basemap.jar"]
CMD ["--help"]
