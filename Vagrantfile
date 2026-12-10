# -*- mode: ruby -*-
# vi: set ft=ruby :
#
# Vagrantfile voor de Obsidian + Claude Code "second brain" VM's.
# Draait onafhankelijk op elke host (elk zijn eigen lokale
# libvirt/KVM-instance) — geen centrale server; sync via git.
#
# Vereist: vagrant-libvirt plugin
#   vagrant plugin install vagrant-libvirt
#
# Gebruik:
#   vagrant up            # boot + provision de VM die bij déze host hoort
#   vagrant provision      # her-run alleen de Ansible-provisioner
#   vagrant ssh
#   vagrant halt / destroy

require 'socket'
require "yaml"

# Profielen: host_profiles.yml (niet in git)
# Voorbeeld: host_profiles.example.yml
PROFILES = File.join(__dir__, "host_profiles.yml")
unless File.exist?(PROFILES)
  STDERR.puts "host_profiles.yml ontbreekt."
  abort "Kopieer het voorbeeld en pas het aan."
end
HOST_PROFILES = YAML.load_file(PROFILES)

# Detecteer de interface met de huidige default-route — dat is de fysieke
# verbinding die op DIT moment daadwerkelijk internet/LAN-toegang geeft,
# ongeacht of dat wifi of bekabeld is. Faalt stil (nil) als er geen
# default-route is; de aanroeper handelt dat af.
def detect_active_net_dev
  route = `ip route show default 2>/dev/null`.strip
  match = route.match(/\bdev\s+(\S+)/)
  match && match[1]
end

# Override: VAGRANT_HOST_PROFILE=<naam>
current_host = ENV["VAGRANT_HOST_PROFILE"] ||
  Socket.gethostname.split(".").first
raw = HOST_PROFILES[current_host]
if raw.nil?
  STDERR.puts "Onbekende host: #{current_host}"
  namen = HOST_PROFILES.keys.join(" ")
  STDERR.puts "Bekend: #{namen}"
  abort "Zet VAGRANT_HOST_PROFILE=<naam>."
end
profile = raw.transform_keys(&:to_sym)

# Interface bepalen: VAGRANT_NET_DEV (handmatige override) > vast profiel
# (net_dev ingesteld) > automatische detectie via de huidige default-route.
net_dev = ENV['VAGRANT_NET_DEV'] || profile[:net_dev] || detect_active_net_dev

