# Ansible Lab -- EC2 Setup

This practical explains how to install Ansible on one Ubuntu EC2
instance and connect it to two other Ubuntu EC2 instances.

## 1. Launch 3 EC2 instances

Create **3 Ubuntu EC2 instances** in AWS.

While launching the instances, set **Number of instances = 3**.

Use these names:

  Instance name          Purpose
  ---------------------- --------------------------------------
  `ansible-controller`   Control node -- install Ansible here
  `serverA`              Managed node
  `serverB`              Managed node

Make sure all three instances are in the same VPC and can communicate
using their **private IP addresses**.

In the security group, allow **SSH (TCP port 22)** from the controller
to both managed servers. Do not open SSH to everyone for this lab.

## 2. Prepare serverA and serverB

Perform these steps on **both `serverA` and `serverB`**.

### Remove the cloud-init SSH settings file

``` bash
sudo rm -f /etc/ssh/sshd_config.d/60-cloudimg-settings.conf
```

### Restart SSH

``` bash
sudo systemctl restart sshd
```

### Set a password for the Ubuntu user

``` bash
sudo passwd ubuntu
```

Set and remember the password. You will use it when copying the SSH key
from the controller.

## 3. Install Ansible on ansible-controller

Connect to the `ansible-controller` instance and run:

``` bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible
```

Check the installation:

``` bash
ansible --version
```

## 4. Configure SSH key authentication

Run these commands on **ansible-controller**.

Generate an SSH key:

``` bash
ssh-keygen
```

Press Enter to accept the default options.

Copy the public key to `serverA` using its **private IP address**:

``` bash
ssh-copy-id ubuntu@SERVERA_PRIVATE_IP
```

Copy the public key to `serverB` using its **private IP address**:

``` bash
ssh-copy-id ubuntu@SERVERB_PRIVATE_IP
```

Replace `SERVERA_PRIVATE_IP` and `SERVERB_PRIVATE_IP` with the actual
**private IP addresses** shown in the EC2 instance details. Do not use
the public IP addresses for these commands.

Enter the Ubuntu password when prompted.

## 5. Create the inventory file

On `ansible-controller`, create the file:

``` bash
vim inventory.ini
```

Add the following lines. Use the **private IP addresses** of `serverA`
and `serverB`:

``` ini
ServerA ansible_host=SERVERA_PRIVATE_IP
ServerB ansible_host=SERVERB_PRIVATE_IP
```

Replace both placeholders with the actual private IP addresses of your
EC2 instances. Do not use public IP addresses.

Save and exit Vim by pressing `Esc`, typing `:wq`, and pressing Enter.

## 6. Test Ansible connectivity

Run this **single ad-hoc command** on `ansible-controller`:

``` bash
ansible all -i inventory.ini -m ping
```

If the setup is correct, both servers should return `SUCCESS` and
`pong`.

## Lab completion

Your lab is complete when the Ansible ping command successfully connects
to both `serverA` and `serverB`.

**Remember:** - Install Ansible only on `ansible-controller`. - Run the
SSH preparation commands on `serverA` and `serverB`. - Use the **private
IP addresses** in both `ssh-copy-id` commands and `inventory.ini`. -
Never share or upload your private SSH key to GitHub.
