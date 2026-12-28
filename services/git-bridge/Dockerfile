# --------------------------------------------------
# Overleaf Git Bridge (writelatex-git-bridge)
# --------------------------------------------------
# Build stage: compile the jar with Maven + JDK 21.
FROM maven:3.9.11-eclipse-temurin-21 AS build

WORKDIR /build

# Copy the POM first so dependency resolution is cached across builds.
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 \
    mvn -B -q dependency:go-offline -DskipTests || true

COPY src/main src/main
RUN --mount=type=cache,target=/root/.m2 \
    mvn -B -DskipTests package

# --------------------------------------------------
# envsubst stage: build the Go implementation, which supports the
# ${VAR:-default} syntax used by conf/envsubst_template.json. The gnu
# envsubst from gettext-base does not (it emits the literal text,
# producing invalid JSON at startup).
FROM golang:1.25-alpine AS envsubst_builder

WORKDIR /build

RUN go install github.com/a8m/envsubst/cmd/envsubst@v1.3.0

# --------------------------------------------------
# Runtime stage: minimal JRE 21.
FROM eclipse-temurin:21-jre

COPY --from=envsubst_builder /go/bin/envsubst /opt/envsubst
RUN chmod +x /opt/envsubst

# Non-root user owning the config dir (runtime.json is rendered into it
# at startup) and the git data volume.
RUN useradd --create-home --shell /usr/sbin/nologin gitbridge \
    && mkdir -p /conf /git-bridge-data \
    && chown gitbridge:gitbridge /conf /git-bridge-data

COPY --from=build --chown=gitbridge:gitbridge /build/target/writelatex-git-bridge-1.0-SNAPSHOT-jar-with-dependencies.jar /git-bridge.jar
COPY --chown=gitbridge:gitbridge start.sh /start.sh
COPY --chown=gitbridge:gitbridge conf/envsubst_template.json /envsubst_template.json

ENV GIT_BRIDGE_PORT=8000 \
    GIT_BRIDGE_ROOT_DIR=/git-bridge-data \
    ENABLE_PROFILE_AGENT=false

USER gitbridge

EXPOSE 8000

CMD ["/start.sh"]
