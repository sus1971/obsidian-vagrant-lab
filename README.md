# Vagrant + Ansible: Debian-VM met Obsidian en Claude Code

Bouwt per host een Debian 12-VM met Vagrant (libvirt/KVM) en richt die in met Ansible. De VM heeft een XFCE-desktop, Obsidian op een eigen kluis-schijf, Claude Code en een firewall die uitgaand verkeer beperkt.

Elke host draait zijn eigen VM. Er is geen centrale server.

## Vereisten

```bash
sudo apt install -y libvirt-daemon-system qemu-kvm vagrant
vagrant plugin install vagrant-libvirt
sudo usermod -aG libvirt $USER
```

Start daarna een nieuwe sessie, zodat de groep actief wordt.

## Configuratie

Twee bestanden staan bewust niet in git. Maak ze aan uit het voorbeeld.

```bash
cp host_profiles.example.yml host_profiles.yml
cp ansible/group_vars/all/local.example.yml ansible/group_vars/all/local.yml
```

### `host_profiles.yml`

De sleutel is de hostnaam van de machine waarop je `vagrant` draait. Onbekende host: `vagrant` stopt met een melding. Forceer een profiel met `VAGRANT_HOST_PROFILE=<naam>`.

| Veld | Betekenis |
|---|---|
| `vm_name` | Libvirt-domeinnaam en naam van het vault-bestand |
| `hostname` | Hostnaam in de gast (geen underscore) |
| `memory_boot` | Geheugen in MiB |
| `cpus` | Aantal vCPU's |
| `vault_size_gb` | Grootte van het vault-volume |
| `disk_size_gb` | Grootte van de systeemschijf |
| `net_dev` | Interface voor macvtap. Leeg: de interface van de default-route, bepaald bij elke `vagrant up`. |
| `cpu_model` | Optioneel vast CPU-model. Zonder dit veld: `host-model`. |

Forceer een interface met `VAGRANT_NET_DEV=<interface>`.

### `ansible/group_vars/all/local.yml`

| Variabele | Betekenis |
|---|---|
| `firewall_git_host` | IP van je git-server. De firewall laat alleen dat adres door op het LAN. Verplicht: de rol stopt als de waarde nog `192.0.2.10` is. |
| `firewall_lan_cidr` | Je LAN-bereik. Verplicht. |
| `claude_md_content` | Optioneel. Inhoud van `~/.claude/CLAUDE.md` in de VM. De default is een neutraal voorbeeld. |

## Gebruik

```bash
vagrant up
vagrant provision    # alleen Ansible opnieuw
vagrant ssh
```

SPICE-scherm vanaf de host: `virt-viewer <vm_name>`.

## Wat het playbook doet

Rollen, in deze volgorde:

1. `timezone`: tijdzone Europe/Amsterdam.
2. `users`: maakt het account `vault_user` aan, zonder wachtwoord. Zet zelf een wachtwoord met `sudo passwd`. De Vagrant-sleutel werkt ook voor dit account.
3. `dotfiles`: `~/bin`-mappen op `PATH`, `.bash_aliases` en `~/.claude/CLAUDE.md`.
4. `xfce`: minimale XFCE-desktop met lightdm en autologin voor `vault_user`.
5. `spice-guest`: `spice-vdagent` en `qemu-guest-agent`.
6. `vault-disk`: formatteert `/dev/vdb` (ext4, alleen als er nog geen bestandssysteem op staat), mount via UUID en maakt een swapfile van 4 GB.
7. `obsidian`: installeert Obsidian op een vaste versie (met checksum) en een snelkoppeling naar de kluis.
8. `claude-code`: installeert Claude Code met de native installer. Inloggen blijft handmatig: `cd <vault_path> && claude`.
9. `firewall`: nftables-regels voor uitgaand verkeer, zie hieronder.

De collecties `ansible.posix` en `community.general` komen via `ansible/requirements.yml` mee bij `vagrant up`. Los installeren: `ansible-galaxy collection install -r ansible/requirements.yml`.

## Netwerk

De VM krijgt een eigen IP op je LAN via macvtap (`mode: bridge`, `type: direct`), niet via het NAT-netwerk van libvirt. NAT (`virbr0`, 192.168.122.0/24) is alleen bereikbaar vanaf de host zelf.

Beperkingen:
- Bij macvtap praat de host niet rechtstreeks met zijn eigen VM. `vagrant ssh` werkt wel, want Vagrant gebruikt een aparte NAT-managementinterface.
- Wissel je van wifi naar kabel terwijl de VM draait, dan volgt macvtap dat niet. Draai `vagrant reload`.

### Firewall

De rol zet een `output`-chain in nftables. Standaardwaarden staan in `ansible/roles/firewall/defaults/main.yml`.

- Op de LAN-interface (`eth1`) gaat alleen door: antwoordverkeer, SSH naar `firewall_git_host` en DHCP. De rest wordt geblokkeerd.
- Op de managementinterface (`eth0`) is verkeer naar het LAN-bereik (`firewall_lan_cidr`) geblokkeerd, behalve naar `firewall_git_host`.

## Bekende beperkingen

- Obsidian staat op een vaste versie. Bijwerken: pas `obsidian_version` en `obsidian_deb_sha256` aan in `ansible/roles/obsidian/defaults/main.yml`. Bepaal de checksum met `curl -fsSL <url> | sha256sum`.
- `claude-code` voert `curl | bash` uit zonder versiepin.
- De box is `generic/debian12`. Er is nog geen `generic/debian13`.
- De CPU-modus is `host-model` en de TPM staat uit. Met `host-passthrough` en de TPM uit de box liep de VM vast bij het opstarten.
- Autologin als `vault_user`, die in de groep `sudo` zit. Bedoeld voor een lokale lab-VM.

## Licentie

MIT, zie `LICENSE`.
