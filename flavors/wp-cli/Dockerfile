ARG PHP_VERSION=8.2
ARG BUILD_ARCH="amd64"
FROM fbraz3/php-cli:$PHP_VERSION
USER root

ARG PHP_VERSION
ARG BUILD_ARCH
ENV DEBIAN_FRONTEND=noninteractive
ENV ENTRYPOINT_COMMAND="/usr/local/bin/wp --allow-root"

# Ensure php repo is up-to-date
RUN for i in $(seq 1 10); do \
      add-apt-repository -y ppa:ondrej/php && break || sleep 10; \
    done

RUN apt-get update && \
    apt-get install -y --no-install-recommends curl ca-certificates && \
    rm -rf /var/lib/apt/lists/* && \
    mkdir -p /opt/tools

# WP-CLI (pin v2.12.0 for PHP < 7.2 since WP-CLI v3.0+ requires PHP 7.2.24+)
RUN if dpkg --compare-versions "$PHP_VERSION" lt "7.2"; then \
      WP_CLI_URL="https://github.com/wp-cli/wp-cli/releases/download/v2.12.0/wp-cli-2.12.0.phar"; \
    else \
      WP_CLI_URL="https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar"; \
    fi && \
    curl --retry 5 --retry-delay 5 --retry-all-errors -fsSL -o /opt/tools/wp "$WP_CLI_URL" && \
    chmod +x /opt/tools/wp && \
    ln -s /opt/tools/wp /usr/local/bin/wp

USER php
ENTRYPOINT ["/docker-entrypoint.sh"]