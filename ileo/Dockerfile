FROM ghcr.io/home-assistant/base:3.24@sha256:5021aac8a4b7f2a1397e23a9749dfe9f736463ffa471df6b200216c68d530fe6

ARG BUILD_VERSION
ARG BUILD_ARCH

LABEL \
  io.hass.name="ILEO" \
  io.hass.description="Sync ILEO water readings with Home Assistant Energy statistics" \
  io.hass.version="${BUILD_VERSION}" \
  io.hass.type="app" \
  io.hass.arch="${BUILD_ARCH}"

RUN apk add --no-cache python3 py3-aiohttp

WORKDIR /app

COPY app /app/app
COPY run.sh /run.sh
RUN chmod a+x /run.sh

CMD ["/run.sh"]
