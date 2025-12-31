Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"

  # Forward du port 8081 de l'hôte vers le port 80 de la VM
  config.vm.network "forwarded_port", guest: 80, host: 8081

  config.vm.provision "shell", inline: <<-SHELL
    sudo apt-get update -y
    sudo apt-get install -y apt-transport-https ca-certificates curl software-properties-common git

    # Installer Docker
    curl -fsSL https://get.docker.com -o get-docker.sh
    sh get-docker.sh
    sudo usermod -aG docker vagrant

    # Installer docker-compose
    sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
    sudo chmod +x /usr/local/bin/docker-compose
  SHELL

  # Partage du dossier du projet
  config.vm.synced_folder "./tp1-wordpress", "/home/vagrant/tp1-wordpress"
end
