# Nginx with the native ACME module (ngx_http_acme_module), which the official
# non-slim nginx image ships prebuilt. nginx.conf loads it with load_module.
FROM nginx:1.31.11@sha256:b7045cf4e8f06ed868be035be6769cf74868104a44c0f137edb65385c9ebbae1 AS nginx-acme

LABEL org.opencontainers.image.authors="it@tenstorrent.com"
LABEL maintainer="Tenstorrent IT <it@tenstorrent.com>"
LABEL description="Nginx with native ACME module support for Academic Program Dashboard"

# Install required runtime dependencies
RUN apt-get update && apt-get install --yes --no-install-recommends --no-install-suggests \
        libssl-dev \
        ca-certificates \
        curl \
 && rm -rf /var/lib/apt/lists/*

# Copy main nginx configuration
COPY nginx.conf /etc/nginx/nginx.conf

# Copy custom nginx configuration template
COPY nginx.conf.template /etc/nginx/templates/default.conf.template

# Copy entrypoint script for multi-hostname support
COPY docker-entrypoint.sh /usr/local/bin/docker-entrypoint-custom.sh
RUN chmod +x /usr/local/bin/docker-entrypoint-custom.sh

# Copy default landing page (served as fallback when mounted directory is empty)
COPY html-default/ /usr/share/nginx/html-default/

# Create nginx user with UID 10000 to match host filesystem permissions
# Fix ownership of directories nginx needs to write to
RUN groupmod -g 10000 nginx && \
    usermod -u 10000 nginx && \
    chown -R nginx:nginx /var/log/nginx /var/cache/nginx /var/run

# Expose HTTP and HTTPS ports
EXPOSE 80/tcp 443/tcp

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost/ || exit 1

# Use custom entrypoint for multi-hostname support
ENTRYPOINT ["/usr/local/bin/docker-entrypoint-custom.sh"]

# Start Nginx in the foreground
CMD ["nginx", "-g", "daemon off;"]
