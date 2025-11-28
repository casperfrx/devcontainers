FROM mcr.microsoft.com/devcontainers/dotnet:10.0-noble

ARG DEBIAN_FRONTEND=noninteractive

# https://docs.docker.com/reference/dockerfile/#run---mounttypecache
RUN rm -f /etc/apt/apt.conf.d/docker-clean \
; touch /etc/apt/apt.conf.d/keep-cache; cp -fa /etc/apt/apt.conf.d/keep-cache /etc/apt/apt.conf.d/.keep-cache.bak \
&& echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    --mount=type=tmpfs,target=/tmp \
    apt update && apt-get install -y --no-install-recommends \
    gpg-agent software-properties-common ca-certificates \
    bc gawk zlib1g-dev openssl \
&& apt-get install --no-install-recommends -y \
    htop neovim less curl wget ripgrep netbase tzdata libxml2 \
    iputils-ping screen dos2unix gdebi gnupg2 \
&&  curl  --proto '=https' --tlsv1.3 -fsSL https://pkgs.tailscale.com/stable/ubuntu/noble.noarmor.gpg | sudo tee /usr/share/keyrings/tailscale-archive-keyring.gpg >/dev/null \
&&  curl  --proto '=https' --tlsv1.3 -fsSL https://pkgs.tailscale.com/stable/ubuntu/noble.tailscale-keyring.list | sudo tee /etc/apt/sources.list.d/tailscale.list \
&&  apt-get update && apt-get install --no-install-recommends -y tailscale \
&&  rm -rf /var/lib/apt/{lists,log}

RUN cat /etc/apt/apt.conf.d/.keep-cache.bak > /etc/apt/apt.conf.d/keep-cache \
&&  rm -rf /var/lib/apt/cache
