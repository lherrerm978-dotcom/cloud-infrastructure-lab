
# AWS Cloud Infrastructure Lab – Network Design

## Objective
Design a secure AWS network infrastructure.

## VPC "Red privada dentro de AWS"
- Name: lab-vpc
- CIDR: 10.0.0.0/16

## Subnets

### Public Subnet "Para alojar servidores conectividad pública DMZ"
- CIDR: 10.0.1.0/24
- Internet Gateway connectivity.

### Private Subnet "Para alojar servidores que no son públicos LAN"
- CIDR: 10.0.2.0/24
- Internal resources.
- No direct internet access initially.

## Network Components
- Internet Gateway
- Public Route Table
- Private Route Table
- Security Groups "Firewall"

## Security
- Restrict SSH and RDP access.
- Apply least privilege.
- Keep internal resources private.

## Future Improvements
- NAT Gateway. (Más adelante ya que tiene costos)
- Multi-AZ architecture.
- Site-to-Site VPN.
- Terraform deployment.

## Status
Initial network design.

## Security Groups

### Public Security Group (Permitimos conexión SSH solo desde mi ip pública al servidor)
- Name: public-sg
- Allow SSH (port 22) only from trusted IP addresses.
- Default outbound traffic allowed.

### Private Security Group
- Name: private-sg
- No inbound access initially.
- Default outbound traffic allowed.

### Security principles
- Restrict inbound access.
- Avoid exposing management ports to the internet.
- Apply least privilege.

## EC2 Windows Server Deployment

- Instance name: lab-windows-ec2
- Operating System: Windows Server 2022
- Instance type: t3.medium
- VPC: lab-vpc
- Subnet: public-subnet
- Security Group: windows-sg
- Access: RDP (port 3389)
- Storage: 30 GiB gp3

### Objective
Deploy and manage a Windows Server
instance in AWS.

EC2 Linux Deployment

Instance name: lab-linux-ec2

Operating System: Amazon Linux 2023

Instance type: t3.micro

VPC: lab-vpc

Subnet: public-subnet

Security Group: public-sg

Access: SSH (port 22)

Authentication: SSH key pair (lab-keypair)

Storage: 8 GiB gp3

Objective

Deploy and manage a Linux virtual machine in a public AWS subnet.

Administration

Connect remotely using SSH and PuTTY.

Identify the operating system and system resources.

Update packages using DNF.

Practice basic Linux system administration.****

## Secure Remote Access

### Linux – SSH
- Protocol: SSH
- Port: TCP 22
- Security Group: public-sg
- Source: Trusted IP only
- Authentication: SSH key pair
- User: ec2-user

### Windows – RDP
- Protocol: RDP
- Port: TCP 3389
- Security Group: windows-sg
- Source: Trusted IP only
- Authentication: Administrator password
- Password retrieval: AWS EC2 key pair

### Security Best Practices
- Restrict administrative access to trusted IP addresses.
- Never expose SSH or RDP to the entire internet.
- Protect private SSH keys.
- Use strong passwords.
- Apply regular security updates.
- Consider AWS Systems Manager Session Manager.

### Status
SSH and RDP access configured with restricted source IP addresses.
