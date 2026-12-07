Qualcomm Repo Manifest README
=============================

This repo is used to download manifests for Advantech Qualcomm Modular BSP releases fixing versions with the `repo` utility.

This repository fixes versions using XML manifests for building Advantech Modular BSP layer for Qualcomm Linux.

The main difference between the Modular BSP approach and the alternate Advantech Qualcomm BSPs ([1]) is that the modular case allows adding the layer on top of Qualcomm's BSP ([2]), allowing easier updates.

Qualcomm Linux 2.x is based on Yocto Linux 6.0 (wrynose)

Pre-requisites
--------------------------

To use this manifest repo, the `repo` tool must be installed first.

```
$ mkdir ~/bin
$ curl https://commondatastorage.googleapis.com/git-repo-downloads/repo  > ~/bin/repo
$ chmod a+x ~/bin/repo
$ PATH=${PATH}:~/bin
```

For additional pre-requisites, e.g. `kas` installation, supported boards, and extra information check [README in Advantech BSP for Qualcomm based boards Yocto layer](https://github.com/Advantech-EECC/meta-modular-bsp-qcom).

Example
-------

To download the qli-2.1 (r1 revision) release (for qli-2.0 (r1 rev) use qcom-qli-2.1-adv-r1.xml):

```
repo init -u https://github.com/Advantech-EECC/qcom-manifest -b qcom-linux-wrynose-adv -m qcom-qli-2.1-adv-r1.xml
repo sync -c -j8
```

Setup and build example
-----------------------

```
QC_R=meta-qcom-releases
QC_M=meta-modular-bsp-qcom
QC_CI=meta-qcom/ci
IMAGE=qcom-multimedia-proprietary-image
KAS_LIST=$QC_CI/base.yml:$QC_CI/qcom-distro.yml:$QC_CI/lock.yml:$QC_CI/$QC_M.yml

kas checkout $QC_R/lock.yml

cp "$QC_R/lock.yml" "$QC_M/$QC_M.yml" "$QC_CI/"

KAS_MACHINE=aom2721-qcs6490-ed92 kas shell "$KAS_LIST" -c "bitbake $IMAGE"
KAS_MACHINE=aom5721-qcs6490-db6700 kas shell "$KAS_LIST" -c "bitbake $IMAGE"
```

Flash resulting image
---------------------

To flash the image, AOM-2721 (UFS) on ROM-ED92 carrier, e.g.
```
# Set boot mode in SW2-1 to: ON (recovery/DL) + power cycle  (SW2-2: ON for "AT"/always-on PSU, and OFF for "ATX"/soft-power-on)
# Set storage mode to UFS, i.e. SW1 to: ON-ONboot mode in SW2-1 to: ON (recovery/DL) + power cycle
cd build/tmp/deploy/images/aom2721-qcs6490-ed92/qcom-multimedia-proprietary-image-aom2721-qcs6490-ed92.rootfs.qcomflash
qdl --storage ufs prog_firehose_ddr.elf rawprogram[0-9].xml patch[0-9].xml
# Set boot mode in SW2-1 to: OFF (normal boot) + power cycle  (SW2-2: ON for "AT"/always-on PSU, and OFF for "ATX"/soft-power-on)
```

To flash the image, AOM-5721 (UFS) on AOM-DB6700 carrier, e.g.
```
# Set boot mode in SW2 to: 100100 (recovery/DL) + power cycle
cd build/tmp/deploy/images/aom5721-qcs6490-db6700/qcom-multimedia-proprietary-image-aom5721-qcs6490-db6700.rootfs.qcomflash
qdl --storage ufs prog_firehose_ddr.elf rawprogram[0-9].xml patch[0-9].xml
# Set boot mode in SW2 to: 100000 (UFS boot) + power cycle
```

References
----------

Advantech ACL feature-complete BSPs were used as reference:
- [scarthgap-qli.1.9.1 branch (aom2721, aom5721)](https://AIM-Linux@dev.azure.com/AIM-Linux/meta-advantech-qualcomm/_git/meta-advantech-qualcomm)
- [wrynose-qli.2.0 branch (aom2721)](https://AIM-Linux@dev.azure.com/AIM-Linux/meta-advantech-qualcomm/_git/meta-advantech-qualcomm)

Qualcomm:
- [Qualcomm Linux meta-qcom-releases](https://github.com/qualcomm-linux/meta-qcom-releases)
