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
```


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
bitbake xen-image-minimal

wget https://raw.githubusercontent.com/soburi/meta-local/refs/heads/domux/qemu.sh
bash qemu.sh
```

# transfer domu image

```
# 別のコンソールを開いて

scp -P 2222 domux/poky/build/tmp/deploy/images/qemuarm64/Image root@localhost:/home/root
scp -P 2222 domux/poky/build/tmp/deploy/images/qemuarm64/core-image-minimal-qemuarm64.rootfs.ext4 root@localhost:/home/root
```

```
# QEMUのDom0上で

mkdir yocto
mv Image yocto
mv core-image-minimal-qemuarm64.rootfs.ext4 yocto
echo 'name = "yocto-guest"
memory = 128
vcpus = 1

kernel = "/home/root/yocto/Image"

disk = [
    "/home/root/yocto/core-image-minimal-qemuarm64.rootfs.ext4,raw,xvda,rw"
]

cmdline = "root=/dev/xvda rw rootwait console=hvc0"' > yocto/yocto.conf
```






```
# yocto.sh
set -x

xl destroy domd
xl destroy yocto
xl create -p domd.conf
xl create -p yocto.conf
xl unpause domd
socat -d -d  OPEN:/dev/vport0p1,nonblock,ignoreeof EXEC:"xl console domd",pty
```

```
# domd.conf
kernel="domd/zephyr/zephyr.bin"
type="pvh"
memory = 32
vcpus = 1
name = "domd"
```


