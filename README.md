This repository contains patches and GitHub Actions that produce RPMs patched
or built specifically for thinstation-ng.

Published repository layout:

    https://thinstation.github.io/thinstation-rpms/<thinstation-version>/<arch>/

ThinStation publishes the following repositories:

| ThinStation | Fedora base | x86_64 | aarch64 |
| --- | --- | --- | --- |
| 7.4 | 44 | `7.4/x86_64/` | `7.4/aarch64/` |
| 7.5 | 45 | `7.5/x86_64/` | `7.5/aarch64/` |

Both feeds build the ThinStation BusyBox variants from their own Fedora
release's SRPM, and build gtkdialog and the ThinStation PAM module in that
release's container. On x86_64, both also rebuild `gnome-themes-extra`,
`adwaita-gtk2-theme`, and `highcontrast-icon-theme` from the last Fedora 43
SRPM. Fedora retired that source package after Fedora 43. The x86 iPXE
packages are built once on Fedora 45 and shared between the two feeds.

Older ThinStation release repositories remain x86_64-only.

The ThinStation 7.4 and 7.5 x86_64 feeds also publish a temporary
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

The 7.5 feed alone includes [ts-persist](https://github.com/Doncuppjr/ts-persist)
on both native architectures. Fedora 45 builds the checksum-pinned release
with its locked Cargo dependencies. Rebuild with `bash scripts/build-ts-persist`
in a Fedora 45 container with the tools listed in the workflow. The matching
source RPM, including vendored crates, is published under `7.5/source/`.
