# syntax=docker/dockerfile:1

FROM gotenberg/gotenberg:8.35.0@sha256:a16a14e1f18a71405624bc028e90d4ef50ea774c352b303639c10bf7b141f760

USER root

RUN apt-get update -qq \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y -qq --no-install-recommends \
        fonts-open-sans \
    && rm -rf /var/lib/apt/lists/* \
    && fc-match "Open Sans" | grep -q "OpenSans"

USER gotenberg

