### Using Ubuntu WSL instance on desktop

#### convert ubuntu nftables to iptables
`sudo update-alternatives --set iptables /usr/sbin/iptables-legacy`

`sudo update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy`

#### add user to docker group
`sudo usermod -aG docker ${USER}`

#### start docker daemon 
`sudo dockerd`

#### verify you can run docker commands
`docker run hello-world`

***

### Terraform!
#### initialize terraform 
`terraform init` 

#### apply the main.tf file in current working directory
`terraform apply`