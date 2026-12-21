# syntax=docker/dockerfile:1

FROM dhi.io/alpine-base:3.24-dev@sha256:365f091b7e35dbbb30e9c4c4c88a19994ad1d35a6235442053bb765aa343d5a7 AS build
# 3.24-dev

RUN apk --no-cache add \
    libcap \
    unbound \
    && test -s /usr/share/dnssec-root/trusted-key.key

FROM dhi.io/alpine-base:3.24@sha256:d52e3f5c2588747569a9bc35eb90db50d06c72277f424a904ed7445e4ecacb7b
# 3.24

COPY --from=build /usr/lib/ /usr/lib/
COPY --from=build /usr/sbin/unbound* /usr/sbin/
COPY --from=build /usr/share/dnssec-root/ /usr/share/dnssec-root/
COPY --from=build /usr/share/unbound/ /usr/share/unbound/
COPY --chown=65532:65532 --from=build /etc/unbound/ /etc/unbound/

USER 0
RUN --mount=from=build,source=/usr/sbin/setcap,target=/usr/sbin/setcap \
    setcap CAP_NET_BIND_SERVICE=+ep /usr/sbin/unbound

EXPOSE 53/udp 53/tcp

USER nonroot
ENTRYPOINT ["/usr/sbin/unbound"]
CMD ["-c", "/etc/unbound/unbound.conf", "-d", "-v"]
