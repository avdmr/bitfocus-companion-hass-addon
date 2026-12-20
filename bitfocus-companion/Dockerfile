ARG BUILD_ARCH=aarch64

# Selecteer de juiste image op basis van de architectuur linux/arm64=aarch64_image linux/amd64=amd64_image
FROM ghcr.io/bitfocus/companion/companion:5.1.5-10077-stable-16804076de@sha256:48fccf81534e6aa6aa3517d1191348b5d17d3467b616b25fd8b9660f0abd5a12 AS aarch64_image
FROM ghcr.io/bitfocus/companion/companion:5.1.5-10077-stable-16804076de@sha256:e57b218b343244856372e04e3542f2a28e71cf3a09133ef73e6f549a501b1188 AS amd64_image

# De eigenlijke image die wordt gebruikt
FROM ${BUILD_ARCH}_image

USER root

# Kopieer het startup script
COPY run.sh /run_companion.sh
RUN chmod +x /run_companion.sh

# Verander het entrypoint
ENTRYPOINT ["/run_companion.sh"]
