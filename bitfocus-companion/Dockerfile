ARG BUILD_ARCH=aarch64

# Selecteer de juiste image op basis van de architectuur linux/arm64=aarch64_image linux/amd64=amd64_image
FROM ghcr.io/bitfocus/companion/companion:5.1.4-10065-stable-6b1f1ee943@sha256:ed59b3f7c4cd6ad88e9f4f1c0630733b40d53e4b393fb8f9b796aec1edde29a4 AS aarch64_image
FROM ghcr.io/bitfocus/companion/companion:5.1.4-10065-stable-6b1f1ee943@sha256:5161b91a0941c9347dd18ec8f4d0d1fe7f921fb8c5cfea6c4f70cff23e4ef61a AS amd64_image

# De eigenlijke image die wordt gebruikt
FROM ${BUILD_ARCH}_image

USER root

# Kopieer het startup script
COPY run.sh /run_companion.sh
RUN chmod +x /run_companion.sh

# Verander het entrypoint
ENTRYPOINT ["/run_companion.sh"]
