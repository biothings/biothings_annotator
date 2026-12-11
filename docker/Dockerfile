FROM python:3.13 AS builder

ARG ANNOTATOR_REPO=https://github.com/biothings/biothings_annotator.git
ARG ANNOTATOR_BRANCH=main
ARG ANNOTATOR_COMMIT

WORKDIR /build/annotator
RUN if [ -n "${ANNOTATOR_COMMIT}" ]; then \
        git init --quiet . && \
        git remote add origin "${ANNOTATOR_REPO}" && \
        git fetch --no-tags --depth=1 origin "${ANNOTATOR_COMMIT}" && \
        git checkout --detach "${ANNOTATOR_COMMIT}" && \
        git submodule update --init --recursive; \
    else \
        git clone --branch "${ANNOTATOR_BRANCH}" --recursive "${ANNOTATOR_REPO}" .; \
    fi
RUN git rev-parse HEAD > /build/annotator/version.txt
RUN pip wheel --wheel-dir=/build/wheels /build/annotator

FROM caddy:2.11-builder AS caddy_builder
RUN xcaddy build

FROM python:3.13-slim
RUN apt update -q -y && apt install -y --no-install-recommends git supervisor curl telnet && rm -rf /var/lib/apt/lists/*
RUN useradd -m annotator && usermod -aG sudo annotator
USER annotator
WORKDIR /home/annotator/
RUN python -m venv /home/annotator/venv
COPY --from=builder --chown=annotator:annotator /build/wheels /home/annotator/wheels
RUN /home/annotator/venv/bin/pip install /home/annotator/wheels/*.whl && rm -rf /home/annotator/wheels

WORKDIR /webapp
COPY --from=builder --chown=annotator:annotator /build/annotator/biothings_annotator/webapp /webapp

WORKDIR /home/annotator/configuration
COPY --from=builder --chown=annotator:annotator /build/annotator/biothings_annotator/application/configuration/default.json /home/annotator/configuration
COPY --from=builder --chown=annotator:annotator /build/annotator/version.txt /home/annotator/configuration/version.txt

# Override with corrected configuration
COPY --from=builder --chown=annotator:annotator /build/annotator/docker/configuration/config.json /home/annotator/configuration/config.json

COPY --from=builder --chown=annotator:annotator /build/annotator/docker/configuration/supervisord.conf /etc/supervisor/supervisord.conf
COPY --from=builder --chown=annotator:annotator /build/annotator/docker/configuration/Caddyfile /etc/caddy/Caddyfile

COPY --from=caddy_builder --chown=annotator:annotator /usr/bin/caddy /usr/bin/caddy



STOPSIGNAL SIGINT
EXPOSE 9000

ENTRYPOINT ["supervisord"]
CMD ["-c", "/etc/supervisor/supervisord.conf"]
