# Changelog

All notable changes to uc-node are recorded here. This is the repository-level changelog: it records what each tagged release contained and why. Documents with front matter also carry their own changelog, for changes inside that document.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this repository follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Versions track the `VERSION` file and the git tags. Dates are ISO 8601. Changes not yet released are listed under Unreleased, and `scripts/cut-release.py` turns that section into the next version's.

## [Unreleased]

## [0.4.2] - 2026-12-17

* Final commit to old version

## [0.4.1] - 2026-12-14

To be released as 0.4.1. A cleanup of what 0.4.0 shipped by mistake: the rewrite removed `.gitignore` along with 0.3.1's files, so files it had kept out of the repository were committed and went into the 0.4.0 archive. The code is unchanged.

### Fixed

- `.gitignore` is back, as it was in 0.3.1, keeping out `.ansible/`, `dist/`, `__pycache__/`, `.ruff_cache/`, `*.retry` and `resume.txt`.
- The release archive holds uc-node's own files again. 0.4.0's archive also held the community.general collection that `ansible-galaxy` had installed in `.ansible/`, the archives of earlier releases in `dist/`, compiled Python files from 0.3.1's plugins and tests, and `resume.txt`.

### Removed

- From the repository, not from disk: `.ansible/`, `dist/`, `resume.txt`, and the `__pycache__/` folders left in `plugins/` and `tests/`.
- The session records in `en/docs/sessions/`, which describe how 0.3 was built. They remain in the history and in the 0.3.1 release.

## [0.4.0] - 2026-12-14

A rewrite. uc-node now does one thing: it gives uc-controller a safe channel to a node that already exists, an Incus instance or an SSH host, and writes the inventory entry that names it. Writing the entry is the handover. The hostname, users beyond the initial one, hardening and verification move to uc-controller. 0.4.0 cannot read 0.3.1's node definitions, batches or candidates, and has no upgrade path from them. Nodes that 0.3.1 built and uc-controller admitted are unaffected, because uc-controller reaches them the same way.

### Added

- `node`, one script for both platforms: `node incus <name> [image]` and `node ssh <name> <address> [first-contact-user]`. It is configured through `UC_INVENTORY`, `UC_SSH_SOURCES`, `UC_INITIAL_USER`, `UC_PUBKEY` and `UC_PASSWORD_HASH`, and checks the client inventory, the controller's key pair, the password hash and the roles before it touches a node.
- `ssh.yml`, the SSH platform in one playbook. It calls robertdebock.bootstrap for Python 3 and sudo, robertdebock.users for the initial user, steelcj.foomuuri for the firewall and robertdebock.openssh for key-only SSH with root refused, with the settings 0.3.1 used.
- One inventory entry per node, `<client inventory>/nodes/<name>.yml`, a complete inventory that uc-controller reads with `-i <client inventory>/nodes/`. The entry names the Python interpreter and never holds the sudo password, which is uc-controller's secret, given as `ansible_become_password`.
- Host key pinning on the SSH platform: the node's ED25519 key is compared once with the fingerprint at the node's console, and saved under the node's name in `<client inventory>/known_hosts.d/`. Every later connection uses strict host key checking against it.
- The handover check: `node` ends with `ansible -m ping` through the entry it wrote, without become, and on the SSH platform checks that root is refused.
- On the SSH platform, a login as the initial user with the controller's key before the firewall goes up, and a new login through the firewall once its rules are loaded. If the login through the firewall fails, the firewall is taken down and the run stops, so a failed step never leaves the node unreachable.
- Reruns on the SSH platform: once the initial user can log in with the controller's key, `node` connects as that user and asks for its sudo password, since root is refused after the first run.
- `ansible.cfg`, which `node` uses from any directory, with `roles_path` set to `~/.ansible/roles`, where `ansible-galaxy install -r requirements.yml` puts the roles.

### Changed

- The firewall on the SSH platform is the same steelcj.foomuuri `10-base` fragment, accepting SSH from `UC_SSH_SOURCES` only. `node` and `ssh.yml` refuse an empty list, which the role would read as any address.
- cloud-init, where a node has it, is turned off after first contact, because Ansible configures the node from then on. This also avoids its systemd ordering cycle with Foomuuri on Debian 13, without a reboot or a boot check.
- The Incus platform launches the instance, waits for it, installs Python 3 if it is missing, and writes an entry with the `community.general.incus` connection. The Incus API is the channel, so the instance gets no SSH, key or firewall.
- The initial user's sudo password hash is one file, `~/.secrets/uc/initial.hash` by default, from `mkpasswd -m yescrypt`, in place of build batches.
- The README describes the interface a node must provide and a run from start to finish on flow, from first setup to both nodes checked from uc-controller.

