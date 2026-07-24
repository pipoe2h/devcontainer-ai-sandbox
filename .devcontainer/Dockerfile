ARG VARIANT="resolute"
FROM buildpack-deps:${VARIANT}-curl

ARG VARIANT

# Set locale so Unicode characters render correctly in locale-aware tools (e.g. tmux).
ENV LANG=C.UTF-8
ENV DEBIAN_FRONTEND=noninteractive

# Delete the 'ubuntu' user if it exists to avoid conflicts creating the non-root user
RUN if [ "$VARIANT" = "noble" ] || [ "$VARIANT" = "resolute" ]; then \
    if id "ubuntu" &>/dev/null; then \
        echo "Deleting user 'ubuntu'  for $VARIANT" && userdel -f -r ubuntu || echo "Failed to delete ubuntu user for $VARIANT"; \
    else \
         echo "User 'ubuntu' does not exist for $VARIANT"; \
    fi; \
    fi

ADD https://bucket.vpce-002716e23dd1396bb-wnlhx791.s3.us-west-2.vpce.amazonaws.com/hpoc-usw-file-hosting/Cisco-Secure-Access-Root-CA.crt \
/usr/local/share/ca-certificates/cisco-secure-access.crt

ENV DEBIAN_FRONTEND=noninteractive
ENV NODE_EXTRA_CA_CERTS=/usr/local/share/ca-certificates/cisco-secure-access.crt

RUN apt-get update \
    && chmod 644 /usr/local/share/ca-certificates/cisco-secure-access.crt \
    && update-ca-certificates \
    && apt-get autoremove -y \
    && apt-get clean -y \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*