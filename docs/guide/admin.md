# Workcell admin guide

For whoever installs Workcell and keeps it running. How to use it day to day is in the [user guide](user.md). In Workcell, both are under **Help…** in the menu under your name.

On a bad day, go straight to [When something's wrong](#when-somethings-wrong) or [Backup and restore](#backup-and-restore).

## Install

Workcell runs on a virtual machine of its own (amd64). Give it:

- 4 CPUs and 8 GB of memory or more
- a 40 GB disk
- if you can, a second, blank disk for people's files, 16 GB or more. Count on 1.5 GB for each person before they save anything. Without a second disk they go on the first, with room for a few people; you can [move them later](#disk-full)
- one network card

### The VM image

Each [release](https://github.com/Leavii/workcell-releases/releases/latest) has two: `.qcow2` for Proxmox, KVM and libvirt, `.ova` for VMware and VirtualBox.

1. Import it. On VMware or VirtualBox, import the OVA. On Proxmox:
   1. Click **Create VM** and give it a name. Under **OS**, choose **Do not use any media**. Under **Disks**, click the bin next to `scsi0`, so that it says **No Disks**. Set **Cores** to 4 under **CPU** and **Memory (MiB)** to 8192 under **Memory**, or more, and choose your network under **Network**. Leave the rest as it is and click **Finish**. Don't start the VM yet.
   2. Open the Proxmox host's shell as root. Download the `.qcow2` with `curl -fLO <its address>`, then run `qm disk import <VM ID> workcell-VERSION-amd64.qcow2 <storage>`. The VM ID is the number in front of the VM's name; the storage is one that holds VM disks, like `local-lvm`.
   3. Under the VM's **Hardware**, select **Unused Disk 0**, click **Edit**, then **Add**. It's now **Hard Disk (scsi0)**.
   4. Under the VM's **Options**, select **Boot Order** and click **Edit**. Tick `scsi0`, drag it to the top by the handle at its left, and click **OK**. Otherwise the VM starts from the network.
2. Add the second, blank disk, before the first start. On Proxmox: under **Hardware**, click **Add**, then **Hard Disk**, choose the **Storage** and the **Disk size**, and click **Add**.
3. Start it and open the VM's console. After a minute or two it shows the address to open and a setup code, like `7K3QM-X9TDB`. Until then it can say that Workcell is inactive: just wait. A code works for 7 days; restart the VM for a new one. No address? There's no DHCP on that network: choose **1) Network** and set one.
4. Open the address. The browser warns about the certificate, because Workcell made it itself: go on.
5. Enter the setup code (small letters are fine, and you can leave out the dash), your email and your name, then choose how you sign in. Chrome doesn't allow passkeys with this certificate: use a password and an authenticator app for now, and add a passkey once Workcell has a real one.
6. Your workspace is made, which takes up to a minute the first time. Then **Set up Workcell** asks for the network and address, and offers to sign in to the agents. One that is still installing gets its **Sign in** button as soon as it's there. You don't have to wait: click **Finish** and sign in later, under **Settings**, **Agents**.
7. Before people save passwords and keys under Systems, set up [a backup that has those too](#backup-and-restore), and keep [a copy of the vault key](#the-vault-key) somewhere else.

Whoever sees the console can set Workcell up, and later can get a root shell there. Set it up right away, and guard access to the console. There is no default password, and nobody can sign in over SSH until you add a key to `/root/.ssh/authorized_keys`, in the console's root shell.

### On Debian 13

On a new Debian 13 VM, as root:

```sh
apt-get install -y curl
curl -fsSLO https://github.com/Leavii/workcell-releases/releases/latest/download/install.sh
bash install.sh --origin https://workcell.example.com
```

That is for a reverse proxy in front. With nothing in front, add `--https acme` or `--https self-signed`: see [How people reach it](#how-people-reach-it). It takes about ten minutes, most of it making the image that workspaces run from.

A single blank second disk is used on its own. If there are several, name one: `--data-disk /dev/sdb`.

Then open the address and make the first admin, as above. The setup code is in a file:

```sh
sudo cat /var/lib/workcell/state/setup-token
```

A Debian install has no Workcell console: you have your own way in, over SSH.

### Check a download

`install.sh` checks what it downloads. To check an image yourself, put it in a folder with its `.sha256` and `.sha256.sig` files and run:

```sh
cat >release.pub <<'KEY'
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAUsM5k/dr9OAnRS8udnCVEI8XCoRWwiOTqT8HcbTmAs8=
-----END PUBLIC KEY-----
KEY
f=workcell-VERSION-amd64.qcow2
openssl pkeyutl -verify -rawin -pubin -inkey release.pub -in "$f.sha256" -sigfile "$f.sha256.sig" && sha256sum -c "$f.sha256"
```

It should say `Signature Verified Successfully`, then `OK`.

The key changed with 0.16.0, the one release signed with both: for that one, use its `.sha256.sig.next` in place of `.sha256.sig`.

## How people reach it

Set it in the setup wizard, or later under **Settings, Network**. There are three ways:

| Way                                         | What it needs                                                      | Passkeys      |
| ------------------------------------------- | ------------------------------------------------------------------ | ------------- |
| At its IP, with its own certificate         | Nothing. Browsers warn about the certificate                       | Not in Chrome |
| At a name, with a Let's Encrypt certificate | A public name that points here, and port 80 open from the internet | Yes           |
| Behind my reverse proxy                     | A proxy that does HTTPS for the name                               | Yes           |

Let's Encrypt only needs port 80, now and at every renewal. All it shows is a redirect to HTTPS. Open port 443 as well if people come from the internet.

Workcell renews its certificates by itself. **Settings, Health and monitoring** shows until when yours runs and, if getting a new one fails, why. It tries again every hour.

**Before you change the address:** passkeys belong to the name they were made at, and don't work at another. Set a password and authenticator app first (**Account…**), and have everyone else do the same.

If the new address doesn't work, see [Can't reach the page](#cant-reach-the-page).

### Behind a reverse proxy

The proxy does HTTPS and forwards to `http://<Workcell's IP>:3000`. It must pass WebSockets on, keep the visitor's address in `X-Forwarded-For`, and allow big uploads. For nginx:

```nginx
location / {
    proxy_pass http://192.0.2.20:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    client_max_body_size 2g;
    proxy_request_buffering off;
}
```

Get the proxy ready first, then change the address in Workcell. Enter the proxy's own IP under **Proxy's IP** too. Without it, everyone counts as one visitor: one person's wrong passwords can lock the others out, and the audit log shows the proxy's address for everyone.

The proxy reaches port 3000 without HTTPS, so let nothing but the proxy reach that port.

## Sign-in

There are no open sign-ups: an admin makes every account.

- **Passkey:** the easiest and safest. Needs an address with a certificate the browser trusts.
- **Password with an authenticator app:** works everywhere. The two always go together.
- **OpenID provider** (Authentik, Entra ID, Google and others): set it under **Settings, Sign-in**. The page shows the redirect address to give the provider. The provider only opens accounts that you made here: someone just invited is matched by email the first time, everyone else links it themselves under **Account…**. The provider has to say the email is verified (`email_verified`). Authentik says it isn't unless you give it an email scope mapping that does.

Someone who guesses wrong five times has to wait a minute, then longer each time, up to an hour. A browser that signed in before is counted apart, so a stranger's guessing doesn't lock you out of yours.

Changes that matter (users, sign-in, the address, backups) ask you to prove it's you if you signed in more than ten minutes ago.

### The proxy's own single sign-on

If your reverse proxy already signs people in, Workcell can take its word for who they are. Then Workcell has no sign-in of its own, and **anyone who can fake the proxy can be anyone**. Use an OpenID provider instead if you can.

In `/etc/workcell/workcell.env`, set these, then `sudo systemctl restart workcell`:

```sh
AUTH_MODE=proxy
PROXY_SECRET=<a long random text, 32 characters or more>
TRUSTED_PROXY=<the proxy's IP>/32
ALLOWED_EMAILS=<your email>
```

On every request, the proxy must send `X-Workcell-Secret` with that secret and `X-Authentik-Email` with the person's email, and must replace either one if the visitor sent it. Everyone in `ALLOWED_EMAILS` gets an account, the first as admin. After that, manage people under **Settings, Users** as usual.

## Users and teams

All of it is under **Settings, Users** and **Settings, Teams**. **Disable** and **Reset sign-in…** are under a person's **Edit…**.

- **Invite:** enter their email and name, and send them the link that is copied. It works once, for 7 days. Lost or expired: **Copy link** beside their name makes a new one, and the old one stops working.
- **Disable:** they are signed out, can't sign in, and their workspace stops. Nothing is deleted, and **Enable** undoes it.
- **Reset sign-in…:** for a lost phone or a forgotten password. Their passkeys, password and provider link go, they are signed out everywhere, and you get a new link to send. Their files and chats stay.
- **Remove:** deletes their files, chats, history and vault **for good**. Only a [backup with the workspaces' files](#backup-and-restore) has them after that. If they might come back, disable them.

You can't remove yourself or reset your own sign-in there, and there is always at least one admin. **Have two admins.** Then one can let the other back in.

**Teams** decide who can share chats with whom: only people on the same team can. Nothing else is shared.

## Workspaces

Every user has a workspace: a container of their own with their files, agents and browser. What a new user gets is under **Settings, New workspaces**; change one person's under **Settings, Users**, **Edit…**.

**Network**, from most to least:

- **Full:** anything, including the machine Workcell runs on.
- **Internet and LAN, not this machine**
- **Internet only:** the default. Private addresses are blocked.

**Disk, CPU cores and memory** are ceilings, not reservations: together they can add up to more than the machine has. New users get 25 GB, 2 cores and 4 GB. Before someone has saved anything, their agents already take about 1.2 GB, which counts toward their limit. The system their workspace runs on (Debian, Chrome, the tools) is on the machine once, about 1 GB for everyone, and counts toward nobody's. The first admin has the full network and no limits.

## Updates

**Settings, Updates** shows the version you have and whether a newer one is out. **Check again** looks right now. Below are the ten newest versions with their dates; **What changed** opens a version's notes. **Update to** the new version does the rest, and the page shows how far it is. Workcell is away for about a minute, open chats carry on afterwards, and nobody's files are touched. If the new version changes the system that workspaces run on, they restart too: chats resume, but what was running in them stops, so pick a quiet moment. [Make a backup](#backup-and-restore) first anyway.

**Update automatically** does it without you:

- **Off:** the default. New versions wait until an admin updates.
- **Live:** Workcell looks every 15 minutes and installs a new version right away, whoever is working. If one is out already, it asks first, then starts.
- **An hour of the day,** in your time zone. A new version is installed in that hour. Pick a quiet one.

It never installs a version that went back once: that waits for you, or for the next version. If an update stopped before it changed anything (no internet or a full disk, for example), it's tried again the next day, or with **Live** after 15 minutes, then more and more rarely, down to once a day. Automatic updates are in the **Audit log** too. They don't make a backup for you, so make one now and then.

**A bad update goes back by itself.** Before the switch, Workcell copies its accounts, settings and history. If the new version doesn't come up and answer within 3 minutes, the old version and that copy are put back. It does the same after a power cut halfway. **Settings, Updates** then says what went wrong, and the whole log is under **Logs…**, **Last update**.

It needs free disk space for that copy, and up to 8 GB more while a new workspace image is made. The new image takes about 1 GB once it's there, and the old one goes when nobody's workspace runs on it any more. If there isn't enough, it says so and changes nothing.

### It says the signature isn't the release key's

Workcell only installs what is signed with Workcell's own key, or with its spare, kept for when that one is lost or stolen. The key changed with 0.16.0. A Workcell from before it can update to 0.16.0, but not straight to a later release: it still has the old key. Get the new installer and run it on the machine, as root:

```sh
curl -fsSLO https://github.com/Leavii/workcell-releases/releases/latest/download/install.sh
bash install.sh
```

It updates as **Update** does and keeps all data. On 0.16.0 or later, don't work around this message: the download isn't Workcell's.

### If it doesn't go back

1. Wait five minutes, then reload the page.
2. Restart the VM. An update that was cut off is undone at the start.
3. Still nothing: get a [root shell](#a-root-shell) and look at why.

```sh
systemctl status workcell
journalctl -u workcell -n 50
```

4. Install again. This takes the newest release and keeps all data:

```sh
sudo bash /opt/workcell/current/deploy/install.sh
```

5. If that fails too, [restore a backup onto a new machine](#restore-onto-a-new-machine).

### From the command line

The same command updates a working Workcell:

```sh
sudo bash /opt/workcell/current/deploy/install.sh
```

So does every other run of `install.sh`, a restore or a change of address too, except `--backup`, `--reset-sign-in` and `--open-vault`. `--version v1.2.3` picks a version. Without it you get the newest release, or keep the version you have if that is newer. Older versions than the one you have aren't supported: restore a backup made with the old version instead.

### Debian and Node.js

On the VM image, Debian's own updates install by themselves, early in the morning, and so do those of Node.js, which runs Workcell. On your own Debian, both are up to you: `sudo apt-get update`, then `sudo apt-get upgrade`.

When Node.js was updated, Workcell restarts by itself to use the new one, on your own Debian too. It's away for a few seconds; chats and workspaces keep running. The VM itself never restarts by itself: do that now and then, so a new kernel takes effect. That does stop everyone's agents.

## Backup and restore

There are two kinds. Both are one encrypted file, and **without its passphrase it can't be opened by anyone**. Keep the passphrase somewhere that isn't Workcell.

|                                       | From **Settings, Backup and restore** | On the machine, with `--homes` |
| ------------------------------------- | ------------------------------------- | ------------------------------ |
| Accounts and how people sign in       | Yes                                   | Yes                            |
| Settings, teams, tasks                | Yes                                   | Yes                            |
| Chat history                          | Yes                                   | Yes                            |
| People's files                        | **No**                                | Yes                            |
| The agents' sign-ins                  | **No**                                | Yes                            |
| The vaults (Systems) and their key    | **No**                                | Yes                            |
| The address, HTTPS and `workcell.env` | No                                    | No                             |

### Make one

In the browser: **Settings, Backup and restore**, enter a passphrase of at least 12 characters twice, **Download backup**.

On the machine, with everything in it ([a root shell](#a-root-shell) on the VM image):

```sh
sudo bash /opt/workcell/current/deploy/install.sh --backup /root/workcell.wcbackup --homes
```

It asks for a passphrase. People can keep working. The file is about as big as everyone's files together, so check that it fits. If the disk fills up, or you stop it, no backup is made and the unfinished file is removed.

Then **copy it to another machine**: a backup on the same disk is lost with it. For example:

```sh
scp /root/workcell.wcbackup you@192.0.2.30:
```

Snapshots of the whole VM are a good second net. They hold everything, unencrypted.

### The vault key

What people save under Systems (passwords, keys) is in a vault for each person, and one file on the machine opens them all: `/etc/workcell/vault.key`. Workcell makes it when it's installed. **Without it nobody can open the vaults**, not even you, and there is no other way in.

- **These have it:** a backup made with `--homes`, and a copy or snapshot of the whole VM.
- **These don't:** a backup from **Settings, Backup and restore**, one made on the machine without `--homes`, and a copy of only the disk with people's files.

Keep a copy off the machine as well. If the file is ever deleted or damaged, you put that one file back, instead of restoring everything. The key stays the same, so one copy is enough until you make a new key, install a new Workcell or restore a backup from another one.

**To save it**, copy it to another machine:

```sh
sudo scp /etc/workcell/vault.key you@192.0.2.30:workcell-vault.key
```

Then keep it where you keep the passphrase of your backups, and treat it as one: with it and a copy of the disk, someone can read everything in the vaults. It is one line of 64 letters and digits, so a password manager can hold it. It isn't a backup by itself: the vaults are in the backup with `--homes`.

**To put it back**, on the machine:

```sh
sudo scp you@192.0.2.30:workcell-vault.key /etc/workcell/vault.key
sudo chown root:root /etc/workcell/vault.key
sudo chmod 400 /etc/workcell/vault.key
```

Then **Restart** each person's workspace, under **Settings, Users**, **Edit…**.

If the key is missing or damaged, a backup with `--homes` stops and says so, because the vaults in it couldn't be opened. Is the key gone for good? Then back up everything else with `--without-vaults`:

```sh
sudo bash /opt/workcell/current/deploy/install.sh --backup /root/workcell.wcbackup --homes --without-vaults
```

### Restore

A restore **replaces** all that the backup has. Everyone is signed out, and invites end.

In the browser: **Settings, Backup and restore**, **Restore a backup…**. This is for backups made in the browser, up to 2 GB.

On the machine, for either kind:

```sh
sudo bash /opt/workcell/current/deploy/install.sh --restore /root/workcell.wcbackup
```

With `--homes` in the backup it takes longer: everyone's files are unpacked, and their workspaces are made again.

The backup is read and checked first. If the passphrase is wrong or the file is damaged, nothing is replaced and Workcell keeps running.

The vaults and their key come back too. If the machine had another key, the restore keeps that one and says so: see [A vault that needs the old key](#a-vault-that-needs-the-old-key).

If the backup doesn't have the key (one made with `--without-vaults`, or before 0.14.5 while the key was missing or damaged), the restore says so and leaves the vaults and the key on this machine as they are. The machine needs a good key of its own then. Without one the restore stops before it changes anything: put the key back or make a new one first, as under [The vault key is missing](#the-vault-key-is-missing).

Sign in as you did when the backup was made. Workcell then asks you to **look over the users**: anyone you disabled or removed since, and any passkey taken away, is back. Fix that first.

Someone who isn't in the backup has no account any more, but their files stay: see [Workspaces a restore left behind](#workspaces-a-restore-left-behind).

What was replaced is kept for 7 days in `/var/lib/workcell/state/restore-previous`.

### A vault that needs the old key

A backup from another Workcell, or from before you made a new vault key, has another key than the machine it's restored on. The restore puts the backup's key in place, because the vaults in the backup need it. The key that was there is kept beside it, with the date and time (UTC) in its name, like `/etc/workcell/vault.key.20270115T093000Z`.

A vault on this machine that isn't in the backup still needs that old key. The restore lists those, each with its workspace and its owner:

```text
  wc-k3v9q0x7ab  kim@example.com
```

Nothing in them is lost, but they stay closed. To get one back:

1. The backup replaced the accounts too. If the owner isn't under **Settings, Users** any more, invite them again, and let them sign in once so that they get a workspace. They shouldn't save anything under Systems yet.
2. On the machine, with the workspace and the owner from the list, and the name of the old key:

```sh
sudo bash /opt/workcell/current/deploy/install.sh --open-vault wc-k3v9q0x7ab --old-key /etc/workcell/vault.key.20270115T093000Z --for kim@example.com
```

This locks that vault with today's key and gives it to that person. Their workspace restarts, and everything they saved is under Systems again. A vault that already has something in it is never replaced.

Do this for each vault on the list. Then delete the old key, or keep it as safe as the one in use. Don't put it back in the place of `vault.key`: that closes the vaults that came with the backup.

If the restore stopped halfway, run it again. If you'd rather keep what was on the machine, put the old key back with the command that the restore showed, and restart the VM. Vaults that were already restored by then came with the backup's key and stay closed.

### Workspaces a restore left behind

A restore replaces the accounts with the backup's. Someone who joined after the backup was made has no account any more, but their files and their vault stay on the machine. A restore on the machine lists those workspaces, each with its owner:

```text
  wc-k3v9q0x7ab  kim@example.com
```

After a restore in the browser, the list is in **Logs…**, in Workcell's own log. Nothing is deleted by itself: such a workspace keeps running and taking up disk space until you remove it.

**To give someone their files back**, invite them again and let them sign in once, so that they get a new workspace. Then, on the machine, look up its name:

```sh
sudo ls -lt /home/workcell
```

The newest folder that starts with `wc-` is theirs. Copy the files from the old workspace (the first name) to the new one (the second):

```sh
cd /
sudo sh -c 'tar -C /home/workcell/wc-k3v9q0x7ab -c Projects | runuser -u wc-p8d2m4c6zt -- tar -C /home/workcell/wc-p8d2m4c6zt -x'
```

Their folders are in the tree again. A file that's in both is replaced by the old one. For what they saved under Systems, see [A vault that needs the old key](#a-vault-that-needs-the-old-key): the same command moves a vault to a new account. If the restore didn't name an old key, use the one in place: `--old-key /etc/workcell/vault.key`.

**To keep a copy only**, put everything of theirs in one file:

```sh
sudo tar -C /home/workcell -czf /root/kim.tar.gz wc-k3v9q0x7ab
```

**To remove the workspace for good**, with its files and its vault:

```sh
sudo /opt/workcell/current/deploy/workcell-helper remove wc-k3v9q0x7ab
```

It answers `ok`. This can't be undone, so check the name twice: it removes the workspace of someone who still has an account just the same.

### Restore onto a new machine

1. [Install](#install) Workcell on the new VM, of the same version as the backup or newer. For a backup with `--homes`, give it a second disk with 1.5 GB for each person, plus room for all their files twice: they are unpacked first, then put in place.
2. Put the backup on it. From the new machine: `scp you@192.0.2.30:workcell.wcbackup /root/`.
3. Run the restore on the machine, as above. On a VM image you can also make the first admin with the setup code and choose **Restore a backup…** in the setup wizard, if the backup was made in the browser.
4. Set the address, which isn't in the backup: **Settings, Network**, or `--origin` and `--https` on the installer. With the same name as before, passkeys work again as soon as the name points to the new machine. Until then, sign in with a password.

Everyone's files and agents are back if it was a backup with `--homes`. If not, everyone starts with an empty workspace and signs in to their agents again.

Try this once before you need it.

## Watching it

- **Settings, Health and monitoring** shows what's wrong, if anything: the database, the helper that manages workspaces, [the firewall](#the-firewall-is-a-problem) between them and your network, disks with less than 5% free (the system's too, if it's on one of its own), workspaces that didn't start, a certificate that isn't renewing.
- **The last hour,** on the same page: the machine's CPU, its memory, and how much of the time something waited for the disk. Point at a line to read it at that moment. If Workcell feels slow, one of them is usually high. **What's using it now** says who or what: each person's workspace, the vaults and Workcell itself. It's measured every 15 seconds, and starts over when Workcell restarts. For longer than an hour, use a monitoring system.
- **For your monitoring system:** under **Monitoring tools** on that page, choose **Turn on**. Copy the token then: it isn't shown again. Have your system ask for:

```sh
curl -H "Authorization: Bearer <token>" https://workcell.example.com/api/health
```

It answers `200` when all is well, and `503` with a list of `problems` when not. That token can read this and nothing else.

- **Logs…** in the menu has Workcell's own log, each workspace's, the last update's, and the **Audit log**: who signed in, who changed what, when and from where. It is kept for a year. It never has passwords or keys in it.
- On the machine: `journalctl -u workcell`.

## When something's wrong

### A root shell

Most of this section needs one.

- **VM image:** on the VM's console, choose **4) Shell (root)**. `exit` goes back.
- **Your own Debian:** sign in as you always do, and use `sudo`.

### Can't reach the page

1. Is the VM running, and does its console show an address under **Open:**? Try that one.
2. If it says Workcell isn't running, see [Workcell won't start](#workcell-wont-start).
3. If you changed the address and the new one doesn't work, go back to the machine's own:
   - **VM image:** on the console, choose **2) Reset web address**.
   - **Your own Debian:**

     ```sh
     sudo bash /opt/workcell/current/deploy/install.sh --origin https://<its IP> --https self-signed
     ```

   Open the address it shows and sign in **with your password**. Passkeys and the OpenID provider belong to the old address.

### Locked out

- **Too many wrong passwords:** wait. It's an hour at most.
- **The code from the app is always wrong:** the clock of your phone or of the VM is off. Codes go by the time.
- **Lost your phone or passkey:** another admin uses **Reset sign-in…** under **Settings, Users**, your **Edit…**, and sends you the link.
- **You're the only admin:** on the machine, as root:

```sh
sudo bash /opt/workcell/current/deploy/install.sh --reset-sign-in you@example.com
```

It takes away your passkeys and password, signs you out everywhere, and shows a link to set up new ones. Workcell restarts. Your files and chats stay.

- **Your provider is down, and you only sign in with it:** the same command.

### Workcell won't start

```sh
systemctl status workcell
journalctl -u workcell -n 50
```

- **It names a setting:** something in `/etc/workcell/workcell.env` is wrong. Fix it, then `sudo systemctl restart workcell`.
- **`EADDRINUSE`:** something else has the port. `sudo ss -ltnp` shows what.
- **It says that credentials failed (`status=243/CREDENTIALS`):** [the state key is missing](#the-state-key-is-missing).
- **It can't read the state key:** the key is damaged. [Put the old one back](#the-state-key-is-missing).
- **It started after an update:** see [If it doesn't go back](#if-it-doesnt-go-back).
- **Nothing helps:** run the installer again, `sudo bash /opt/workcell/current/deploy/install.sh`. It repairs the installation and keeps all data.

### The firewall is a problem

**Settings, Health and monitoring** says `Problems: firewall` when the rules that enforce everyone's **Network** setting aren't loaded: people without LAN access can then reach your network.

They are nftables rules, in two tables of their own, `workcell` and `workcell-ws`. You can have your own firewall beside them, `nftables.conf` or `ufw`. Loading or stopping `nftables` removes everyone's rules, Workcell's too, but Workcell puts its own back within a second. So this shows only when that keeps failing. See why:

```sh
journalctl -u workcell-firewall -n 20
```

- **`bad LAN_NETS entry`:** `LAN_NETS` in `/etc/workcell/workcell.env` has a typing error. Correct it: the rules are back a few seconds later.
- **Anything else:** `sudo systemctl restart workcell-workspaces workcell-firewall`, or restart the VM.

### Disk full

`df -h` shows which one:

- **`/home/workcell`**, people's files: ask them to delete some and empty their **Trash**, set a disk limit under **Settings, Users**, **Edit…**, or make it bigger.
- **`/var/lib/workcell/state`**, accounts and chat history: new messages stop being added to the history, but chats keep working. People can delete old chats under **Settings, Chats**, or make it bigger.
- **`/`**, the system: `sudo journalctl --vacuum-size=200M` and `sudo apt-get clean`. Take old backups off it. Without a second disk, most of it is `/var/lib/workcell/pool.img`: the space set aside for everyone's files. Leave that one alone.

**To make it bigger, add a disk.** Take a backup first. Add a blank disk to the VM, find its name with `lsblk`, then, for a disk called `/dev/sdb`:

```sh
sudo pvcreate /dev/sdb
sudo vgextend workcell /dev/sdb
sudo lvextend -r -l +100%FREE /dev/workcell/homes
```

For the accounts and history instead, make the last line `sudo lvextend -r -L +10G /dev/workcell/state`. Both work while Workcell runs.

**To move everything from the first disk to the new one**, if you installed without a second disk, run the first two lines above, then:

```sh
sudo pvmove "$(sudo losetup -nO NAME -j /var/lib/workcell/pool.img)" /dev/sdb
sudo vgreduce workcell "$(sudo losetup -nO NAME -j /var/lib/workcell/pool.img)"
sudo rm /var/lib/workcell/pool.img
```

The new disk has to be at least as big as that file. Restart the VM at the end.

### A workspace that won't come up

1. **Settings, Users**, **Edit…** for that person, **Restart**.
2. Still not: **Repair**, in the same place. It sets the workspace up again and keeps its files. That can take a minute: the page shows how far it is, and why if it fails. You can close it meanwhile.
3. **Logs…**, then that person's workspace, says why.
4. Is the disk full, or that person's disk limit reached? Then nothing can start in it: raise the limit.

If everyone's are down, restart the VM.

### The workspace image is missing

All workspaces run from one file, `workspace-image.erofs` in `/opt/workcell/current`. When it's missing or damaged, no workspace can be made, repaired or restarted, and none starts with the machine. Those that run may go on until then. Make it again in [a root shell](#a-root-shell), on the VM image as on your own Debian:

```sh
sudo bash /opt/workcell/current/deploy/install.sh
```

It needs the internet and 8 GB free on the system's disk, and takes a few minutes. It also updates Workcell if there's a newer version, and keeps all data. A workspace that failed for this is made by itself afterwards, a few minutes later; for one that isn't, use **Repair**.

### The vault key is missing

`/etc/workcell/vault.key` opens what people saved under Systems. A new key doesn't open the vaults you have, so without it the installer and updates stop, and change nothing. A backup with `--homes` stops too, and a vault that restarts stays closed. The same goes for a damaged file: it has to be one line of 64 letters and digits. Put the old one back:

- **From your own copy:** see [The vault key](#the-vault-key).
- **From a snapshot or copy of the VM:** copy that file to the same place, then `sudo chmod 400 /etc/workcell/vault.key`.
- **From a backup made with `--homes`:** [restore it](#restore). That replaces everything else with the backup too.

Then **Restart** each person's workspace.

Are there files beside it with a date in their name, like `vault.key.20270115T093000Z`? Those are older keys that a restore replaced, not copies of this one.

If the old key is gone for good, so are the saved passwords and keys, for everyone. You can still [back up the rest](#the-vault-key). To start over with empty vaults, make a new key, remove what the old one closed, and restart the VM:

```sh
sudo sh -c 'umask 377; openssl rand -hex 32 >/etc/workcell/vault.key; rm -f /home/workcell/wcv-*/vault.sealed; reboot'
```

### The state key is missing

`/etc/workcell/state.key` opens the secrets that sign-in needs: those of everyone's authenticator app, and the one for your OpenID provider. Without it Workcell doesn't start again after a stop, and the installer and updates stop, and change nothing. The same goes for a damaged file: it has to be one line of 64 letters and digits. Put the old one back:

- **From a snapshot or copy of the VM:** copy that file to the same place, then `sudo chmod 400 /etc/workcell/state.key` and `sudo systemctl restart workcell`.
- **From any backup:** [restore it](#restore) on the machine. That replaces everything else in the backup too. Move a damaged key away first: `sudo mv /etc/workcell/state.key /etc/workcell/state.key.damaged`.

If the old key is gone for good, make a new one:

```sh
sudo sh -c 'umask 377; openssl rand -hex 32 >/etc/workcell/state.key; systemctl restart workcell'
```

Passkeys work as before, passwords don't: their authenticator codes can't be checked any more. Give those people a new link with **Reset sign-in…** under **Settings, Users**, **Edit…**. If you can't sign in yourself, see [Locked out](#locked-out). With an OpenID provider, enter its client secret again under **Settings, Sign-in**.

## Security in plain words

**What keeps people apart.** Every user has their own container under their own Linux account. They can't see each other's files, chats or programs, and workspaces can't reach each other. The passwords and keys someone saves under Systems are in a vault of their own that even their agent can't open: it can only use them.

**What an admin can see in Workcell:** who has an account, when they signed in, what they changed, their workspace's size, state and log. Not their files, chats or saved passwords.

**What an admin of the machine can see:** everything. Whoever has root on the VM, its console, its disk or a backup with its passphrase can read any file on it, as on any server. People should know that.

**What it doesn't protect against:**

- **An agent can do what its user can do**, in the workspace and in whatever that reaches. The network level is what limits that. Give **Full** only to people who could have a shell on your network.
- **A stolen session** has that person's workspace until it ends. They end it with **Sign out everywhere else** under **Account…**, you with **Disable** under **Settings, Users**, their **Edit…**.
- **Someone invited to a chat** can leave files in the shared folder that do harm when the owner runs them later. Share only with people you trust that far.
- **A vault that answers sudo** gives the agent that password. It's off unless someone turns it on.
- **Limits are per person.** Enough people at their limit at once still fill the machine.

What you should do: keep Workcell and the VM updated, guard the console, keep backups elsewhere, and disable people the day they leave.

## Settings reference

`/etc/workcell/workcell.env`, on the machine, read when Workcell starts. After a change: `sudo systemctl restart workcell`. Every setting is explained in `workcell.env.example`, in the folder `/opt/workcell/current/deploy`.

You rarely need it. Where the last column names a page, change it there: the page checks it first.

| Setting               | What it is                                                                          | Normally changed in                 |
| --------------------- | ----------------------------------------------------------------------------------- | ----------------------------------- |
| `PUBLIC_ORIGIN`       | The address people open                                                             | **Settings, Network**               |
| `HOST`                | The address of this machine to listen on. `0.0.0.0` is all                          | This file                           |
| `PORT`                | The port: 3000 behind a proxy, 443 with its own HTTPS                               | **Settings, Network**               |
| `HTTPS`               | `off` (behind a proxy), `acme` or `self-signed`                                     | **Settings, Network**               |
| `HTTP_PORT`           | The port that sends people on to HTTPS and answers Let's Encrypt: 80                | This file                           |
| `ACME_EMAIL`          | An email for Let's Encrypt                                                          | **Settings, Network**               |
| `ACME_DIRECTORY`      | Another certificate authority than Let's Encrypt: its ACME directory's address      | This file                           |
| `AUTH_MODE`           | `builtin`, or `proxy` for [the proxy's own sign-on](#the-proxys-own-single-sign-on) | This file                           |
| `TRUSTED_PROXY`       | The reverse proxy's address                                                         | **Settings, Network**               |
| `PROXY_SECRET`        | With `AUTH_MODE=proxy`: the secret the proxy sends                                  | This file                           |
| `ALLOWED_EMAILS`      | With `AUTH_MODE=proxy`: who gets an account at the start                            | This file, then **Settings, Users** |
| `OIDC_ISSUER`         | The OpenID provider's address                                                       | **Settings, Sign-in**               |
| `OIDC_CLIENT_ID`      | Workcell's ID at the provider                                                       | **Settings, Sign-in**               |
| `OIDC_CLIENT_SECRET`  | Its secret                                                                          | **Settings, Sign-in**               |
| `OIDC_NAME`           | The name on the sign-in button                                                      | **Settings, Sign-in**               |
| `STATE_DIR`           | Where accounts, settings and history are. Leave it                                  | Nowhere                             |
| `WORKSPACES`          | `containers`: one for each user. Leave it                                           | Nowhere                             |
| `WORKSPACE_NETWORK`   | A new user's network: `full`, `lan` or `internet`                                   | **Settings, New workspaces**        |
| `WORKSPACE_DISK_GB`   | A new user's disk, or `none`                                                        | **Settings, New workspaces**        |
| `WORKSPACE_CPUS`      | A new user's CPU cores, or `none`                                                   | **Settings, New workspaces**        |
| `WORKSPACE_MEMORY_GB` | A new user's memory, or `none`                                                      | **Settings, New workspaces**        |
| `LAN_NETS`            | The private networks that **Internet only** blocks                                  | This file                           |
| `WORKCELL_REPO`       | Where updates come from                                                             | This file                           |

What you save in Settings under Sign-in and New workspaces wins over this file.
