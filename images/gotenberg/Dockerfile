# syntax=docker/dockerfile:1

FROM gotenberg/gotenberg:8.34.0@sha256:67097317623a503ba2a6a7e9ae8db6929a1f7e1bbd88077bacf2d325fbdab923

USER root

RUN apt-get update -qq \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y -qq --no-install-recommends \
        fonts-open-sans \
    && rm -rf /var/lib/apt/lists/* \
    && fc-match "Open Sans" | grep -q "OpenSans"

USER gotenberg

