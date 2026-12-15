# Vagrant + Ansible: Debian VM with Obsidian and Claude Code

Builds a Debian 12 VM per host with Vagrant (libvirt/KVM) and configures it with Ansible. The VM has an XFCE desktop, Obsidian on a dedicated vault disk, Claude Code and a firewall that restricts outbound traffic.

Each host runs its own VM. There is no central server.

## Requirements

```bash
sudo apt install -y libvirt-daemon-system qemu-kvm vagrant
vagrant plugin install vagrant-libvirt
sudo usermod -aG libvirt $USER
```

Start a new session afterwards so the group becomes active.

## Configuration

Two files are deliberately not in git. Create them from the examples.

```bash
cp host_profiles.example.yml host_profiles.yml
cp ansible/group_vars/all/local.example.yml ansible/group_vars/all/local.yml
```

### `host_profiles.yml`

The key is the hostname of the machine you run `vagrant` on. Unknown host: `vagrant` stops with a message. Force a profile with `VAGRANT_HOST_PROFILE=<name>`.

| Field | Meaning |
|---|---|
| `vm_name` | Libvirt domain name and name of the vault file |
| `hostname` | Hostname inside the guest (no underscore) |
| `memory_boot` | Memory in MiB |
| `cpus` | Number of vCPUs |
| `vault_size_gb` | Size of the vault volume |
| `disk_size_gb` | Size of the system disk |
| `net_dev` | Interface for macvtap. Empty: the interface of the default route, determined on every `vagrant up`. |
| `cpu_model` | Optional fixed CPU model. Without this field: `host-model`. |

Force an interface with `VAGRANT_NET_DEV=<interface>`.

### `ansible/group_vars/all/local.yml`

| Variable | Meaning |
|---|---|
| `firewall_git_host` | IP of your git server. The firewall only lets this address through on the LAN. Required: the role stops if the value is still `192.0.2.10`. |
| `firewall_lan_cidr` | Your LAN range. Required. |
| `claude_md_content` | Optional. Contents of `~/.claude/CLAUDE.md` in the VM. The default is a neutral example. |

## Usage

```bash
vagrant up
vagrant provision    # re-run Ansible only
vagrant ssh
```

SPICE display from the host: `virt-viewer <vm_name>`.

## What the playbook does

Roles, in this order:

1. `timezone`: time zone Europe/Amsterdam.
2. `users`: creates the account `vault_user` without a password. Set one yourself with `sudo passwd`. The Vagrant key also works for this account.
3. `dotfiles`: `~/bin` directories on `PATH`, `.bash_aliases` and `~/.claude/CLAUDE.md`.
4. `xfce`: minimal XFCE desktop with lightdm and autologin for `vault_user`.
5. `spice-guest`: `spice-vdagent` and `qemu-guest-agent`.
6. `vault-disk`: formats `/dev/vdb` (ext4, only if it has no filesystem yet), mounts it by UUID and creates a 4 GB swapfile.
7. `obsidian`: installs Obsidian at a pinned version (with checksum) and a shortcut to the vault.
8. `claude-code`: installs Claude Code with the native installer. Logging in stays manual: `cd <vault_path> && claude`.
9. `firewall`: nftables rules for outbound traffic, see below.

The collections `ansible.posix` and `community.general` are installed through `ansible/requirements.yml` on `vagrant up`. Install them separately with `ansible-galaxy collection install -r ansible/requirements.yml`.

## Network

The VM gets its own IP on your LAN via macvtap (`mode: bridge`, `type: direct`), not via the libvirt NAT network. NAT (`virbr0`, 192.168.122.0/24) is only reachable from the host itself.

Limitations:
- With macvtap the host cannot talk directly to its own VM. `vagrant ssh` does work, because Vagrant uses a separate NAT management interface.
- If you switch from wifi to cable while the VM is running, macvtap does not follow. Run `vagrant reload`.

### Firewall

The role sets an `output` chain in nftables. Default values are in `ansible/roles/firewall/defaults/main.yml`.

- On the LAN interface (`eth1`) only this passes: reply traffic, SSH to `firewall_git_host` and DHCP. The rest is blocked.
- On the management interface (`eth0`) traffic to the LAN range (`firewall_lan_cidr`) is blocked, except to `firewall_git_host`.

## Known limitations

- Obsidian is pinned to a fixed version. To update it, change `obsidian_version` and `obsidian_deb_sha256` in `ansible/roles/obsidian/defaults/main.yml`. Get the checksum with `curl -fsSL <url> | sha256sum`.
- `claude-code` runs `curl | bash` without a version pin.
- The box is `generic/debian12`. There is no `generic/debian13` yet.
- The CPU mode is `host-model` and the TPM is off. With `host-passthrough` and the TPM from the box, the VM hung at boot.
- Autologin as `vault_user`, who is in the `sudo` group. Intended for a local lab VM.

## License

MIT, see `LICENSE`.
