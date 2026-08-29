## New Vagrant configuration

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.
Vagrant.configure("2") do |config|
  # The most common configuration options are documented and commented below.
  # For a complete reference, please see the online documentation at
  # https://docs.vagrantup.com.

  # Every Vagrant development environment requires a box. You can search for
  # boxes at https://vagrantcloud.com/search.
  config.vm.box = "Rocky-9-Vagrant-Vbox-9.8"
  # config.vm.box_version = "6.0.0"
  config.disksize.size = '20GB'

  #config.vm.hostname = "bitroidrocky"
  #config.vm.network "private_network", ip: "193.16.44.10"

  # Disable automatic box update checking. If you disable this, then
  # boxes will only be checked for updates when the user runs
  # `vagrant box outdated`. This is not recommended.
  # config.vm.box_check_update = false

  # Create a forwarded port mapping which allows access to a specific port
  # within the machine from a port on the host machine. In the example below,
  # accessing "localhost:8080" will access port 80 on the guest machine.
  # NOTE: This will enable public access to the opened port
  config.vm.network "forwarded_port", guest: 80, host: 8089

  # Create a forwarded port mapping which allows access to a specific port
  # within the machine from a port on the host machine and only allow access
  # via 127.0.0.1 to disable public access
  # config.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1"

  # Create a private network, which allows host-only access to the machine
  # using a specific IP.
  # config.vm.network "private_network", ip: "192.168.33.10"

  # Create a public network, which generally matched to bridged network.
  # Bridged networks make the machine appear as another physical device on
  # your network.
  # config.vm.network "public_network"

  # Share an additional folder to the guest VM. The first argument is
  # the path on the host to the actual folder. The second argument is
  # the path on the guest to mount the folder. And the optional third
  # argument is a set of non-required options.
  # config.vm.synced_folder "../data", "/vagrant_data"

  # Disable the default share of the current code directory. Doing this
  # provides improved isolation between the vagrant box and your host
  # by making sure your Vagrantfile isn't accessible to the vagrant box.
  # If you use this you may want to enable additional shared subfolders as
  # shown above.
  # config.vm.synced_folder ".", "/vagrant", disabled: true

  # Provider-specific configuration so you can fine-tune various
  # backing providers for Vagrant. These expose provider-specific options.
  # Example for VirtualBox:
  #
  VAGRANT_EXPERIMENTAL="disks"
  config.vm.boot_timeout = 600

  config.vm.provider "virtualbox" do |vb|
  #   # Display the VirtualBox GUI when booting the machine
     vb.gui = true
  #
  #   # Customize the amount of memory on the VM:
     vb.memory = "4096"
     vb.cpus = "4"
  end
  #
  # View the documentation for the provider you are using for more
  # information on available options.

  if Vagrant.has_plugin?("vagrant-vbguest")
    config.vbguest.auto_update = false
    config.vbguest.no_install = true
  end

  # Enable provisioning with a shell script. Additional provisioners such as
  # Ansible, Chef, Docker, Puppet and Salt are also available. Please see the
  # documentation for more information about their specific syntax and use.
  #config.vbguest.auto_update = true
  #config.vbguest.iso_path = "#{ENV['HOME']}/Downloads/VBoxGuestAdditions_7.1.4.iso"

  config.vm.provision "shell", inline: <<-'SHELL'
    echo "[TASK 1] Update packages"
    dnf -y update
    #dnf distro-sync -y
    yum install -y kernel-headers
    yum install -y gcc make perl bzip2 elfutils-libelf-devel wget patch libgomp glibc-headers glibc-devel
    yum install -y kernel-devel
    echo "[TASK 2] Verify packages"
    rpm -q kernel-devel kernel-headers gcc make perl bzip2 elfutils-libelf-devel wget binutils patch libgomp glibc-headers glibc-devel
    echo "[TASK 3] Install the release package"
    dnf install centos-release-kmods -y
    echo "[TASK 4] Install the kmod"
    dnf install kmod-vbox-guest-additions -y
    echo "[TASK 5] Install virtualbox guest addition"
    dnf install virtualbox-guest-additions kernel-devel-matched -y
    systemctl enable vboxservice
    systemctl status -l vboxservice --no-pager
    systemctl status -l vboxclient --no-pager
    dnf install -y cloud-utils-growpart
    #https://download.virtualbox.org/virtualbox/7.2.4/VBoxGuestAdditions_7.2.4.iso
    #echo "[TASK 3] Download VirtualBox Guest Additions"
    #wget https://download.virtualbox.org/virtualbox/7.1.4/VBoxGuestAdditions_7.1.4.iso
    #echo "[TASK 4] Mount VirtualBox Guest Additions"
    #yum update -y
    #sudo mount -o loop VBoxGuestAdditions_7.1.4.iso /mnt
    #echo "[TASK 5] Execute VirtualBox Guest Additions"
    #sudo sh /mnt/VBoxLinuxAdditions.run
    #echo "[TASK 6] Purge VirtualBox Guest Additions"
    #rm VBoxGuestAdditions_7.1.4.iso
    #echo "[TASK 7] Enable ssh password authentication"
    #sed -i 's/^#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config
    #sed -i 's/^#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config
    #systemctl reload sshd
    #echo "[TASK 8] Set root password"
    #echo -e "hemanth\nhemanth" | passwd root >/dev/null 2>&1
  SHELL

end

```

```
vagrant up --no-provision
```