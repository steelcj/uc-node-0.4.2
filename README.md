# uc-node

uc-node gives uc-controller a safe channel to a node that already exists, an Incus instance or an SSH host, and writes the inventory entry that names it. Writing the entry is the handover. Everything else, the hostname, users beyond the initial one, hardening and verification, is uc-controller's job. uc-ventoy is a separate producer: it builds nodes at install time and hands them to uc-controller on its own.

## What a node needs before Ansible may configure it

| Requirement | Incus | SSH |
| :-- | :-- | :-- |
| The controller can reach the node | The Incus API, through `incus exec` | SSH to the node's address |
| The controller knows it reached the right node | The Incus host names the instance | The host key, pinned once against the console fingerprint |
| Ansible modules can run | Python 3 | Python 3 |
| The controller can become root | It connects as root | The initial user, in `sudo`, with a password sudo asks for |
| Only the controller's network reaches the channel | No network service is needed | steelcj.foomuuri's `10-base`: SSH from `UC_SSH_SOURCES` only |
| Nobody else gets in the same way | No network service is needed | Key-only SSH, the controller's key only, root login refused |

That is the whole interface. There is nothing on the node to read back: the check is that the controller's own entry works.

Over the internet, the channel will be WireGuard, later, so SSH is never open to the internet.

## Run it from start to finish

This builds two nodes for vishpala.com on flow: an Incus node, and an SSH node on a second container set up like a fresh server.

`UC_SSH_SOURCES` must include the address the node sees the controller connect from. Containers on the Incus bridge see flow at 10.119.134.1, so the run below uses `10.119.134.0/24`. With your LAN's network instead, the firewall would shut the controller out, and the playbook would take the firewall back down and stop.

### Once, on flow

Install the firewall role, and write the initial user's sudo password hash. `mkpasswd` asks for the batch password for `initial` and writes only its hash.

```sh
. ~/.venvs/ansible/current/bin/activate
cd ~/areas/development/uc-raw
ansible-galaxy install -r requirements.yml
ls ~/.ansible/roles/    # robertdebock.bootstrap, .users, .openssh, steelcj.foomuuri

sudo apt install -y whois
mkdir -p ~/.secrets/uc && chmod 700 ~/.secrets/uc
mkpasswd -m yescrypt > ~/.secrets/uc/initial.hash
chmod 600 ~/.secrets/uc/initial.hash
```

Make the controller's key pair. uc-node uses `~/.ssh/uc_controller` unless `UC_PUBKEY` names another key.

```sh
ssh-keygen -t ed25519 -f ~/.ssh/uc_controller -C "uc-controller"
```

### Each session

A new shell needs the virtual environment, the checkout and the key in the agent. The playbook's logins cannot ask for a passphrase, and the key expires from the agent after four hours.

```sh
. ~/.venvs/ansible/current/bin/activate
cd ~/areas/development/uc-raw
ssh-add -t 4h ~/.ssh/uc_controller
export UC_INVENTORY=~/clients/vishpala.com/inventory
mkdir -p "$UC_INVENTORY"
export UC_SSH_SOURCES=10.119.134.0/24    # the Incus bridge; your LAN would be 192.168.1.0/24
```

`ssh-add` prints:

```text
Enter passphrase for /home/initial/.ssh/uc_controller:
Identity added: /home/initial/.ssh/uc_controller (uc-controller)
Lifetime set to 14400 seconds
```

### Incus node

```sh
./node incus dev-vishpala-com
```

It ends with:

```text
dev-vishpala-com | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
handed over: /home/initial/clients/vishpala.com/inventory/nodes/dev-vishpala-com.yml
```

The entry it wrote:

```sh
cat "$UC_INVENTORY/nodes/dev-vishpala-com.yml"
```

```yaml
# Written by uc-node. The Incus API is the channel: no network, key, sshd or
# firewall needed.
all:
  hosts:
    dev-vishpala-com:
      ansible_connection: community.general.incus
      ansible_host: dev-vishpala-com
      ansible_user: root
      ansible_python_interpreter: /usr/bin/python3
```

