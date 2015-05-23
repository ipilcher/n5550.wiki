## 0. Assumptions
This QuickStart assumes that CentOS 7 is already installed on the N5550.  These steps have been tested with a minimal installation.

All version numbers in this document are current at the time of its writing. Adjust accordingly.
## 1. Enable the CentOS Plus repository
Edit `/etc/yum.repos.d/CentOS-Base.repo` and ensure that `enabled=1` is set in the `[centosplus]` section.
## 2. Install packages
`# yum install kernel-plus kernel-plus-devel kernel-plus-headers rpm-build wget gcc`
## 3. Reboot
Select the newly installed CentOS Plus kernel (e.g. `CentOS Linux (3.10.0-229.4.2.el7.centos.plus.x86_64) 7 (Core)`) at the GRUB menu.
## 4. Remove the old kernel(s)
`# yum remove kernel`
## 5. Create a non-root user for building packages
`# useradd rpmbuild`
## 6. Build the prerequisite packages
`# su - rpmbuild`

`$ mkdir -p rpmbuild/SOURCES`

`$ cd rpmbuild/SOURCES`

`$ wget --content-disposition https://github.com/ipilcher/libcip/archive/0.1.1.5.tar.gz`

`$ rpmbuild -tb libcip-0.1.1.5.tar.gz`

`$ cd ../SRPMS`

`$ wget http://dl.fedoraproject.org/pub/fedora/linux/releases/21/Everything/source/SRPMS/h/hddtemp-0.3-0.33.beta15.fc21.src.rpm`

`$ rpmbuild --rebuild hddtemp-0.3-0.33.beta15.fc21.src.rpm`

`$ exit`
## 7. Install the prerequisite packages
`# yum install /home/rpmbuild/rpmbuild/RPMS/x86_64/libcip{,-devel}-0.1.1.5-1.el7.centos.x86_64.rpm`

`# yum install /home/rpmbuild/rpmbuild/RPMS/x86_64/hddtemp-0.3-0.33.beta15.el7.centos.x86_64.rpm`
## 8. Build the main package
`# su - rpmbuild`

`$ cd rpmbuild/SOURCES`

`$ wget --content-disposition https://github.com/ipilcher/n5550/archive/0.3.1.tar.gz`

`$ rpmbuild -tb n5550-0.3.1.tar.gz`

`$ exit`
## 9. Install the main package
`# yum install /home/rpmbuild/rpmbuild/RPMS/x86_64/n5550-0.3.1-1.el7.centos.x86_64.rpm`
## 10. Rebuild the initial RAM disk
`# dracut -f /boot/initramfs-$(uname -r).img`
## 11. Enable the monitoring daemon
`# systemctl enable freecusd.service`
## 12. Add the required kernel parameter
(These steps assume that GRUB 2 is used as the bootloader.)

Edit `/etc/default/grub` and add `acpi_enforce_resources=lax` to the `GRUB_CMDLINE_LINUX` setting.

`# grub2-mkconfig -o /boot/grub2/grub.cfg`
## 13. Reboot and enjoy