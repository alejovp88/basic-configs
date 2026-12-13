# Install cloudflared tunnels

# ARCH LINUX - OPTION
- sudo pacman -S cloudflared
- cloudflared tunnel login

# UBUNTU - OPTION

# Add Cloudflare's GPG key
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null

# Add the repository (use "any" for all Debian-based releases)
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' | sudo tee /etc/apt/sources.list.d/cloudflared.list

# Install and confirm
sudo apt-get update && sudo apt-get install cloudflared
cloudflared --version   

# Path validation
execute any of the following commands to find where did cloudflared was installed

- which cloudflared
- command -v cloudflared
- type -p cloudflared

# Set the tunnels connection as service (repeat this step for every database tunnel you have e.g MySQL, PostgreSQl)
- copy the file [cloudflared-mysql.env] in the [/etc] path
- replace the values for the variables within the file
- use the [Path validation] command result to set the correct cloudflared path
- save the file and execute [sudo chmod 600 /etc/cloudflared-mysql.env]
- copy the file [cloudflared-mysql.service] within the path [/etc/systemd/system/]
- run the command [sudo systemctl daemon-reload]
- run the command [sudo systemctl enable --now cloudflared-mysql]
