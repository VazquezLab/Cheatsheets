# Vazquez Lab: Connecting to the Synology Drive with rclone

Oct 23, 2026 · @Manny

Setup takes about 10 minutes. You log in with your PSU access ID (for example `abc123`, without `@psu.edu`) and the domain `PSU`. These steps work on Linux, macOS, and Windows through WSL.

## Before you start

You need:

- Your PSU access ID and password.
- A connection to the campus network, or the Penn State VPN if you're off campus.
- A terminal: Linux, macOS, or WSL (Ubuntu) on Windows.

Drive details:

| Setting | Value |
| --- | --- |
| Server | [see the IP address in the lab on the drive] |
| Share | `VazquezLab` |
| Username | your access ID, e.g. `abc123` |
| Domain | `PSU` |

## Step 1: Install rclone

Linux or WSL:

```bash
sudo apt update && sudo apt install -y curl fuse3
curl https://rclone.org/install.sh | sudo bash
rclone version
```

macOS (with Homebrew):

```bash
brew install rclone
```

Use the official install script on Linux rather than `apt install rclone`. Ubuntu's packaged version is often too old to include the SMB backend, which needs rclone 1.60 or newer.

## Step 2: Create the connection

Replace `abc123` with your own access ID, then paste the whole block. It asks for your password without showing it, and works in both bash and zsh.

```bash
nasIP="[INSERT NAS IP ADDRESS HERE]"
stty -echo; printf "PSU password: "; read -r P; stty echo; echo
rclone config create synology smb host="$nasIP" user=abc123 domain=PSU pass="$P" --obscure
unset P
```

rclone stores the password scrambled in its config file. It never goes into your shell history.

__*NEVER TYPE IN YOUR PASSWORD IN PLAINTEXT, ANYWHERE, ESPECIALLY NOT ON YOUR TERMINAL!!!*__

## Step 3: Test it

```bash
rclone lsd synology:VazquezLab
```

This should list the lab's top-level folders. If it shows an error instead, see Troubleshooting below.

## Everyday use

Paths on the drive are written `synology:VazquezLab/<folder>`.

| Task | Command |
| --- | --- |
| List folders | `rclone lsd synology:VazquezLab/projects` |
| Upload a folder | `rclone copy ~/data synology:VazquezLab/projects/mydata --progress` |
| Download a folder | `rclone copy synology:VazquezLab/projects/mydata ~/data --progress` |
| Confirm an upload matches | `rclone check ~/data synology:VazquezLab/projects/mydata` |
| Preview any command without changing anything | add `--dry-run` |

Use `copy`, not `sync`, unless you understand the difference. `sync` makes the destination identical to the source, so it deletes files on the destination that aren't in the source. Run it with `--dry-run` first.

Optional, Linux or WSL only: you can mount the drive as a folder. The `fuse3` package from Step 1 is required.

```bash
mkdir -p ~/VazquezLab
rclone mount synology:VazquezLab ~/VazquezLab --vfs-cache-mode writes --daemon
```

To unmount, run `fusermount3 -u ~/VazquezLab`.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| "The attempted logon is invalid" | Use your access ID alone (`abc123`, not `abc123@psu.edu`) with `domain=PSU`. Fix it with `rclone config update synology user=abc123 domain=PSU`. Then re-enter your password (next row). |
| Wrong password, or your PSU password changed | Run `stty -echo; printf "PSU password: "; read -r P; stty echo; echo` then `rclone config password synology pass "$P"; unset P` |
| Hangs or "connection refused" | Make sure you're on the campus network or the VPN. Test with `timeout 3 bash -c '</dev/tcp/[ip address]/445' && echo reachable`. |
| Works in Windows but not in WSL | WSL's internal network can clash with the drive's IP address. Add `networkingMode=mirrored` under `[wsl2]` in `C:\Users\<you>\.wslconfig`, run `wsl --shutdown` in PowerShell, and reopen WSL. |