if net_dev.nil? || net_dev.strip.empty?
  abort <<~MSG
    Kon geen actieve netwerkinterface bepalen voor '#{current_host}' (#{profile[:vm_name]}).
    `ip route show default` gaf niets bruikbaars terug — ben je wel verbonden
    (wifi of kabel)? Los op te lossen door VAGRANT_NET_DEV=<interface> mee te
    geven, bv.:  VAGRANT_NET_DEV=wlp3s0 vagrant up
    (Bewust een harde stop i.p.v. gokken — een verkeerde interface hier kan de
    VM zonder werkend netwerk opleveren of, in het ergste geval, de host raken.)
  MSG
end

STDERR.puts "[#{profile[:vm_name]}] macvtap-interface: #{net_dev}" +
  (ENV['VAGRANT_NET_DEV'] ? " (handmatig via VAGRANT_NET_DEV)" :
   profile[:net_dev] ? " (vast ingesteld)" : " (automatisch gedetecteerd)")

Vagrant.configure("2") do |config|
  # Zonder deze regel heet de Vagrant-machine altijd "default" (zichtbaar in
  # `vagrant up`-output) ongeacht config.vm.hostname hieronder — die zet
  # ALLEEN de hostname ín de gast, niet de naam van de libvirt-VM zelf.
  config.vm.define profile[:vm_name]

  # generic/debian13 bestaat (nog) niet op Vagrant Cloud (Debian 13/trixie is
  # te nieuw voor de generic-boxenpijplijn) — vandaar debian12 (bookworm).
  # Zodra generic/debian13 wél verschijnt is dit de enige regel die moet
  # wijzigen.
  config.vm.box = "generic/debian12"
  config.vm.hostname = profile[:hostname]

  config.vm.provider :libvirt do |libvirt|
    libvirt.driver          = "kvm"
    libvirt.memory           = profile[:memory_boot]
    libvirt.cpus             = profile[:cpus]
    libvirt.machine_virtual_size = profile[:disk_size_gb]

    # Zonder dit plakt vagrant-libvirt de projectmap-naam ervoor, dus de
    # daadwerkelijke libvirt-domeinnaam zou "obsidian-vagrant-lab_codeassist_a"
    # worden i.p.v. gewoon "codeassist_a" (ontdekt doordat `virsh domiflist
    # codeassist_a` "failed to get domain" gaf, terwijl `virsh list --all`
    # 'm wel toonde onder de langere naam). Lege prefix = geen voorvoegsel.
    libvirt.default_prefix = ''

    libvirt.video_type = "qxl"
    libvirt.graphics_type = "spice"
    libvirt.channel :type => 'spicevmc', :target_name => 'com.redhat.spice.0', :target_type => 'virtio'

    # Was "host-passthrough": de VM bleek daarmee vast te lopen bij "Booting
    # from Hard Disk..." (SeaBIOS) met het qemu-proces op 100% CPU -- een
    # vCPU die in een lus draait zonder vooruitgang, geen normale hang.
    # host-passthrough geeft alle CPU-features van de host 1-op-1 door, wat
    # een gastkernel/bootloader in de war kan brengen als een van die
    # features niet volledig door KVM ondersteund wordt. host-model is
    # veiliger: virtualisatie-vriendelijke featureset die zo dicht mogelijk
    # bij de host-CPU blijft zonder de exotische randjes 1-op-1 door te geven.
    if profile[:cpu_model]
      libvirt.cpu_mode = "custom"
      libvirt.cpu_model = profile[:cpu_model]
    else
      libvirt.cpu_mode = "host-model"
    end

    # De box generic/debian12 vraagt zelf (via een Vagrantfile-fragment dat IN
    # de box gebakken zit, niet iets uit dit project) om een TPM-passthrough-
    # device (`TPM Backend: passthrough` in de `vagrant up`-output) — dat
    # verwacht een fysieke TPM-chip op de host (/dev/tpm0). Mijn laptop heeft die
    # niet, en qemu bleek daar stil op vast te lopen vlak na "Booting from
    # Hard Disk..." (bevestigd via `virsh screenshot` + `virt-viewer`: de VM
    # kwam nooit voorbij dat scherm). Expliciet uitgezet — harde eis, geen
    # TPM, punt uit — door de box-instelling hier te overschrijven.
    libvirt.tpm_model = nil
    libvirt.tpm_type  = nil
    libvirt.tpm_path  = nil
    libvirt.tpm_version = nil

    # Zonder dit ontbreekt het virtio-serial-kanaal waar de qemu-guest-agent-
    # service in de gast op wacht (bevestigd: `systemctl status
    # qemu-guest-agent.service` gaf "Dependency failed", met
    # `dev-virtio\x2dports-org.qemu.guest_agent.0.device` als ontbrekende
    # afhankelijkheid, en `virsh dumpxml` liet zien dat dit kanaal ontbrak).
    # `libvirt.qemu_use_agent = true` bleek in deze vagrant-libvirt-versie
    # niet het gewenste effect te hebben (kanaal bleef afwezig in de XML) --
    # daarom hier expliciet toegevoegd, net als het SPICE-kanaal hierboven.
    libvirt.channel :type => 'unix', :target_name => 'org.qemu.guest_agent.0', :target_type => 'virtio'
  end

  # ---------------------------------------------------------------------
  # Los vault-volume — buiten de systeemschijf, overleeft `vagrant destroy`
  # niet automatisch als je het aan de VM-definitie hangt; daarom als losse,
  # niet-auto-verwijderde disk met een vaste bestandsnaam per host.
  # Bestandslocatie op de HOST (niet te verwarren met vault_mount in              
  # ansible/site.yml, dat is het mountpoint ín de gast): de standaard 
  # libvirt-storage-pool (doorgaans /var/lib/libvirt/images/) — geen losse
  # ACL/AppArmor-uitzonderingen nodig, dat is precies waarom het daar blijft.
  # ---------------------------------------------------------------------
  config.vm.provider :libvirt do |libvirt|
    libvirt.storage :file,
      :device => 'vdb',
      :path   => "#{profile[:vm_name]}-vault.qcow2",
      :size   => "#{profile[:vault_size_gb]}G",
      :bus    => 'virtio',
      :allow_existing => true
  end

  # ---------------------------------------------------------------------
  # Netwerk: macvtap op de fysieke interface, bridge-mode — NIET het
  # standaard NAT-netwerk (virbr0) dat vagrant-libvirt normaal aanbiedt via
  # `private_network`. Dat werd in claude-code-second-brain-vm.md expliciet
  # afgewezen: virbr0/192.168.122.0-24 is alleen bereikbaar vanaf de host
  # zelf, niet vanaf de rest van het LAN of de andere host. Macvtap geeft de
  # VM een eigen IP op het echte thuis-LAN (172.16.10.0/24), net als de
  # handmatige opzet.
  #
  # Kanttekening (ook al bekend uit de handmatige opzet): met macvtap kan de
  # HOST zelf niet rechtstreeks met zijn eigen VM praten (bridge-mode
  # blokkeert host<->gast-verkeer op dat ene interface). Vagrant's eigen
  # `vagrant up`/`vagrant ssh`/provisioning lopen daar niet tegenaan, want
  # vagrant-libvirt gebruikt hiervoor altijd zijn eigen aparte, automatisch
  # aangemaakte NAT-managementinterface (los van dit macvtap-netwerk) — dat
  # is ingebakken gedrag van de provider, geen losse regel die je hier ziet.
  # Wil je vanaf de host zelf (zonder ander apparaat in het netwerk) bij het
  # macvtap-IP van de VM, dan loop je alsnog tegen dezelfde beperking aan als
  # in de handmatige opzet — dat is een botsing met "makkelijk op/af breken
  # en meteen bereikbaar" die macvtap zelf niet oplost, en waar geen
  # Vagrant-configuratie iets aan verandert.
  #
  # Let op: de interface wordt bepaald op het moment dat `vagrant up` (of
  # `vagrant reload`) draait — schakel je van wifi naar kabel (of andersom)
  # TERWIJL de VM al draait, dan volgt macvtap dat niet automatisch. Een
  # `vagrant reload` na het wisselen van netwerk pakt de nieuwe interface op.
  # Debug-schakelaar: VAGRANT_SKIP_PUBLIC_NET=1 laat dit blok weg, zodat je
  # kunt testen of de VM WEL een IP krijgt op alleen de automatische
  # management-interface (zonder de macvtap-NIC erbij). Handig om te
  # isoleren of een "wacht op IP"-timeout door de tweede NIC komt of door
  # iets anders (bv. de box zelf).
  unless ENV['VAGRANT_SKIP_PUBLIC_NET']
    config.vm.network "public_network",
      dev:  net_dev,
      mode: "bridge",
      type: "direct"
  end

  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "ansible/site.yml"
    ansible.galaxy_role_file = "ansible/requirements.yml"
    ansible.galaxy_command = "ansible-galaxy collection install -r %{role_file}"
    ansible.compatibility_mode = "2.0"
    ansible.extra_vars = {
      vm_profile:   current_host,
    }
  end
end