### A fresh SSH host to test on

This sets up a second container the way a newly installed server arrives: sshd running, and the controller's key in root's `authorized_keys` for first contact.

```sh
incus launch images:debian/13 prod-vishpala-com
incus exec prod-vishpala-com -- sh -c 'apt-get update -qq && apt-get install -yqq openssh-server >/dev/null'
incus exec prod-vishpala-com -- mkdir -p -m 700 /root/.ssh
incus file push ~/.ssh/uc_controller.pub prod-vishpala-com/root/.ssh/authorized_keys --mode 600
incus list prod-vishpala-com -c n4    # note its 10.119.134.x address
incus exec prod-vishpala-com -- ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

The last command prints the node's host key fingerprint, the one to compare against in the next step.

### SSH node

```sh
./node ssh prod-vishpala-com <its-10.119.134.x-address>
```

The script prints the host key fingerprint and asks whether it matches. Compare it with the fingerprint from the last step, and answer `y`. The script does the rest, and ends with `handed over`.

A rerun is safe. Root is refused after the first run, so the script connects as the initial user instead, and asks for its sudo password.

### Both nodes from the controller's side

```sh
ansible -i "$UC_INVENTORY/nodes/" all -m ping
ansible -i "$UC_INVENTORY/nodes/" prod-vishpala-com -m command -a 'foomuuri list' --ask-become-pass
```

The second command shows the firewall in place. It asks for the batch password, because `initial` uses sudo with a password.

### A real machine on your LAN

Use the same steps with `UC_SSH_SOURCES=192.168.1.0/24` and the machine's own address. Skip the container setup, as long as root on that machine accepts the controller's key for first contact. Read the fingerprint at the machine's own console.

## Variables

| Variable | Default | What it holds |
| :-- | :-- | :-- |
| `UC_INVENTORY` | required | The client inventory, an existing directory |
| `UC_SSH_SOURCES` | required for `ssh` | Addresses or networks allowed to reach SSH, separated by spaces or commas |
| `UC_INITIAL_USER` | `initial` | The initial user |
| `UC_PUBKEY` | `~/.ssh/uc_controller.pub` | The controller's public key, the private key beside it |
| `UC_PASSWORD_HASH` | `~/.secrets/uc/initial.hash` | The initial user's sudo password hash, from `mkpasswd -m yescrypt` |

Each `node` command writes `$UC_INVENTORY/nodes/<name>.yml`, a complete inventory for one node, and ends with `ansible -m ping` through it. uc-controller reads the folder with `-i $UC_INVENTORY/nodes/`.

The sudo password itself is the controller's secret, given as `ansible_become_password`, and never written to the inventory.

## The order on the SSH platform

`ssh.yml` calls the same roles uc-node 0.3 uses, with the same settings.

1. Python 3 and sudo, with robertdebock.bootstrap. First contact is as root.
2. The initial user, with robertdebock.users: the controller's key as its only key, and a sudo password. Then a login check as that user.
3. cloud-init turned off, if the node has it. Ansible configures the node from here on.
4. The firewall, with steelcj.foomuuri, then a new login through it. If that login fails, the firewall is taken down and the run stops.
5. Key-only SSH with root refused, with robertdebock.openssh.

The initial user's login is proved before the firewall goes up, and again before root is refused, so a failed step never leaves the node unreachable.

## Files

| File | What it does |
| :-- | :-- |
| `node` | Builds the channel for one node and writes its entry |
| `ssh.yml` | The SSH platform |
| `ansible.cfg` | Points Ansible at `~/.ansible/roles`, where `ansible-galaxy` installs roles; `node` uses it from any directory |
| `requirements.yml` | `community.general` for the Incus connection, `ansible.posix`, and the roles: `robertdebock.bootstrap`, `robertdebock.users`, `steelcj.foomuuri`, `robertdebock.openssh` |
