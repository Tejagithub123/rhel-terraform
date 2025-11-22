Vagrant.configure("2") do |config|
  config.vm.box = "generic/rhel9"
  config.vm.box_version = "4.1.2"
  config.vm.hostname = "terraform"
  config.vm.network "private_network", ip: "192.168.52.15"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 2048
    vb.cpus = 2
  end

  PUBLIC_KEY = <<-KEY #ajoutez_votre_cle_ssh_publique_ici
  
  KEY

  config.vm.provision "shell", inline: <<-SHELL
    set -e

    # Creation de l'utilisateur teja
    useradd -m -s /bin/bash teja


    mkdir -p /home/teja/.ssh
    echo "#{PUBLIC_KEY}" > /home/teja/.ssh/authorized_keys
    chown -R teja:teja /home/teja/.ssh
    chmod 700 /home/teja/.ssh
    chmod 600 /home/teja/.ssh/authorized_keys

  
    mkdir -p /home/vagrant/.ssh
    echo "#{PUBLIC_KEY}" > /home/vagrant/.ssh/authorized_keys
    chown -R vagrant:vagrant /home/vagrant/.ssh
    chmod 700 /home/vagrant/.ssh
    chmod 600 /home/vagrant/.ssh/authorized_keys

    # Sudo sans mot de passe
    echo "teja ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/teja
    chmod 440 /etc/sudoers.d/teja

    # Mise à jour 
    dnf update -y
    dnf install -y git curl wget tar make sudo openssl
  SHELL
end
