# Roadmap

uc-node 0.4.0 gives uc-controller a safe channel to a node and writes its inventory entry, and nothing more. The items below keep it that way: each either removes a difference between the two platforms, removes a copy of something, or covers a case the 14 December 2026 run did not.

## Next

### One way to install Python

The SSH platform installs Python 3 and sudo with robertdebock.bootstrap. The Incus platform still runs a hard-coded `apt-get install python3` through `incus exec`, so it covers the Debian family only. Run robertdebock.bootstrap on the Incus platform too, through the `community.general.incus` connection, so both platforms install the same way.

### One password in one place

The initial user's sudo password exists twice: hashed in `~/.secrets/uc/initial.hash`, which uc-node puts on the node, and in clear in uc-controller's fleet batch file, which the admitted group becomes root with. Nothing checks that they agree. On 14 December 2026 they did not, and admission failed with "Incorrect sudo password" until the node's password was reset by hand. Keep the password once, in uc-controller's secrets, and have uc-node hash it at run time, so the two cannot drift. Settle it together with uc-controller's matching item.

### Check the SSH agent before a run

A key added with `ssh-add -t` expires part way through a long session, and the agent then refuses to sign: "agent refused operation". At the start of `node ssh`, check that the agent can sign with the controller's key, and say how to reload it, before anything changes on the node.

### An end-to-end test

The 14 December 2026 run was manual: an Incus node, then a Debian 13 container set up like a fresh server for the SSH platform, a rerun as `initial`, then the handover ping. Script it, or write it as a Molecule scenario on Incus like steelcj.caddy's, so a change to `node` or `ssh.yml` is tested the same way every time.

### Tag steelcj.foomuuri

`requirements.yml` pins `steelcj.foomuuri` to a commit, because the role has no release yet. Tag the repository, for example `0.1.2`, and pin the tag instead.

## Upstream

### Raise the cloud-init and Foomuuri ordering cycle

On Debian 13, cloud-init 25 and Foomuuri form a systemd ordering cycle at boot: `foomuuri.service` and `foomuuri-boot.service` keep systemd's default dependencies, so they are ordered after `sysinit.target`, while `cloud-init-network.service` is ordered before it, and systemd breaks the cycle by deleting one job. uc-node 0.4 avoids it by turning cloud-init off after first contact, because Ansible configures the node from then on. Raise the cycle with Foomuuri upstream, and in steelcj.foomuuri, for example so `foomuuri-boot.service` does not take the default dependencies.

### Raise AuthorizedKeysCommand none with robertdebock.openssh

The role's templates always write `AuthorizedKeysCommand {{ openssh_authorized_keys_command }}`, with `none` as the default. sshd 10 does not read `none` as unset, and logs "AuthorizedKeysCommand path is not absolute" whenever no key matches. `ssh.yml` sets it to `/usr/bin/true`. Ask the role to leave the line out when the value is `none`, then remove the workaround.

### Raise the Debian family's SSH service name with robertdebock.openssh

robertdebock.openssh 5.1.0 falls back to `sshd` for releases it does not list, Debian 13 and Linux Mint 22.3 included. On the Debian family the unit is `ssh.service`. `ssh.yml` sets `openssh_service` for the Debian family. Ask the role to choose `ssh` for the whole Debian family, then remove the workaround.

## Later

### Distributions beyond Debian

The SSH platform's roles support the RHEL family, and `ssh.yml` already puts `initial` in `wheel` there, but it has only run on Debian 13. Run it on Rocky Linux, and on a Linux Mint desktop, before saying either works.

### WireGuard for nodes on the internet

`UC_SSH_SOURCES` limits SSH to the controller's network, which suits a LAN or the Incus bridge. A node reached over the internet should never have SSH open to it: give uc-controller a WireGuard channel to such a node, and allow SSH only through it.

### Change the SSH port after first contact

SSH stays on port 22. `steelcj.foomuuri` allows only `foomuuri_ssh_port`, and runs before robertdebock.openssh, so changing the port in the same run would lock the controller out. The smallest safe approach found so far is to open the port in use as an extra `foomuuri_services` entry for the run that moves the port, so the firewall accepts both until sshd has moved. Settle it together with uc-controller's "Change the SSH port at onboard".

### A passphrase and a key of its own for each node's initial user

`initial` gets one password and the controller's key, the same for every node until normalize removes `initial`. Generate a passphrase per node, and an `initial` key that is thrown away once normalize has removed the account. Settle it after "One password in one place".

### Decide which provider agents may stay on a raw node

uc-node turns cloud-init off after first contact. Other provider agents, such as `qemu-guest-agent`, are left as they are. Decide which may remain, and what uc-node does with the others.

### Check the firewall zones on hosts with more than one interface

An Incus container has one interface. A VPS may have a public interface, a private network and IPv6. Check that Foomuuri's zones match the interfaces such a host really has, and that `UC_SSH_SOURCES` and its rules cover IPv6.

### Read host key fingerprints from the provider's API

`node ssh` pins the host key once, against the fingerprint the operator reads at the node's console. Where a provider's API reports a server's host keys, or its console output, read the fingerprint from there and refuse a key that differs, so the out-of-band check no longer depends on a person at the console.

### Order hosts through a provider's API

The SSH platform adopts a host ordered by hand. A provider whose API passes the Universal Cake metrics could have a platform of its own that orders the host, for example with the `hetzner.hcloud` collection, and then runs `ssh.yml`.

### Watch the node script's growth

`node` gained a rerun path, as `initial` once root is refused, and builds the sources list as JSON in shell. Each was needed, and together they are where the next layer of complexity would start. Leave them as they are unless they cause trouble, and prefer moving logic into `ssh.yml` over adding it to `node`.
