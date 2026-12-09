# ptbdynamic PHP base image (ptbdynamic/build-workflow, php-base/Dockerfile;
# ptbdynamic/platform ADR 0014). The "php" stage of the tenant-repo
# template's Dockerfile (ptbdynamic/platform templates/tenant-repo/), built
# once a day instead of in every tenant build: installing the PHP extensions
# took 61 s of a new tenant's 1:43 build (demo-two, 8 Dec 2026).
#
# FrankenPHP with bcmath, intl, opcache, pcntl, pdo_pgsql, redis and zip;
# Debian's security fixes applied when it is built; headers and compilers
# purged (they carry most of the CVEs); Composer at /usr/bin/composer.
#
# Published as registry.tail7d447d.ts.net/platform/php-base:<php>-frankenphp<version> (moving,
# rebuilt daily) and the same tag with -<YYYYMMDD> (fixed), signed with
# cosign by .github/workflows/php-base.yml. Base images pinned by digest:
# bump the tag and the digest together.

ARG FRANKENPHP_IMAGE=dunglas/frankenphp:1.14.1-php8.4.28-trixie@sha256:0cc79768c49b8e9a7696cdc7acce50357bb9f8b97bf75bdeedebf9b740b2a39a
ARG COMPOSER_IMAGE=composer:2.11.3@sha256:5b2137f112f939a92788ceb5e55f54859d9dbf467a44037cf7760bdda949f365

FROM ${COMPOSER_IMAGE} AS composer

FROM ${FRANKENPHP_IMAGE}
RUN install-php-extensions bcmath intl opcache pcntl pdo_pgsql redis-6.2.0 zip
RUN set -eux; \
    apt-get update; \
    apt-get upgrade -y --no-install-recommends; \
    dev=$(dpkg-query -W -f '${db:Status-Abbrev} ${binary:Package}\n' | awk '$1 == "ii" {print $2}' \
        | grep -E -- '-dev(:[a-z0-9]+)?$|^(gcc|g\+\+|cpp|make|autoconf|pkgconf|pkg-config|re2c|bison|libtool)(-[0-9]+)?(:[a-z0-9]+)?$' || true); \
    if [ -n "$dev" ]; then apt-get purge -y --auto-remove $dev; fi; \
    rm -rf /var/lib/apt/lists/*; \
    php -r 'foreach (["bcmath", "intl", "Zend OPcache", "pcntl", "pdo_pgsql", "redis", "zip"] as $e) { if (!extension_loaded($e)) { fwrite(STDERR, "missing PHP extension $e\n"); exit(1); } }'; \
    frankenphp version
COPY --from=composer /usr/bin/composer /usr/bin/composer
LABEL org.opencontainers.image.source=https://github.com/ptbdynamic/build-workflow \
      org.opencontainers.image.description="ptbdynamic PHP base image: FrankenPHP and the extensions the tenant-repo template needs"
