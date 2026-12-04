# Ubuntu 26.04 Packer Template

Builds a pinned Ubuntu Server template for Proxmox using Packer.

This repo is part of the standalone `packer-*` series: it owns template build inputs and the Proxmox template artifact, but it does not deploy long-lived VMs. Instance deployment belongs in separate `tofu-*` repos.

## Runtime Contract

| Requirement | Value |
| --- | --- |
| Builder | Packer `proxmox-iso` |
| Ubuntu ISO | `ubuntu-26.04.1-live-server-amd64.iso` |
| ISO checksum | `sha256:cc8a95cde20f6ced61a322420de00f10cc3c90ced545daa46cb9c1a117f1d927` |
| Proxmox artifact | VM template |
| Template name | `ubuntu-26-04-1-template` |
| Template disk | `20G` raw on `local` |
| Template memory | `2048` MB |
| Template CPU | `2` cores |
| Template CPU type | `host` |
| Network | `vmbr0`, DHCP |
| Cloud-init | enabled on Proxmox `local` storage |
| Clone initialization | clean cloud-init state, unique machine and SSH host keys, automatic root filesystem growth |
| Container runtime | Docker Engine from Docker apt repo when `install_docker = true`, unpinned at template build time |
| Build tooling | Packer CLI from HashiCorp apt repo when `install_packer = true`, unpinned at template build time |
| Object storage tooling | MinIO Client `mc` `RELEASE.2026-09-06T02-44-40Z` from the official AIStor binary archive with SHA-256 verification when `install_minio_client = true` |
| Local Kubernetes tooling | k3d from the latest GitHub release when `install_k3d = true`, unpinned at template build time |
| UDS tooling | Installed on UDS guests by `tofu-proxmox` cloud-init; excluded from new template builds |

Packer downloads the pinned Ubuntu installer ISO, uploads/uses it through Proxmox, serves the checked-in autoinstall seed files, installs Ubuntu into a temporary VM, runs provisioning, and converts the result to a reusable Proxmox template.

## Versioning

`version.txt` is the local release tag source. The upstream dependency pin is `ubuntu_version` in `ubuntu.pkr.hcl`.

`upver.yaml` links both so upstream Ubuntu ISO changes can produce sequence release tags such as:

```text
26.04.1-0
26.04.1-1
26.04.2-0
```

Container-style release tags should still be normalized with one leading `v` when git tags are created, for example `v26.04.1-0`.

## Renovate

`renovate.json` is optional but useful as a point-release notifier for the Ubuntu 26.04 release directory. It watches the live-server ISO filename and can open a PR when media such as `26.04.2` appears.

Renovate does not update `ubuntu_iso_checksum` in this repo. When Renovate updates `ubuntu_version`, update the checksum from Ubuntu's `SHA256SUMS` file before building. The manual checksum process is documented in docs/ubuntu-iso-checksum.md. If that manual checksum step becomes noisy, remove Renovate or replace it with a small checksum-aware updater.

## Local Configuration

Create a local variable file from the example:

```bash
cp ubuntu.pkrvars.hcl.example ubuntu.pkrvars.hcl
```

Then fill in Proxmox connection details:

```hcl
proxmox_url      = "https://YOUR-PROXMOX-IP:8006/api2/json"
proxmox_username = "root@pam"
proxmox_password = "your-password"
proxmox_node     = "your-node-name"
```

`ubuntu.pkrvars.hcl` is ignored because it usually contains secrets. Prefer Proxmox API tokens over root passwords when this template is next revised.

## Network Notes

Packer should let Proxmox assign VM MAC addresses dynamically. Do not pin a MAC in the template builder config because that value can persist into cloned VMs and cause network conflicts.

## Troubleshooting Notes

Detailed notes from debugging the Proxmox/Packer build path are in docs/proxmox-packer-build-notes.md.

## Operational Guide

Run these commands inside the `packer-ubuntu-2604` directory.

```bash
make validate
make build
```

Other useful targets:

```bash
make test
make fmt
make clean
```

`make test` aliases `make validate` because `make build` talks to Proxmox and creates/replaces infrastructure artifacts.

The built template records the packer project version at `/etc/packer-ubuntu-2604/version.txt`. Check a cloned VM with `cat /etc/packer-ubuntu-2604/version.txt`.

## Autoinstall

The checked-in `user-data` file configures the Ubuntu autoinstall. It installs OpenSSH, the QEMU guest agent, and `make`, then enables cloud-init support for cloned VMs. It also installs `growpart`, enables the SSH socket, and persists automatic root partition and filesystem growth. The final Packer provisioner clears cloud-init state, resets the machine ID, and removes SSH host keys so every clone performs a clean first boot with unique identity and host keys. It also removes Subiquity's cloud-init networking disable files and installer Netplan YAML so clones use Proxmox cloud-init network data. The installer's temporary Netplan file uses DHCP without fixed public DNS servers and is written with mode 0600. These cleanup steps do not apply a network change to the running build VM; fresh clones need explicit network data such as `ipconfig0: ip=dhcp` (provided by `tofu-proxmox`). Generic images contain no homelab resolver addresses. Existing templates must be rebuilt to receive this fix; existing VMs are not repaired automatically. Packer provisioning installs k3d from its latest GitHub release when `install_k3d = true`, and the pinned MinIO Client `mc` binary from MinIO's official AIStor archive with SHA-256 verification when `install_minio_client = true`. It installs Docker Engine, Buildx, and the Compose plugin from Docker's apt repo when `install_docker = true`, enables Docker and containerd at boot, and runs `docker version` as a build-time smoke test so cloned VMs are ready for compose-backed services. Set `install_docker = false`, `install_packer = false`, `install_minio_client = false`, or `install_k3d = false` in `ubuntu.pkrvars.hcl` to build a smaller base template without those tools.

The default installer identity is only for the template build path. Review users, SSH keys, and password settings before treating this as a production baseline.

## Release versioning

Upver proposes `<Ubuntu version>-<revision>` in a release PR. Ordinary main
pushes compute the proposal from main's version and changelog, so updating an
open release PR keeps the same proposed revision. A version value change on
main creates its `v`-prefixed git tag; whitespace-only changes to `version.txt`
follow the ordinary upver PR path instead of publishing the same tag again.

Tag creation can be retried when the existing tag points to the same commit.
An existing tag at a different commit fails explicitly and is never moved.
For the newline-only `26.04.1-6` failure, leave `v26.04.1-6` unchanged, push the
workflow fix, and merge the next upver proposal (`26.04.1-7`). Rerunning the
old workflow run alone still uses its old workflow code. Packer builds remain
operator actions; tagging does not rebuild the Proxmox template.

## Out Of Scope

This repo should not contain OpenTofu/Terraform state, providers, plans, or VM deployment resources. Clone/deploy logic for specific services should live in a future `tofu-*` repo.

UDS CLI installation belongs to the UDS VM profile in `tofu-proxmox`. Remove the
retired `install_uds_cli` input from local Packer variable files. Rebuild the
template to remove its baked-in CLI from future clones; existing templates and
guests retain their installed copy. The UDS VM bootstrap installs the current
release even when cloning an older template.
