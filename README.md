# RTL88X1
### Realtek Linux driver for USB AX900 Wifi 6 devices 8851bu and 8831bu

> 이 프로젝트는 5w 네비게이션 에서 usb wifi 동글을 이용할 때 원활한 이용을 위해 수정한 프로젝트 이다.

### 타겟 환경 (현대·기아 Gen5W 네비게이션)

- **타겟 아키텍처**: 32비트 ARMv7 (`ARCH=arm`, Little Endian)
- **타겟 커널**: Linux `3.18.24-tcc`
- **크로스 툴체인**: AOSP `arm-eabi-4.7` (`CROSS_COMPILE=arm-eabi-`, Linux x86_64 호스트 기준)
- **지원 USB 동글 칩셋**: Realtek RTL8831BU (`0bda:b831`) / RTL8851BU (`0bda:b851`) 기반 AX900 USB Wi-Fi 동글 (ipTIME AX900MINI, AX900UA, Comfast AX900 CF-943F 등)

#### 지원 타겟 머신 (Telechips SoC 2종)

| 타겟 머신 | 출력 모듈 경로 | 비고 |
|---|---|---|
| **`tcc897x`** | `drv/tcc897x/8851bu.ko` | 구형 5W 헤드유닛 (니로 등), `tcc897x`용 커널 `.config` 및 헤더 패치 필요 |
| **`tcc803x`** (`tcc803x-a`) | `drv/tcc803x-a/8851bu.ko` | 신형 5W 헤드유닛, `tcc803x`용 커널 `.config` 및 헤더 패치 필요 |

#### 5W 네비게이션 크로스 컴파일 (`make`)

- `Makefile`의 기본 플랫폼 설정(`CONFIG_PLATFORM_I386_PC = y`)을 그대로 유지한 상태에서 커맨드라인 인자로 타겟을 지정합니다(`CONFIG_PLATFORM_ARM64_PC`로 변경하지 않습니다 — Gen5W는 64비트가 아닌 32비트 `arm`입니다).
- Linux 3.18.24 / ARMv7 / GCC 4.7 호환 패치(`strscpy` 호환, `rtw_warn_on_cnt` 32비트 원자 연산 정렬, 크로스 컴파일러 버전 판정, 기본 로그 레벨 조정)가 소스에 반영되어 있습니다.
- 각 타겟 SoC(`tcc897x` / `tcc803x`)에 맞는 커널 설정과 헤더 패치가 완료된 `linux-3.18.24` 소스를 `KSRC`로 지정하여 빌드합니다.

```bash
make ARCH=arm CROSS_COMPILE=arm-eabi- KSRC="<패치된 linux-3.18.24 경로>" KVER=3.18.24-tcc
arm-eabi-strip --strip-unneeded 8851bu.ko
```

---

This is for generic USB AX900 realtek devices that use the Realtek 8851bu or 8831bu chipsets.

Examples include: 
pTIME AX900UA
Comfast AX900 CF-943F

This includes unbranded AX900 USB WiFi 6 Bluetooth 5.3 Adapters sold on AliExpress and Amazon
Example: https://www.aliexpress.us/item/3256807263559115.html



To install: 

$make
### To compile for ARM64
If you want to compile the driver for ARM64 architecture, you need to modify the Makefile by changing the following lines:
```bash
CONFIG_PLATFORM_I386_PC = n
CONFIG_PLATFORM_ARM64_PC = y
```
This will instruct the build process to target ARM64 architecture instead of the default x86 architecture.

### Dkms install: 
```bash
sudo dkms install .
```

### Manually install: 
```bash
make
```
```bash
sudo make install
```



You will have to reinstall for any kernel updates.

$make clean
```bash
make clean
```
```bash
make
```
```bash
sudo make install
```

### Switch the USB Dongle Mode
By default, USB Wi-Fi dongles are in Driver CDROM Mode, which is incorrect for proper Wi-Fi usage. You need to switch the device to Wi-Fi Mode using usb-modeswitch.

Install usb-modeswitch:
```bash
sudo apt-get install usb-modeswitch
```

Use lsusb to find the Vendor ID and Product ID of your wireless dongle:
```bash
lsusb
```

Example output:
```
Bus 002 Device 003: ID 0bda:1a2b Realtek Semiconductor Corp. RTL8188GU 802.11n WLAN Adapter (Driver CDROM Mode)
```

In this example:
Vendor ID: 0bda
Product ID: 1a2b
Use usb-modeswitch to switch the device mode. Replace 0bda and 1a2b with your specific Vendor ID and Product ID:
```bash
sudo usb_modeswitch -K -v 0bda -p 1a2b
```

### Reload the Driver
After switching the mode, reload the driver with:
```bash
sudo modprobe 8851bu
```
### Verify Wi-Fi Device is Active
Check if the Wi-Fi interface is recognized:
```bash
iwconfig
```
If the device is still not active, check the kernel logs for any errors related to the driver:
```bash
sudo dmesg | grep 8851bu
```
