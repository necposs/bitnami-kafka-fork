# Copyright Broadcom, Inc. All Rights Reserved.
# SPDX-License-Identifier: APACHE-2.0

FROM debian:sid-slim

ARG TARGETARCH

ENV HOME="/" \
    OS_ARCH="${TARGETARCH:-amd64}" \
    OS_FLAVOUR="debian-12" \
    OS_NAME="linux"

COPY prebuildfs /
SHELL ["/bin/bash", "-o", "errexit", "-o", "nounset", "-o", "pipefail", "-c"]
# Install required system packages and dependencies
RUN install_packages ca-certificates curl procps zlib1g

RUN install_packages openjdk-17-jre-headless

ENV APP_VERSION="4.3.2" \
    BITNAMI_APP_NAME="kafka"
# The tarball is downloaded and verified in advance by the Makefile
COPY kafka_2.13-${APP_VERSION}.tgz /tmp/
RUN mkdir -p /opt/bitnami/kafka/ ; \
    tar -zxf /tmp/kafka_2.13-${APP_VERSION}.tgz -C /opt/bitnami/kafka --strip-components=1 --no-same-owner ; \
    rm -f /tmp/kafka_2.13-${APP_VERSION}.tgz

RUN apt-get update && apt-get upgrade -y && \
    apt-get clean && rm -rf /var/lib/apt/lists /var/cache/apt/archives
RUN chmod g+rwX /opt/bitnami
RUN find / -perm /6000 -type f -exec chmod a-s {} \; || true
RUN ln -s /opt/bitnami/scripts/kafka/entrypoint.sh /entrypoint.sh
RUN ln -s /opt/bitnami/scripts/kafka/run.sh /run.sh

COPY rootfs /
RUN /opt/bitnami/scripts/java/postunpack.sh
RUN /opt/bitnami/scripts/kafka/postunpack.sh
ENV PATH="/opt/bitnami/kafka/bin:$PATH"

# Remove unused packages to reduce vulnerabilities
#RUN dpkg -r apt libapt-pkg6.0 curl libcurl4 mount gpgv gpgv1 gpgv2 sysv-rc libldap-2.5-0
#RUN dpkg -r --force-remove-essential --force-depends perl perl-base perl-modules-5.36 libperl5.36
#RUN dpkg -r --force-remove-essential --force-depends login passwd libpam-modules libpam-modules-bin libpam-runtime libpam0g
#RUN dpkg -r --force-remove-essential --force-depends tar sysvinit-utils util-linux-extra

EXPOSE 9092

USER 1001
ENTRYPOINT [ "/opt/bitnami/scripts/kafka/entrypoint.sh" ]
CMD [ "/opt/bitnami/scripts/kafka/run.sh" ]
