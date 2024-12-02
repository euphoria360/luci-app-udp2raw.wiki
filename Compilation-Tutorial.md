A precise compilation tutorial for [luci-app-udp2raw](https://github.com/euphoria360/luci-app-udp2raw) and [openwrt-udp2raw](https://github.com/euphoria360/openwrt-udp2raw)

# Steps
## 1. Download OpenWRT SDK
1. Go to [OpenWRT Downloads Section](https://downloads.openwrt.org/)
2. Choose the **release** you installed on your router.
3. Choose your **CPU target**. Mine is **sunxi**. You can see what is yours from [here](https://openwrt.org/toh/views/toh_fwdownload) and choosing your router.
4. Choose your **CPU Subtarget**. Mine is **cortexa7**. You can see what is yours from [here](https://openwrt.org/toh/views/toh_fwdownload) and choosing your router.
1. Then at the bottom of the page there is **Supplementary Files** section. In there, you can find the openwrt-sdk for your router cpu architecture

For example, to run **OpenWRT 23.05.05** on **Banana Pi M1**, you need to download [openwrt-sdk-23.05.5-sunxi-cortexa7_gcc-12.3.0_musl_eabi.Linux-x86_64.tar.xz](https://downloads.openwrt.org/releases/23.05.5/targets/sunxi/cortexa7/openwrt-sdk-23.05.5-sunxi-cortexa7_gcc-12.3.0_musl_eabi.Linux-x86_64.tar.xz)

## 2. extract it
``` 
tar --xz -xvf openwrt-sdk-23.05.5-sunxi-cortexa7_gcc-12.3.0_musl_eabi.Linux-x86_64.tar.xz
```

## 3. Cloning luci-app-udp2raw and openwrt-udp2raw
Save the repo of [luci-app-udp2raw](https://github.com/euphoria360/luci-app-udp2raw) and [openwrt-udp2raw](https://github.com/euphoria360/openwrt-udp2raw) to the package directory of SDK:
```
cd openwrt-sdk-23.05.5-sunxi-cortexa7_gcc-12.3.0_musl_eabi.Linux-x86_64/package
git clone https://github.com/euphoria360/luci-app-udp2raw.git
git clone https://github.com/euphoria360/openwrt-udp2raw.git
```
## 4. Install po2lmo
if **po2lmo **is already installed on your machine, skip this step.
The source code of this tool is already included in the luci-app-udp2raw repo. You only need to do the following:
```
cd luci-app-udp2raw/tools/po2lmo
make
sudo make install
```

## 5. Deployment of SDK
Go back to the root directory of the SDK, run it `make menuconfig`, and exit without changing anything.

## 6. Compile
In the SDK root directory, run:
```
make package/openwrt-udp2raw/compile V=s
make package/luci-app-udp2raw/compile V=s
```

## 7. Finding generated ipk
In the SDK root directory, run:
```
find ./ -name "*.ipk"
```

For x86 platforms, the generated files are in:
```
./bin/packages/i386_pentium4/base/udp2raw-tunnel_20180111.1-1_i386_pentium4.ipk
./bin/packages/i386_pentium4/base/luci-app-udp2raw_1.0.0-3_all.ipk
```
