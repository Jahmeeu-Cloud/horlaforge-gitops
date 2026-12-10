FROM nginxinc/nginx-unprivileged:1.31.7-alpine3.24

LABEL org.opencontainers.image.title="HorlaForge Sample Application"
LABEL org.opencontainers.image.description="Sample application for HorlaForge container CI"
LABEL org.opencontainers.image.vendor="CloudWithHorla"

COPY --chown=101:101 index.html /usr/share/nginx/html/index.html

EXPOSE 8080

USER 101:101
