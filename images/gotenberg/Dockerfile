# syntax=docker/dockerfile:1

FROM gotenberg/gotenberg:8.36.0@sha256:87c16b9f364279d321bc9772d31fa58aa6abe036423c270698bd636c3a8e9466

USER root

RUN apt-get update -qq \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y -qq --no-install-recommends \
        fonts-open-sans \
    && rm -rf /var/lib/apt/lists/* \
    && fc-match "Open Sans" | grep -q "OpenSans"

USER gotenberg

