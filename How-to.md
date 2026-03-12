# dom0 

```
mkdir dom0x
cd dom0x
git clone git://git.yoctoproject.org/poky -b walnascar
cd poky/
git clone https://github.com/openembedded/meta-openembedded -b walnascar
git clone git://git.yoctoproject.org/meta-virtualization -b walnascar
git clone https://github.com/soburi/meta-local -b dom0x
. poky/oe-init-build-env # buildに移動する
wget https://github.com/soburi/meta-local/releases/download/dom0x-0.0.1/dom0x_conf.tar.xz
tar xvf dom0x_conf.tar.xz
vi conf/bblayers.conf # パスを直す。
bitbake core-image-minimal
```

# domu

```
mkdir domux
cd domux
git clone git://git.yoctoproject.org/poky -b walnascar
cd poky/
git clone https://github.com/openembedded/meta-openembedded -b walnascar
git clone git://git.yoctoproject.org/meta-virtualization -b walnascar
git clone https://github.com/soburi/meta-local -b domux
. poky/oe-init-build-env # buildに移動する
wget https://github.com/soburi/meta-local/releases/download/domux-0.0.1/domux_conf.tar.xz
tar xvf domux_conf.tar.xz
vi conf/bblayers.conf # パスを直す。

bitbake core-image-minimal

https://raw.githubusercontent.com/soburi/meta-local/refs/heads/domux/qemu.sh
bash qemu.sh

```
