# -*- mode: ruby -*-
# vi: set ft=ruby :
#
# Vagrantfile for the Obsidian + Claude Code "second brain" VMs.
# Runs independently on each host (each with its own local
# libvirt/KVM instance). No central server; sync goes through git.
#
# Requires: vagrant-libvirt plugin
#   vagrant plugin install vagrant-libvirt
#
# Usage:
#   vagrant up            # boot + provision the VM for THIS host
#   vagrant provision      # re-run only the Ansible provisioner
#   vagrant ssh
#   vagrant halt / destroy

require 'socket'
require "yaml"

# Profiles: host_profiles.yml (not in git)
# Example: host_profiles.example.yml
PROFILES = File.join(__dir__, "host_profiles.yml")
unless File.exist?(PROFILES)
  STDERR.puts "host_profiles.yml is missing."
  abort "Copy the example and edit it."
end
HOST_PROFILES = YAML.load_file(PROFILES)

# Detect the interface with the current default route. That is the
# physical connection that actually gives internet/LAN access right NOW,
# whether it is wifi or wired. Fails silently (nil) if there is no
# default route; the caller handles that.
def detect_active_net_dev
  route = `ip route show default 2>/dev/null`.strip
  match = route.match(/\bdev\s+(\S+)/)
  match && match[1]
end

# Override: VAGRANT_HOST_PROFILE=<name>
current_host = ENV["VAGRANT_HOST_PROFILE"] ||
  Socket.gethostname.split(".").first
raw = HOST_PROFILES[current_host]
if raw.nil?
  STDERR.puts "Unknown host: #{current_host}"
  names = HOST_PROFILES.keys.join(" ")
  STDERR.puts "Known: #{names}"
  abort "Set VAGRANT_HOST_PROFILE=<name>."
end
profile = raw.transform_keys(&:to_sym)

# Determine the interface: VAGRANT_NET_DEV (manual override) > fixed
# profile (net_dev set) > automatic detection via the current default
# route.
net_dev = ENV['VAGRANT_NET_DEV'] || profile[:net_dev] || detect_active_net_dev

