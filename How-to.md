# domuのビルド

```
mkdir domux
cd domux
git clone git://git.yoctoproject.org/poky -b walnascar
cd poky/
git clone https://github.com/openembedded/meta-openembedded -b walnascar
git clone git://git.yoctoproject.org/meta-virtualization -b walnascar
git clone https://github.com/soburi/meta-local -b domux
. poky/oe-init-build-env # buildに移動する
# 古い情報 wget https://github.com/soburi/meta-local/releases/download/domux-0.0.1/domux_conf.tar.xz 
wget https://github.com/soburi/meta-local/releases/download/domux-0.0.1/domux_conf2.tar.xz
tar xvf domux_conf.tar.xz
vi conf/bblayers.conf # パスを直す。

bitbake core-image-minimal
```


# dom0 のビルド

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

# zephyrのビルド

```
# 設定 -> https://docs.zephyrproject.org/latest/develop/getting_started/index.html#getting-started

cd zephyrproject/zephyr
git remote add tarosaitama  https://github.com/TaroSaitama/zephyr 
git checkout vhost-virtio-gpio-sample
west update
west build -p -b xenvm/xenvm/gicv3 samples/drivers/virtualization/vhost/
```

# imageの転送

```
cd 
scp -P 2222 domux/poky/build/tmp/deploy/images/qemuarm64/Image root@localhost:/home/root
scp -P 2222 domux/poky/build/tmp/deploy/images/qemuarm64/core-image-minimal-qemuarm64.rootfs.ext4 root@localhost:/home/root
scp -P 2222 build/zephyr/zephyr.bin root@localhost:/home/root
```

# ファイルの作成

## yocto.conf
```
name = "yocto"
kernel = "Image"
memory = 128
vcpus = 1

extra = "console=hvc0 root=/dev/xvda rw"
disk = [ "file:/home/root/yocto/core-image-minimal-qemuarm64.rootfs.ext4,xvda,w" ]
virtio = [ "type=virtio,device29,transport=mmio,backend=domd" ]
```

## domd.conf

```
kernel="zephyr.bin"
type="pvh"
memory = 32
vcpus = 1
name = "domd"
```

## yocto.sh

```
set -x

xl destroy domd
xl destroy yocto
xl create -p domd.conf
xl create -p yocto.conf
xl unpause domd
socat -d -d  OPEN:/dev/vport0p1,nonblock,ignoreeof EXEC:"xl console domd",pty
```

## 起動

- yocto.sh の実行で起動する。
- wsl 上から /dev/pts/? でzephyrのコンソールにつながる。 (xenの起動ログでパスを調べる）
