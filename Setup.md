How to install libvirt-lxctools
==========================

configure bridge br0:
-------------------------
...
disable NetworkManager,
enable network.service


**Note:** Finding the right LXC, criu  and Kernel versions is crucial, as missing features in non-matching versions may render criu unusable. It is a good idea to keep to the versions provided in your distributions package manager. Definately working are criu version 2.2, LXC version 2.0.0 and Kernel 4.4.4 (Tested on Fedora 23).

You also may have to add the following to the LXC config file (as per [https://criu.org/LXC](https://criu.org/LXC)):
```
lxc.console = none
lxc.tty = 0
lxc.cgroup.devices.deny = c 5:1 rwm
```
install lxc:
-------------
RPM dependencies:
```
gnupg
libcap
libcap-devel
```
```
git clone https://github.com/lxc/lxc.git
cd lxc
./autogen.sh
./configure --prefix=<prefix> --enable-configpath-log
make && make install
```
install criu:
--------------
https://criu.org/Installation

RPM dependencies:
```
protobuf
protobuf-c
protobuf-c-devel
protobuf-compiler
protobuf-devel
protobuf-python
libnl3
libnl3-devel
python-ipaddr
libbsd
libcap-devel
```
```
git clone https://github.com/xemul/criu
cd criu
make
cp criu/criu <prefix>/sbin
```
install libvirt:
----------------

RPM dependencies:
```
libpciaccess-devel
libxml2-devel
perl-XML-XPath
yajl-devel (not sure if really required)
xhtml1-dtds
libxslt
tar
nc
```
```
cp set_environment.sh <prefix>/bin/
. <prefix>/bin/set_environment.sh
git clone git@zerberus.eonerc.rwth-aachen.de:projects/libvirt.git
cd libvirt
./autogen.sh --disable-expensive-tests --with-lxctools --without-apparmor --without-selinux --without-xen --without-openvz --without-vmware --without-phyp --without-xenapi --without-lbxl --without-vbox --without-lxc --without-hyperv --without-esy --without-parallels --without-storage-lvm --without-storage-iscsi --without-storage-mpath --without-storage-disk --without-storage-rbd --without-storage-sheepdog --without-storage-gluster --without-storage-zfs --without-test-suite --prefix <prefix>
make && make install
cp libvirtd-notls.conf <prefix>/etc/libvirt/
```
create container:
---------------------
```
lxc-create -n <container-name> -t download
```
set network interface to bridge br0
e.g. via
```
virsh edit <container-name>
```
Bugs:
-------
virsh edit SEGFAULTs
retry.
TODO: fixme

migration creates zombie processes:
no fix yet; restore process needs to be reparented to init so that it gets properly reaped.

criu failes with too many fds:
ulimit -n 102400
this is also a fix for several different error criu produces when dumping a large container
(should be fixed with criu 2.1 -> it wasn't)

set_environment.sh
```
#!/bin/sh

LIBVIRTD_INSTALL_PATH="<prefix>"

echo -n "Setting environment variables ... "
export LIBVIRT_DEFAULT_URI="lxctools:///"
export PATH="$LIBVIRTD_INSTALL_PATH/bin:$LIBVIRTD_INSTALL_PATH/sbin:${PATH}"
export LD_LIBRARY_PATH="$LIBVIRTD_INSTALL_PATH/lib:${LD_LIBRARY_PATH}"
export LIBRARY_PATH="${LD_LIBRARY_PATH}"
export C_INCLUDE_PATH="$LIBVIRTD_INSTALL_PATH/include:${C_INCLUDE_PATH}"
export CPLUS_INCLUDE_PATH="$LIBVIRTD_INSTALL_PATH/include:${CPLUS_INCLUDE_PATH}"
export EDITOR=vim
echo "done"

if [[ $1 == '-d' ]]; then
   # Make sure only root can run our script
   if [[ $EUID -ne 0 ]]; then
       echo "Libvirt Daemon may only be started as root" 1>&2
   else    
       echo "Starting the libvirt daemon ... "
       ${LIBVIRTD_INSTALL_PATH}/sbin/libvirtd -l -d -p /var/run/libvirtd.pid -f ${LIBVIRTD_INSTALL_PATH}/etc/libvirt/libvirtd-notls.conf
       ulimit -n 102400
       echo "done"
   fi
fi
```
