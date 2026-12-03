FROM quay.io/centos/centos:stream9

ENV container=docker

RUN dnf -y install \
    systemd \
    python3 \
    python3-libselinux \
    procps-ng \
    && dnf clean all \
    && rm -rf /var/cache/dnf

STOPSIGNAL SIGRTMIN+3

CMD ["/usr/lib/systemd/systemd"]
