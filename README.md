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

#### 사전 검증 및 테스트 방법

실차 헤드유닛에 적용하기 전, USB 동글 보유 여부에 따라 아래 단계별로 드라이버를 검증할 수 있습니다.

##### 1) USB 동글이 없을 때 (오프라인 · 에뮬레이션 검증)

- **1단계 — 커널 심볼·ABI 전수 비교**
  - `modinfo 8851bu.ko`: `vermagic=3.18.24-tcc SMP preempt mod_unload ARMv7 p2v8`, `license=GPL`, USB alias(`0bda:b831`, `0bda:b851`) 일치 여부 확인
  - `readelf -A 8851bu.ko`: ARMv7 / Thumb-2 EABI(`Tag_CPU_arch: v7`, `Tag_CPU_name: "7-A"`, `Tag_THUMB_ISA_use: Thumb-2`) 확인
  - `readelf -SW 8851bu.ko`: `.gnu.linkonce.this_module` 섹션 크기(`0x154`)가 기존 `tcc897x`/`tcc803x` 모듈(`88x2bu.ko`)과 일치하는지 확인
  - `readelf -Ws 8851bu.ko`: 미해결(`UND`) 커널 심볼을 실제 빌드된 `linux-3.18.24-tcc` `Module.symvers`와 대조해 **미해결 심볼 0건** 확인 (`tcc803x`는 `.config`의 `CONFIG_TRACING`, `CONFIG_HIGHMEM`, `CONFIG_CFG80211`, `CONFIG_SLUB`, `CONFIG_USB`, `CONFIG_CC_STACKPROTECTOR_REGULAR` 활성화 여부 함께 확인)
- **2단계 — QEMU ARMv7 (`vexpress-a9`) 커널 부팅 및 모듈 적재·해제 테스트**
  - 빌드한 `linux-3.18.24-tcc` `zImage`와 `vexpress-v2p-ca9.dtb`, 정적 ARMv7 `busybox` initramfs로 `qemu-system-arm -M vexpress-a9 -m 512M -smp 2 -nographic` 부팅
  - `insmod 8851bu.ko ifname=wlan0 if2name=p2p0` → `/proc/modules` `Live` 상태, 모듈 파라미터, `/sys/bus/usb/drivers/rtl8851bu` 등록 확인
  - `rmmod 8851bu` (`MSTAT` 메모리 누수 0) 및 `if2name=kpp%d` 재적재/해제 사이클, 타 USB Wi-Fi 드라이버(`88x2bu.ko` 등)와의 교체 및 동시 적재 충돌 없음 확인
  - `dmesg` 내 `Oops`, `BUG:`, `Call trace`, `Unknown symbol`, `Invalid module format`, `Alignment trap` **0건** 확인

##### 2) USB 동글이 있을 때 (실물 장치 · USB 패스스루 검증)

- **3단계 — 호스트 USB 디스크립터 및 초기 모드 확인**
  - macOS(`ioreg -l -w 0 -n "802.11ax WLAN Adapter" -r` / `system_profiler SPUSBDataType`) 또는 Linux(`lsusb -v`)로 초기 VID:PID(가상 CD-ROM `0bda:1a2b`/`0bda:a192` 또는 Wi-Fi `0bda:b831`/`0bda:b851`), USB 2.0 High-Speed(`480Mbps`), 인터페이스 클래스(`bInterfaceClass=ff`, `bInterfaceSubClass=ff`, `bInterfaceProtocol=ff`) 및 엔드포인트 구성을 확인하고 `os_dep/linux/usb_intf.c` 테이블과 일치하는지 점검
- **4단계 — QEMU USB 패스스루 실물 프로브·펌웨어·인터페이스 기동 테스트**
  - 검증 대상 `8851bu.ko`는 변경 없이 유지한 채, 동일 `vermagic`(`3.18.24-tcc`)에 `ARCH_VIRT` + `PCI_HOST_GENERIC` + `USB_EHCI_PCI`만 추가한 테스트 전용 커널로 실물 동글을 패스스루 실행:
    ```bash
    qemu-system-arm -M virt,gic-version=2,highmem=off -cpu cortex-a15 -m 512M -smp 2 -nographic \
      -kernel zImage-3.18.24-tcc-usb -initrd step4_initramfs.cpio.gz \
      -append "console=ttyAMA0 rdinit=/init panic=-1" \
      -device usb-ehci,id=ehci -device usb-host,bus=ehci.0,vendorid=0x0bda,productid=0xb831
    ```
  - 실제 USB 장치 열거(가상 CD-ROM 모드인 경우 `usb_modeswitch -K` 또는 `kp-modeswitch`로 Wi-Fi 모드 전환 포함) 후 아래 사이클 검증:
    1. `insmod 8851bu.ko ifname=wlan0 if2name='kpp%d'` → 칩 프로브, eFuse/MAC 읽기, `/sys/class/net/wlan0`(`phy80211`) 및 `/sys/bus/usb/drivers/rtl8851bu/` 바인딩 확인
    2. `ifconfig wlan0 192.168.43.1 netmask 255.255.255.0 up` → 내장 펌웨어 다운로드(`FW version ... Ready`) 및 인터페이스 `UP` / `down` 동작 확인
    3. `rmmod 8851bu` (`MSTAT` 잔여 할당 0) → `USBDEVFS_RESET` 리셋 후 2차 `insmod` → `up` → `down` → `rmmod` 연속 사이클 통과 확인
    4. 전체 `dmesg` 내 `Oops`, `BUG:`, `Call trace`, `Unknown symbol`, `Invalid module format`, `Alignment trap` **0건** 확인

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