### Removed

- `build.yml`, `platforms/`, `tasks/`, `templates/` and `inventory/`: the build, the platform plays and their configuration.
- `scripts/build`, `scripts/new-node` and `scripts/new-batch`, node definitions in `intake/`, and build batches.
- The confirmation, `/var/lib/raw-node/confirmation.yml`, and its check with uc-controller's `check_raw_confirmation.py`. uc-controller measures the node itself.
- Candidates in `<client inventory>/candidates/`, the ownership marker `/etc/uc-raw-node/owner`, and the rejection log with `plugins/callback/uc_reject.py`.
- `plugins/lookup/uc_secret.py`.
- The hostname and fully qualified domain name, the reboot and the check for a systemd ordering cycle after it, which belong to uc-controller.
- robertdebock.hostname and robertdebock.epel.
- `tests/`, which tested the removed scripts, plugins and plays.
- The guides 0 to 4 and Add a New Platform, which describe 0.3.1.

## [0.3.1] - 2026-12-01

### Changed

- The egress test expects uc-controller's checker to report RN-ACC-07, a sudoers rule with `NOPASSWD`, as a note rather than a fail, as it does from uc-controller's change to report it. A build no longer stops on such a rule, such as those Linux Mint ships in `/etc/sudoers.d/`.

## [0.3.0] - 2026-11-30

- robertdebock.openssh 5.1.0 falls back to the `sshd` service on releases it does not list, such as Linux Mint 22.3. The build sets `openssh_service` to `ssh` on the Debian family.
To be released as 0.3.0. 0.3.0 cannot read 0.2.0's node definitions, and has no upgrade path from it: start from [Set Up a Client](en/docs/guides/0-set-up-a-client.md).

### Added

- Build batches: `scripts/new-batch <batch>` writes `~/.secrets/uc/build/batches/<batch>.yml`, mode `0600`, with the hashes of the root password and the batch password, from passwords typed at the terminal and hashed by `openssl` on its standard input. The batch password itself goes to uc-controller, and uc-node never holds it.
- `plugins/lookup/uc_secret.py`, a copy of uc-controller's lookup rooted at `~/.secrets/uc/build`, with the override `UC_NODE_SECRETS_DIR`. It is the only way the build reads a secret.
- `scripts/build <client inventory> <fqdn>`, which runs `build.yml` with the node definition from `intake/` and `uc_client_inventory`.
- The confirmation: after the reboot, the build measures every field of raw node contract 0.3.1 on the node, writes `/var/lib/raw-node/confirmation.yml` (RN-REP-01), with `sudo` measured by `sudo -l -U`, so a rule naming the user counts as well as a group, reads it back through the platform, and checks it with uc-controller's `check_raw_confirmation.py` when `UC_CONTROLLER` is set, failing on anything but pass.
- The candidate: the build writes `<client inventory>/candidates/<fqdn>.yml`, with the fields of the raw node handoff design, and prints the ED25519 fingerprint and the command to compare it at the console.
- Rejections: `plugins/callback/uc_reject.py` writes one entry to the client log, `logs/rejected/` beside the client inventory, when the build cannot secure a node, and removes the node's candidate.
- `tests/`, run with `python3 tests/run_tests.py`: the lookup, `new-batch`, `new-node`, `scripts/build`, the check play, the templates, and the rejection callback.
- The guides Set Up a Client and Hand Over to the Fleet. Hand Over to the Fleet admits with uc-controller 0.2.0's `admit_from_candidates=true`.

### Changed

- Node definitions live in the client inventory's `intake/`, mode `0644`, without secrets, and name their batch in the new required field `raw_node_batch`. `root_password_hash` and `initial_password_hash` are read from the batch, and the build refuses a node definition that still holds either.
- The check play refuses a node definition whose file in `intake/` sets a field outside `node_required_fields`, the new `node_optional_fields` and the platform's `required_fields`, naming it, and `scripts/new-node` refuses a defaults file with a setting it does not offer.
- The check play requires `uc_client_inventory`, refuses a node definition that is not in its `intake/`, checks `raw_node_batch`, and reads the batch once, so a missing or badly protected batch file stops the build before anything is created.
- `scripts/new-node <client inventory>` reads `intake/defaults.yml`, refuses one that holds a hash, asks for the batch, and no longer asks for passwords.
- `intake/defaults.yml` names the initial user `initial_username`, as a node definition does, in place of `initial_user`.
- `scripts/new-node` says when `intake/defaults.yml` is missing, and offers no key then instead of `~/.ssh/id_ed25519.pub`. Its client domain question gives an example, and asks again when the domain does not match the client's folder. Its key question says it takes a key line or a path. It no longer prints the build command.
- Batch names in messages and guides are `raw-YYYY-MM-DD-NN` with the day's date: `raw-1970-01-01-NN` is reserved for documents and tests.
- A second build changes the reboot, the confirmation and the candidate.
- The guides 1 to 3, the guide to adding a platform, and the README describe the client inventory, `scripts/build` and batches.

