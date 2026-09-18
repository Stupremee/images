# syntax=docker/dockerfile:1

FROM gotenberg/gotenberg:8.37.0@sha256:f29984bd1e226bf1b93ba90af06000afa8b315853e99d27b9aaa41b93f15c769

USER root

RUN apt-get update -qq \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y -qq --no-install-recommends \
        fonts-open-sans \
    && rm -rf /var/lib/apt/lists/* \
    && fc-match "Open Sans" | grep -q "OpenSans"

USER gotenberg

