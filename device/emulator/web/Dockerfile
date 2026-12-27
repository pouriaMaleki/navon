# Public web server image. Serves:
#   /       -> homepage (Astro marketing landing)
#   /app/   -> companion-web (Vite SPA, OSM-tiled planner)
#   /api/   -> hsl-proxy (Digitransit HSL routing proxy, separate container)
#
# The browser emulator (device/emulator/web) is dev-only and is NOT built or
# served here. Run it locally with `cargo xtask emu` or
# `cd device/emulator/web && npm run dev`.
#
# The compose service is still named `emulator-web` so the home-infra inventory
# (which tracks `esp32-map-emulator-web-1`) and the edge routing to
# 10.10.0.2:4173 keep working without any upstream changes.

# ------ Stage 1: build the companion web app under /app/. ------
FROM node:26-bookworm-slim AS companion-builder

ARG APP_VERSION=0.0.0
ARG GIT_HASH=unknown
ARG GIT_TIME=

WORKDIR /app

COPY companion-apps/web/package.json companion-apps/web/package-lock.json ./
RUN npm ci

COPY companion-apps/web/index.html ./
COPY companion-apps/web/tsconfig.json ./
COPY companion-apps/web/vite.config.ts ./
COPY companion-apps/web/biome.json ./
COPY companion-apps/web/src ./src

RUN VITE_APP_VERSION=${APP_VERSION} \
    VITE_APP_GIT_HASH=${GIT_HASH} \
    VITE_APP_GIT_TIME=${GIT_TIME} \
    npx vite build

# ------ Stage 2: build the homepage (Astro static site with React islands). ------
FROM node:26-bookworm-slim AS homepage-builder

WORKDIR /app

COPY homepage/package.json homepage/package-lock.json ./
RUN npm ci

COPY homepage/astro.config.mjs ./
COPY homepage/tsconfig.json ./
COPY homepage/biome.json ./
COPY homepage/public ./public
COPY homepage/src ./src

RUN npm run build

# ------ Stage 3: nginx serving both apps from one document root. ------
FROM cgr.dev/chainguard/nginx:latest AS runtime

# Static busybox for the container healthcheck. Chainguard's nginx image is
# distroless (no shell, no wget), so the compose healthcheck calls the busybox
# wget applet directly (see compose.yaml).
COPY --from=busybox:1.38 /bin/busybox /usr/local/bin/busybox

COPY device/emulator/web/nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=homepage-builder /app/dist/ /usr/share/nginx/html/
COPY --from=companion-builder /app/dist/ /usr/share/nginx/html/app/

EXPOSE 4173