### Fixed

- The ssh platform's first build no longer depends on a key ssh will not offer. Guide 3 had root's personal key installed when the host is ordered, and said ssh offers the default key files beside the key `~/.ssh/config` names. It does not: once an entry names a key for the address, ssh offers that key alone. Guide 3 now installs the client's key for root, and the build's message when both logins are refused, the comment in `platforms/ssh/create.yml`, `CLAUDE.md`, Add a New Platform and the PerSourcePenalties known issue say how ssh chooses. No ssh build had run with the old order.

### Removed

- Every use of `~/.secrets/uc-raw/` from the code.
- The ssh guide's paths for an existing node and a node made by an earlier version: nothing runs 0.2.0.

## [0.2.0] - 2026-11-24

### Added

- The `ssh` platform: uc-node builds a raw node on any Debian 13 host reached over SSH, such as a VPS, as well as on the local Incus host. A host is adopted on its first build with `-e uc_raw_node_adopt=true`, which writes the ownership marker `/etc/uc-raw-node/owner`. Every other build refuses a host without the marker, before any change.
- Platforms as data and directories: `inventory/group_vars/all/platforms.yml` lists each platform and the node definition fields it requires, and each platform's plays are in `platforms/<platform>/`.
- A check of the node definition before anything is created or changed: required fields, `client_domain`, `node_label`, `platform`, `node_address`, the length of the Incus instance name, and node definitions that still use `hostname`, set a calculated name, or set a connection variable the create play sets.
- On the ssh platform, every login is tried once and never retried, with `IdentitiesOnly=yes` and strict host key checking, since repeated failed logins make OpenSSH 10 block the controller's address. When both logins are refused, the build shows the `~/.ssh/config` entry the node needs.
- On the ssh platform, sshd drop-ins that set an option the contract controls are removed, cloud-init is kept away from the hostname and disabled after the first boot, and root's `authorized_keys` is emptied once the contract connection has worked.
- A boot wait with a timeout on every platform, which shows the jobs the node is waiting for instead of hanging, and a check after the reboot that fails if systemd found an ordering cycle.
- `scripts/new-node` asks for the node label and the platform, and for the ssh platform the node's address, asks for confirmation when `ssh_sources` limits SSH, and prints the `~/.ssh/config` entry the node needs.
- The guide Build a Node on an SSH Host, for a fresh install and for an existing node, with troubleshooting by error message.

### Changed

- Nodes are named from `client_domain` and `node_label`: the hostname is the label, the fully qualified domain name is `<node_label>.<client_domain>`, and the node definition is named `<node_label>.<client_domain>.yml`. `hostname -f` on the node returns the fully qualified domain name.
- The configuration moved from `group_vars/` to `inventory/group_vars/`, so the platform plays `build.yml` imports load it too.
- The reboot uses `ansible.builtin.reboot`, which fails if the boot ID did not change, instead of `robertdebock.reboot`, which reported changed without rebooting.
- `AuthorizedKeysCommand` is set to `/usr/bin/true`, so sshd stops logging that its path is not absolute.
- The README, the guides and the ROADMAP describe the controller as it is now, and the guide to adding a platform uses the ssh platform as its worked example.

### Removed

- `robertdebock.reboot`, and `group_vars/all/reboot.yml`.
- The notes from running the build against a VPS by hand, now part of the ssh guide, and a second copy of the guide to adding a platform.

### Fixed

- The Incus build, which still used `node_name` after naming moved to `client_domain` and `node_label`.

## [0.1.0] - 2026-11-23

### Added

- The build, its configuration and its guides, brought over from the earlier repository, which was retired.

## [0.0.2] - 2026-11-23

### Added

- The controller's files.

## [0.0.1] - 2026-11-23

### Added

- The repository, created from the uc-repo template.
