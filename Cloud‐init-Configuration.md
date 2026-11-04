
`#cloud-config`
`package_update: true`
`packages:`
  `- curl`
  `- ca-certificates`

`write_files:`
  `- path: /etc/vps/bootstrap.env`
    `owner: root:root`
    `permissions: '0600'`
    `content: |`
      `VPS_USER="pink"`
      `VPS_USER_SHELL="/bin/bash"`
      `VPS_HOSTNAME=""`
      `VPS_HOSTNAME_PREFIX="deployeddigital"`
      `VPS_ROLE="dev"`

      `SSH_ID="mahakoala"`
      `SSH_GH_USER=""`
      `SSH_AUTHORIZED_KEYS=""`
      `ENABLE_PASSWORDLESS_SUDO="1"`

      `INSTALL_BREW="0"`
      `INSTALL_BREW_PACKAGES="0"`
      `BREW_PACKAGES=""`
      `INSTALL_NODE_LTS="0"`
      `INSTALL_DOCKER="0"`

      `SSH_PORT="22"`
      `ALLOW_PASSWORD_AUTH="no"`
      `PERMIT_ROOT_LOGIN="prohibit-password"`
      `LIMIT_SSH_TO_ADMIN_USER="1"`

      `ENABLE_UFW="1"`
      `PUBLIC_SSH_ALLOWED="1"`
      `ALLOW_HTTP_HTTPS="0"`
      `ENABLE_FAIL2BAN="1"`
      `ENABLE_UNATTENDED="1"`

      `INSTALL_TAILSCALE="1"`
      `TAILSCALE_AUTHKEY=""`
      `TAILSCALE_TAGS=""`
      `TAILSCALE_SSH="1"`
      `TAILSCALE_EXTRA_ARGS="--accept-routes"`

  `- path: /usr/local/sbin/hetzner-firstboot.sh`
    `owner: root:root`
    `permissions: '0700'`
    `content: |`
      `#!/usr/bin/env bash`
      `set -Eeuo pipefail`

      `# Create swap for the 1 GB VPS`
      `if [ ! -f /swapfile ]; then`
        `fallocate -l 1G /swapfile`
        `chmod 600 /swapfile`
        `mkswap /swapfile`
      `fi`
      `swapon --show=NAME | grep -qx /swapfile || swapon /swapfile`
      `grep -q '^/swapfile ' /etc/fstab ||`
        `echo '/swapfile none swap sw 0 0' >> /etc/fstab`

      `# Pinned repository revision`
      `BASE="https://raw.githubusercontent.com/MahaKoala/VPSsetup/5132d54cab926f3b9898634c61ebc9bd6fa69a22"`

      `for script in vps-bootstrap.sh vps-harden.sh; do`
        `curl -fsSL "$BASE/$script" -o "/usr/local/sbin/$script"`
        `chmod 700 "/usr/local/sbin/$script"`
      `done`

      `# Remove obsolete SSH Protocol directive`
      `sed -i '/echo "Protocol 2"/d' /usr/local/sbin/vps-harden.sh`

      `/usr/local/sbin/vps-bootstrap.sh`
      `/usr/local/sbin/vps-harden.sh`

`runcmd:`
  `- [bash, /usr/local/sbin/hetzner-firstboot.sh]`
