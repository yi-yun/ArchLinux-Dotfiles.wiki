<!-- TOC -->autoauto- [安装手记](#安装手记)auto    - [更新系统时间](#更新系统时间)auto    - [修改镜像文件](#修改镜像文件)auto    - [磁盘分区](#磁盘分区)auto    - [挂载分区](#挂载分区)auto    - [安装系统](#安装系统)auto    - [设置时间](#设置时间)auto    - [修改编码](#修改编码)auto    - [主机名称](#主机名称)auto    - [必要软件](#必要软件)auto    - [安装引导](#安装引导)autoauto<!-- /TOC -->

# 安装手记

## 更新系统时间
```bash
timedatectl set-ntp true # 如果是双系统会涉及到时间不同步的问题
```

## 修改镜像文件
编辑 `vim /etc/pacman.d/mirrorlist`,找到 China

## 磁盘分区
```bash
fdisk -l
cfdisk sdb
mkfs.ext4 /dev/sdb3
```

## 挂载分区
```bash
mount /dev/sdb3 /mnt # 挂载根分区
mkdir /mnt/boot # 创建文件夹
mount /dev/sdb2 /boot # 挂载 /boot 分区
lsblk
```
## 安装系统
```bash
pacstrap /mnt base base-devel # 安装系统
genfstab -U /mnt >> /mnt/etc/fstab # 生成卷标
arch-chroot /mnt    # 进入/mnt下的系统
```

## 设置时间
```
ln -sf /usr/share/zoninfo/Asia/Shanghai /etc/localtime  # 设为上海时间
hwclock --systohc --utc  # 设置硬件时间
```


## 修改编码
1. `pacman -S vim `
2. `vim /etc/locale.gen`
2. 找到 `en_US.UTF-8` 和 `zh_CN.UTF-8`，把前面的#号删除，`:wq` 保存退出
2. `locale-gen  #重新生成locale`
3. `echo LANG=en_US.UTF-8 > /etc/locale.conf`

## 主机名称

![](https://yiyun-1253940215.cos.ap-shanghai.myqcloud.com/20190125155852.png)

- `passwd # 设置 root 密码`

## 必要软件
```bash
pacman -S networkmanager ntfs-3g os-prober grub
systemctl enable NetworkManager
```


## 安装引导
```bash
grub-install --target=i386-pc /dev/sdx （将sdx换成你安装的硬盘）
grub-mkconfig -o /boot/grub/grub.cfg
```