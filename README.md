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

## Guides

- **[User guide](docs/guide/user.md):** using it day to day.
- **[Admin guide](docs/guide/admin.md):** installing it, how people reach it, users, updates, backups, and
  [what to do when something's wrong](docs/guide/admin.md#when-somethings-wrong).

Both are in Workcell too, under Help, for the version you have.

## Install

Each [release](https://github.com/Leavii/workcell-releases/releases/latest) has a VM image: `.qcow2` for Proxmox, KVM
and libvirt, `.ova` for VMware and VirtualBox. Import it, start it, and open the address its console shows. It wants
4 CPUs and 8 GB of memory or more. The [admin guide](docs/guide/admin.md#install) has the steps, and those for a Debian
13 VM of your own.

## License

Free to use, not to resell or pass on: see [LICENSE](LICENSE). Other people's software in it is listed in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). What changed: the
[releases](https://github.com/Leavii/workcell-releases/releases).
