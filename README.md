This repository contains patches and GitHub Actions that produce RPMs patched
or built specifically for thinstation-ng.

Published repository layout:

    https://thinstation.github.io/thinstation-rpms/<thinstation-version>/<arch>/

For ThinStation 7.4 the builder publishes both:

    7.4/x86_64/
    7.4/aarch64/

The 7.4 repositories contain the ThinStation BusyBox variants and gtkdialog.
The gtkdialog RPM is built from the pinned upstream source revision in
specs/gtkdialog.spec.

Older ThinStation release repositories remain x86_64-only.

ThinStation 7.4 x86_64 also publishes a temporary Fedora 44
`grub2-pc-modules` rebuild for the BIOS initrd placement fix in
[rhboot/grub2 PR #221](https://github.com/rhboot/grub2/pull/221). The
`.thinstation.1` release satisfies the stock Fedora GRUB dependencies for
the same build. Fedora continues to supply the EFI and Secure Boot packages.

To rebuild on x86_64 Fedora 44, install the tools listed in the workflow's
GRUB job and run `bash scripts/build-grub2-pc-modules repo` in a build
container or chroot. The script installs the SRPM build dependencies.
If ThinStation moves to a newer Fedora GRUB release before the fix ships,
refresh the SRPM pin and rebase the patches against that release. Remove
the GRUB job and patches once ThinStation's Fedora package contains the fix.
