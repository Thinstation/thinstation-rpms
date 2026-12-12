This repository contains patches and GitHub Actions that produce RPMs patched
or built specifically for thinstation-ng.

Published repository layout:

    https://thinstation.github.io/thinstation-rpms/<thinstation-version>/<arch>/

ThinStation 7.4 publishes separate repositories for each Fedora base:

| Fedora base | x86_64 | aarch64 |
| --- | --- | --- |
| 44 | `7.4/x86_64/` | `7.4/aarch64/` |
| 45 | `7.4/fedora45/x86_64/` | `7.4/fedora45/aarch64/` |

Both feeds build the ThinStation BusyBox variants from their own Fedora
release's SRPM, and build gtkdialog and the ThinStation PAM module in that
release's container. On x86_64, both also rebuild `gnome-themes-extra`,
`adwaita-gtk2-theme`, and `highcontrast-icon-theme` from the last Fedora 43
SRPM. Fedora retired that source package after Fedora 43. The x86 iPXE
packages are built once on Fedora 45 and shared between the two feeds.

Older ThinStation release repositories remain x86_64-only.

Each ThinStation 7.4 x86_64 feed also publishes a temporary
`grub2-pc-modules` rebuild for the BIOS initrd placement fix in
[rhboot/grub2 PR #221](https://github.com/rhboot/grub2/pull/221). The
`.thinstation.1` release satisfies the stock Fedora GRUB dependencies for
the same build. Fedora continues to supply the EFI and Secure Boot packages.

To rebuild on x86_64 Fedora 44 or 45, install the tools listed in the workflow's
GRUB job and run `bash scripts/build-grub2-pc-modules repo` in a build
container or chroot. The script installs the SRPM build dependencies.
If ThinStation moves to a newer Fedora GRUB release before the fix ships,
refresh the SRPM pin and rebase the patches against that release. Remove
the GRUB job and patches once ThinStation's Fedora package contains the fix.
