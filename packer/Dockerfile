# Single build container for OSL Packer image builds, by hand and in the CI of
# cloud-images, on x86_64, aarch64 and ppc64le.
FROM almalinux:9
LABEL MAINTAINER="OSU Open Source Lab <dockerhub@osuosl.org>"

# The openstack client OSL's clouds run, from the same repo osl-openstack uses
COPY osuosl-openstack.repo /etc/yum.repos.d/osuosl-openstack.repo

# xorriso, squashfs-tools, fakeroot and grub2 remaster the FreeBSD and ArchPOWER
# install ISOs; aarch64 needs the UEFI firmware and ppc64le the grub modules
RUN dnf install -y epel-release dnf-plugins-core && \
    dnf upgrade -y && \
    dnf install -y --allowerasing cpio curl fakeroot gcc gcc-c++ git gnupg2 grub2-tools grub2-tools-extra make \
        openssh-clients osuosl-openstack-cli python3-pyyaml qemu-img qemu-kvm squashfs-tools tzdata \
        unzip util-linux wget xorriso && \
    if [ "$(uname -m)" = "aarch64" ]; then dnf install -y edk2-aarch64; fi && \
    if [ "$(uname -m)" = "ppc64le" ]; then dnf install -y grub2-ppc64le-modules; fi && \
    dnf config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo && \
    dnf install -y packer-1.16.3 && \
    ln -sf /usr/bin/packer /usr/local/bin/packer && \
    ln -s /usr/libexec/qemu-kvm /usr/local/bin/qemu-kvm

# berks vendors the cookbooks the builds converge; Cinc Workstation, which also
# brings cinc-auditor for the boot tests, is only built for x86_64
RUN if [ "$(uname -m)" = "x86_64" ]; then \
        curl -fsSL https://omnitruck.cinc.sh/install.sh | bash -s -- -P cinc-workstation -v 26 && \
        ln -s /opt/cinc-workstation/bin/berks /opt/cinc-workstation/bin/cinc-auditor /usr/local/bin/; \
    else \
        curl -fsSL https://omnitruck.cinc.sh/install.sh | bash && \
        /opt/cinc/embedded/bin/gem install -N berkshelf && \
        ln -s /opt/cinc/embedded/bin/berks /usr/local/bin/berks; \
    fi && \
    dnf remove -y gcc gcc-c++ make && \
    dnf clean all

# Fail the build on any architecture where a tool does not run
RUN openstack --version && packer version && berks --version && qemu-kvm --version
