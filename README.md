# Workcell

Your AI coding agents' workstation, in a browser: Claude Code first, with Codex and Antigravity alongside.

Workcell runs on a Linux VM and gives you, from any browser:

- a folder tree of your projects, with chats at any level, like `cd` + `claude` on your own machine
- each agent's real terminal (xterm.js + tmux), so sessions keep running when you close the tab, or the
  same chat as messages, tool cards and approval buttons (handy on a phone)
- every chat's history in one searchable place, whichever agent it was with
- a live, clickable view of your workspace's Chrome (the one the agents drive with Playwright)
- several users, each in their own container with their own network level and limits
- its own sign-in (passkeys, password + authenticator app, or your OpenID Connect provider)

Free to use, not to resell or pass on: see [LICENSE](LICENSE). Other people's software in it is listed in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). What changed: the [releases](https://github.com/Leavii/workcell-releases/releases).

## Install

Workcell is a VM appliance. Each [release](https://github.com/Leavii/workcell-releases/releases/latest) has a VM image (Debian 13 with Workcell and its workspace image
installed; 40 GB disk, sparse) in two forms: `workcell-VERSION-amd64.qcow2` for Proxmox, KVM and libvirt, and
`workcell-VERSION-amd64.ova` for VMware (ESXi 6.7 or later, Workstation, Fusion) and VirtualBox.

1. Import it (Proxmox: `qm disk import` as a VM's disk; VMware and VirtualBox: import or deploy the OVA). It
   wants 4 CPUs and 8 GB of memory or more and one network card on a network with DHCP; the OVA comes set up
   that way. Optionally add a blank second disk for workspaces.
2. Boot it. The first boot takes a minute; then the VM's console shows the address to open
   (`https://<its IP>`) and a one-time setup code.
3. Open the address, accept the certificate warning (the appliance makes its own certificate until you give
   it a name), and create the first admin with the setup code. Chrome doesn't allow passkeys with that
   certificate: use a password and an authenticator app for now.
4. The setup wizard does the rest: the machine's IP (DHCP or any static address), the address people use (on
   its own with a Let's Encrypt certificate, or behind your reverse proxy) and the agents' sign-ins. Users and
   single sign-on are added later, under Users and Settings.

Whoever can see the VM's console can set it up, so set it up before anyone else can. There is no default
password and no SSH login. For automated deploys, the release's `cloud-init.yaml` sets it up on first boot instead
(an SSH user, the address, HTTPS). On a fresh Debian 13 (amd64) VM, as root, the installer does the same:

```sh
curl -fsSLO https://github.com/Leavii/workcell-releases/releases/latest/download/install.sh
bash install.sh --origin https://workcell.example.com
```

It installs Node 24 and rootless Podman, builds the workspace image (Debian, Chrome, the display, tmux;
each user's chats run in their own container), sets up the storage pool (an LVM volume group on a blank
second disk if there is exactly one, else in a file on the OS disk that can move to a disk later), creates
`/etc/workcell/workcell.env` and starts Workcell. Then open the URL and create the first admin with the code
from `sudo cat /var/lib/workcell/state/setup-token`. Re-run it to upgrade.

Releases are signed. Each file has a `.sha256` and a `.sha256.sig` (Ed25519, the release key); `install.sh`
checks them before it installs a download, and you can check the image yourself:

```sh
cat >release.pub <<'EOF'
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAWcskSswXPlm+VGIfGc96/bTBXjI95O7zxm0G8exCcHc=
-----END PUBLIC KEY-----
EOF
f=workcell-VERSION-amd64.qcow2
openssl pkeyutl -verify -rawin -pubin -inkey release.pub -in "$f.sha256" -sigfile "$f.sha256.sig" && sha256sum -c "$f.sha256"
```

Sign-in is Workcell's own (passkeys, or a password with an authenticator app), optionally through an OpenID
Connect provider; a reverse proxy that does SSO and passes the email (`AUTH_MODE=proxy`) is the advanced
option. See `/opt/workcell/current/deploy/workcell.env.example`.

Behind a reverse proxy, Workcell speaks plain HTTP on port 3000 and the proxy does HTTPS (with WebSockets).
With nothing in front, Let's Encrypt gives a certificate for the address's host name (ports 80 and 443
reachable from the internet), or Workcell makes its own (an IP address or a private name; browsers warn until
it is trusted, and Chrome allows passkeys only with a trusted certificate). Either way Workcell serves HTTPS on
443, renews the certificate while running, and port 80 only redirects to https. Change it under Settings,
Address (or `install.sh --origin URL --https acme|self-signed|off`). After moving off the first address, that
address still works with a password, in case the name doesn't yet; the console shows both. Behind a proxy
there is no such way back yet: check the proxy before you switch.

## Backups

Admins download an encrypted backup of the state (accounts and their sign-ins, settings, chat history) under
Settings, and restore one there or from the setup wizard. On the machine, the same with the workspaces'
files and agents' sign-ins:

```sh
sudo bash install.sh --backup /root/workcell.wcbackup --homes   # asks for a passphrase
sudo bash install.sh --restore /root/workcell.wcbackup          # installs or upgrades, then restores
```

A restore replaces what Workcell has (kept for 7 days in `/var/lib/workcell/state/restore-previous`) and ends every
session and invite. A user disabled or a passkey removed since the backup is back, so look those over afterwards.
Without the passphrase a backup can't be restored.

## Updates

Settings shows the version running and the newest release; Update runs the installer for it on the machine
(Workcell restarts near the end; the installer's log is under Logs, "Last update"). If the new version doesn't come
up and answer, Workcell goes back by itself to the version and state it had, also after a power cut halfway, and
Settings says why. Users' files are never touched. An update needs free disk space for a copy of the state (the
installer says how much); the copy is root's only and goes once the update is final. On the machine,
`sudo bash /opt/workcell/current/deploy/install.sh` does the same.