if net_dev.nil? || net_dev.strip.empty?
  abort <<~MSG
    Could not determine an active network interface for '#{current_host}' (#{profile[:vm_name]}).
    `ip route show default` returned nothing usable. Are you connected
    (wifi or cable)? Fix this by passing VAGRANT_NET_DEV=<interface>,
    e.g.:  VAGRANT_NET_DEV=wlp3s0 vagrant up
    (A hard stop on purpose, instead of guessing. A wrong interface here can
    leave the VM without a working network or, in the worst case, affect the host.)
  MSG
end

STDERR.puts "[#{profile[:vm_name]}] macvtap interface: #{net_dev}" +
  (ENV['VAGRANT_NET_DEV'] ? " (manual via VAGRANT_NET_DEV)" :
   profile[:net_dev] ? " (fixed in profile)" : " (auto-detected)")

Vagrant.configure("2") do |config|
  # Without this line the Vagrant machine is always called "default"
  # (visible in `vagrant up` output), regardless of config.vm.hostname
  # below. That only sets the hostname inside the guest, not the name of
  # the libvirt VM itself.
  config.vm.define profile[:vm_name]

  # generic/debian13 does not exist (yet) on Vagrant Cloud (Debian
  # 13/trixie is too new for the generic box pipeline), hence debian12
  # (bookworm). Once generic/debian13 appears, this is the only line that
  # needs to change.
  config.vm.box = "generic/debian12"
  config.vm.hostname = profile[:hostname]

  config.vm.provider :libvirt do |libvirt|
    libvirt.driver          = "kvm"
    libvirt.memory           = profile[:memory_boot]
    libvirt.cpus             = profile[:cpus]
    libvirt.machine_virtual_size = profile[:disk_size_gb]

    # Without this, vagrant-libvirt prefixes the project directory name,
    # so the actual libvirt domain name would be
    # "obsidian-vagrant-lab_codeassist_a" instead of just "codeassist_a"
    # (found because `virsh domiflist codeassist_a` returned "failed to
    # get domain", while `virsh list --all` did show it under the longer
    # name). Empty prefix = no prefix.
    libvirt.default_prefix = ''

    libvirt.video_type = "qxl"
    libvirt.graphics_type = "spice"
    libvirt.channel :type => 'spicevmc', :target_name => 'com.redhat.spice.0', :target_type => 'virtio'

    # Was "host-passthrough": the VM turned out to hang at "Booting
    # from Hard Disk..." (SeaBIOS) with the qemu process at 100% CPU. A
    # vCPU looping without progress, not a normal hang.
    # host-passthrough passes all CPU features of the host through 1:1,
    # which can confuse a guest kernel/bootloader if one of those
    # features is not fully supported by KVM. host-model is safer: a
    # virtualization-friendly feature set that stays as close as possible
    # to the host CPU without passing the exotic edge cases through 1:1.
    if profile[:cpu_model]
      libvirt.cpu_mode = "custom"
      libvirt.cpu_model = profile[:cpu_model]
    else
      libvirt.cpu_mode = "host-model"
    end

    # The box generic/debian12 itself asks (via a Vagrantfile fragment
    # baked INTO the box, not something from this project) for a TPM
    # passthrough device (`TPM Backend: passthrough` in the `vagrant up`
    # output). That expects a physical TPM chip on the host (/dev/tpm0).
    # My laptop does not have one, and qemu turned out to hang silently
    # there right after "Booting from Hard Disk..." (confirmed with
    # `virsh screenshot` + `virt-viewer`: the VM never got past that
    # screen). Explicitly disabled. A hard requirement, no TPM, period,
    # by overriding the box setting here.
    libvirt.tpm_model = nil
    libvirt.tpm_type  = nil
    libvirt.tpm_path  = nil
    libvirt.tpm_version = nil

    # Without this, the virtio-serial channel that the qemu-guest-agent
    # service in the guest waits for is missing (confirmed: `systemctl
    # status qemu-guest-agent.service` gave "Dependency failed", with
    # `dev-virtio\x2dports-org.qemu.guest_agent.0.device` as the missing
    # dependency, and `virsh dumpxml` showed this channel was absent).
    # `libvirt.qemu_use_agent = true` turned out not to have the desired
    # effect in this vagrant-libvirt version (the channel stayed absent
    # in the XML), so it is added explicitly here, like the SPICE
    # channel above.
    libvirt.channel :type => 'unix', :target_name => 'org.qemu.guest_agent.0', :target_type => 'virtio'
  end

  # ---------------------------------------------------------------------
  # Separate vault volume, outside the system disk. It would not
  # automatically survive `vagrant destroy` if you tied it to the VM
  # definition; hence a separate, not auto-deleted disk with a fixed
  # file name per host.
  # File location on the HOST (not to be confused with vault_mount in
  # ansible/site.yml, which is the mount point inside the guest): the
  # default libvirt storage pool (usually /var/lib/libvirt/images/). No
  # separate ACL/AppArmor exceptions needed, which is exactly why it
  # stays there.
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
  # Network: macvtap on the physical interface, bridge mode. NOT the
  # default NAT network (virbr0) that vagrant-libvirt normally offers
  # through `private_network`. That was rejected for this setup:
  # virbr0/192.168.122.0-24 is only reachable from the host itself, not
  # from the rest of the LAN or the other host. Macvtap gives the VM its
  # own IP on the real home LAN, like the manual setup.
  #
  # Caveat (also known from the manual setup): with macvtap the HOST
  # itself cannot talk directly to its own VM (bridge mode blocks
  # host<->guest traffic on that one interface). Vagrant's own
  # `vagrant up`/`vagrant ssh`/provisioning do not run into this, because
  # vagrant-libvirt always uses its own separate, automatically created
  # NAT management interface for them (apart from this macvtap network).
  # That is built-in provider behavior, not a separate line you see here.
  # If you want to reach the VM's macvtap IP from the host itself
  # (without another device on the network), you still hit the same
  # limitation as in the manual setup. That conflicts with "easy to tear
  # down and immediately reachable", which macvtap does not solve and
  # which no Vagrant configuration changes.
  #
  # Note: the interface is determined when `vagrant up` (or `vagrant
  # reload`) runs. If you switch from wifi to cable (or the other way
  # round) WHILE the VM is already running, macvtap does not follow
  # automatically. A `vagrant reload` after switching networks picks up
  # the new interface.
  # Debug switch: VAGRANT_SKIP_PUBLIC_NET=1 skips this block, so you can
  # test whether the VM DOES get an IP on the automatic management
  # interface alone (without the macvtap NIC). Useful to isolate whether
  # a "wait for IP" timeout comes from the second NIC or from something
  # else (e.g. the box itself).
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
