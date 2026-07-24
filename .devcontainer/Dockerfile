FROM mcr.microsoft.com/devcontainers/base:3.0.3-ubuntu24.04

ADD https://bucket.vpce-002716e23dd1396bb-wnlhx791.s3.us-west-2.vpce.amazonaws.com/hpoc-usw-file-hosting/Cisco-Secure-Access-Root-CA.crt \
/usr/local/share/ca-certificates/cisco-secure-access.crt

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
    && update-ca-certificates \
    && apt-get autoremove -y \
    && apt-get clean -y \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*