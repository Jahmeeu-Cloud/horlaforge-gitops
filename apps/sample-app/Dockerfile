FROM nginx/nginx-unprivileged:1.31-alpine3.24

USER root
RUN apk upgrade --no-cache busybox busybox-binsh
USER 101:101

LABEL org.opencontainers.image.title="HorlaForge Sample Application"
LABEL org.opencontainers.image.description="Sample application for HorlaForge container CI"
LABEL org.opencontainers.image.vendor="CloudWithHorla"

COPY --chown=101:101 index.html /usr/share/nginx/html/index.html

EXPOSE 8080

USER 101:101
