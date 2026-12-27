# 系統晶片設計實習 HW4：Zynq-7020 Linux 核心驅動程式動態掛載與驗證報告

## 1. 作業四目標與系統架構 (Overview)

本作業直接沿用已建置完成的開機檔與系統基底（`BOOT.BIN`、`image.ub`、`hw2.bit.bin`），**不需重新編譯作業系統或修改開機引導檔**。作業四聚焦於在 Zynq-7020 進入 Linux 系統後，動態掛載自訂 IP 核心驅動模組（`blink.ko`）、建立字元裝置節點 `/dev/myip_led`，並由使用者層應用程式（`app`）透過標準系統呼叫 `open()` / `read()` / `write()` / `close()` 與硬體溝通。

### 1.1 課程白板 HW4 需求對照

| 白板 HW4 項目 | 實作內容 | 目前狀態 |
| :--- | :--- | :--- |
| **`HW2.2 (RTL版) → Driver module 安裝`** | 將 `0x43C00000` 自訂 IP 控制邏輯撰寫為獨立核心模組 `blink.ko`，透過 `insmod /mnt/blink.ko` 動態掛載 | 已完成並上板驗證 |
| **`掛到 Linux → main() { 開啟裝置檔; 讀寫; }`** | 透過 `misc_register` 建立 `/dev/myip_led`，搭配 `app.c` 呼叫 `open()` / `read()` / `write()` 讀寫暫存器 | 已完成（`/dev/myip_led` 節點與基礎測試程式皆已備妥） |
| **`mem cont. / soc bus / SIP + buff FIFO ring`** | 系統匯流排搭配記憶體控制器與 FIFO / Ring Buffer 資料流架構 | 延伸架構（本版先聚焦暫存器與字元裝置介面） |

### 1.2 軟硬體分層資料流

```text
[ 使用者層 (User Space) ]       [ 核心層 (Kernel Space) ]                  [ FPGA 硬體層 (PL 端) ]
  app (測試程式)        ──────>   /dev/myip_led (字元裝置節點, misc 0666)
  open() / read() / write()        └── blink.ko 核心驅動模組      ───────>   myip_0 自訂 IP (0x43C00000)
                                        ├── ioremap(0x43C00000, 0x1000)       ├── +0x00: slv_reg0 (LED / 方向)
                                        ├── myip_read() / myip_write()        ├── +0x04: slv_reg1 (SW 唯讀)
                                        └── (中斷版) request_irq(SPI #61)      ├── +0x08: slv_reg2 (清除中斷)
                                                                              └── +0x0C: slv_reg3 (中斷狀態)
```

### 1.3 暫存器映射表 (Register Map)

| 暫存器 | 位址偏移 (Offset) | 讀/寫 | 功能說明 |
| :--- | :--- | :--- | :--- |
| **`slv_reg0`** | `0x00` | R/W | LED 輸出 / 跑馬燈方向控制（`0`：正向左移，`1`：反向右移；若燒錄舊版自動跑馬燈硬體則會被 PL 時脈持續更新） |
| **`slv_reg1`** | `0x04` | R | 讀取 8 位元指撥開關 `sws_8bits[7:0]` 即時狀態（`SW7` 為 bit 7） |
| **`slv_reg2`** | `0x08` | W | 寫入 `0x01` 清除硬體中斷旗標（`irq_out` 拉回 `0`） |
| **`slv_reg3`** | `0x0C` | R | 中斷狀態暫存器（中斷版驅動使用） |

### 1.4 為什麼硬體（`.bit.bin`）不能直接包進驅動（`.ko`）？

* **執行層級不同**：`hw2.bit.bin` 用於配置 PL 端實體電路；`blink.ko` 是運行在 ARM（PS 端）Linux 核心的軟體模組，透過 `ioremap()` 存取 `0x43C00000`。
* **載入順序相依**：必須先燒錄 `hw2.bit.bin`（右上角 `DONE` 指示燈亮起），再執行 `insmod /mnt/blink.ko`，驅動程式才能映射到實體暫存器。若想一次執行，可使用第 3.1 節的 Shell 腳本串接兩個動作。

---

## 2. 驅動程式與應用程式建置 (Build Process)

以下編譯步驟皆於既有 Docker 容器 `plnx_dev` 內執行，產出物存放於共享資料夾 `/work/sd_boot`（對應外層 Ubuntu `~/sd_boot` 及 Windows 路徑 `\\wsl$\Ubuntu\home\smallrun\sd_boot`）。

### 2.1 `blink.c` 驅動程式的四個演進版本

| 版本 | 核心實作特徵 | 狀態與用途 |
| :--- | :--- | :--- |
| **v1（外掛初版）** | `blink_init` 寫入 `0xAA`、`blink_exit` 寫入 `0x00`，無 `/dev` 節點 | 確認外部路徑 `insmod /mnt/blink.ko` 與 `rmmod blink` 運作正常 |
| **v2（字元裝置版）** | 以 `misc_register` 建立 `/dev/myip_led`（權限 `0666`），實作 `myip_read` / `myip_write` | 已上板實測通過，`lsmod` 與 `/dev/myip_led` 皆正常顯示 |
| **v3（DT-free 輪詢版）** | 因既有 `image.ub` 裝置樹未含 PL 中斷節點，`myip_read` 改以 `msleep(20)` 輪詢 `0x04` 偵測開關變化並清除 `0x08` | 免重編 `image.ub` 的相容方案 |
| **v4（中斷驅動版）** | 新增 `map_hw_spi_irq(61)` 透過 `arm,cortex-a9-gic` + `irq_create_of_mapping` 註冊 `request_irq(..., IRQF_TRIGGER_RISING, ...)`，在 ISR 切換方向並清中斷 | 對應裸機 `main.c` 中斷邏輯的 Linux 核心版（需搭配已移除開關直控方向的新版硬體位元流） |

#### 參考實作：`blink.c`（v3：DT-free 字元裝置輪詢版）

```c
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>
#include <linux/fs.h>
#include <linux/miscdevice.h>
#include <linux/uaccess.h>
#include <linux/io.h>
#include <linux/delay.h>

#define MYIP_BASE_ADDR      0x43C00000
#define MYIP_SIZE           0x1000
#define REG_LED_OFFSET      0x00
#define REG_SW_OFFSET       0x04
#define REG_CLR_INTR_OFFSET 0x08

static void __iomem *myip_base;
static u8 prev_sw = 0xFF;

static ssize_t myip_read(struct file *file, char __user *buf, size_t count, loff_t *ppos)
{
    u8 cur_sw;
    int timeout = 0;

    while (timeout < 200) {
        cur_sw = (u8)(ioread32(myip_base + REG_SW_OFFSET) & 0xFF);
        if (cur_sw != prev_sw) {
            prev_sw = cur_sw;
            iowrite32(0x01, myip_base + REG_CLR_INTR_OFFSET);
            if (copy_to_user(buf, &cur_sw, 1))
                return -EFAULT;
            return 1;
        }
        msleep(20);
        timeout++;
    }

    cur_sw = (u8)(ioread32(myip_base + REG_SW_OFFSET) & 0xFF);
    prev_sw = cur_sw;
    if (copy_to_user(buf, &cur_sw, 1))
        return -EFAULT;
    return 1;
}

static ssize_t myip_write(struct file *file, const char __user *buf, size_t count, loff_t *ppos)
{
    unsigned char led_val;
    if (copy_from_user(&led_val, buf, 1))
        return -EFAULT;
    iowrite32((u32)led_val, myip_base + REG_LED_OFFSET);
    return 1;
}

static const struct file_operations myip_fops = {
    .owner = THIS_MODULE,
    .read  = myip_read,
    .write = myip_write,
};

static struct miscdevice myip_miscdev = {
    .minor = MISC_DYNAMIC_MINOR,
    .name  = "myip_led",
    .fops  = &myip_fops,
    .mode  = 0666,
};

static int __init blink_init(void)
{
    int ret;
    myip_base = ioremap(MYIP_BASE_ADDR, MYIP_SIZE);
    if (!myip_base)
        return -ENOMEM;

    ret = misc_register(&myip_miscdev);
    if (ret) {
        iounmap(myip_base);
        return ret;
    }
    printk(KERN_INFO "myip_led: /dev/myip_led registered (DT-free mode)\n");
    return 0;
}

static void __exit blink_exit(void)
{
    misc_deregister(&myip_miscdev);
    if (myip_base) {
        iowrite32(0x00, myip_base + REG_LED_OFFSET);
        iounmap(myip_base);
    }
    printk(KERN_INFO "myip_led: /dev/myip_led unregistered\n");
}

module_init(blink_init);
module_exit(blink_exit);
MODULE_LICENSE("GPL");
```

### 2.2 獨立交叉編譯 `blink.ko`（免重跑 BitBake）

將上述 `blink.c` 放入容器內的 `/tmp/blink_build/blink.c` 後執行以下指令。編譯前先執行 `rm -f blink.ko` 並以 `&&` 串接 `cp`，可避免 `make` 失敗時誤把舊版模組複製進 SD 卡：

```bash
sudo docker start plnx_dev && sudo docker exec -u plnx -w /tmp plnx_dev bash -c '
  export LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
  source /opt/pkg/petalinux/settings.sh
  mkdir -p /tmp/blink_build && cd /tmp/blink_build
  echo "obj-m := blink.o" > Makefile
  REAL_GCC=$(find /opt/pkg/petalinux/tools -name "*linux-gnueabi*-gcc" -type f | head -n 1)
  REAL_PREFIX=${REAL_GCC%gcc}
  KDIR=$(find /home/plnx/hw3_plnx/build/tmp/work -name "linux-plnx_zynq7-standard-build" -type d | head -n 1)
  rm -f blink.ko
  make -C "$KDIR" M="$PWD" ARCH=arm CROSS_COMPILE="$REAL_PREFIX" clean modules \
    && cp blink.ko /work/sd_boot/ \
    && ls -lh /work/sd_boot/blink.ko
'
```

### 2.3 撰寫並交叉編譯使用者層測試程式 `app.c`

```bash
sudo docker exec -u plnx -w /work/sd_boot plnx_dev bash -c '
  source /opt/pkg/petalinux/settings.sh
  cat << "EOF" > app.c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main(void)
{
    int fd = open("/dev/myip_led", O_RDWR);
    if (fd < 0) {
        perror("open /dev/myip_led failed");
        return 1;
    }

    unsigned char led_val = 0xAA;
    unsigned char sw_val  = 0x00;

    if (write(fd, &led_val, 1) < 0) {
        perror("write failed");
        close(fd);
        return 1;
    }
    printf("Wrote LED value: 0x%02X\n", led_val);

    if (read(fd, &sw_val, 1) < 0) {
        perror("read failed");
        close(fd);
        return 1;
    }
    printf("Read SW/Status value: 0x%02X\n", sw_val);

    close(fd);
    return 0;
}
EOF
  REAL_GCC=$(find /opt/pkg/petalinux/tools -name "*linux-gnueabi*-gcc" -type f | head -n 1)
  "$REAL_GCC" app.c -o app && ls -lh /work/sd_boot/blink.ko /work/sd_boot/app
'
```

*(註：若改寫成持續迴圈輪詢印出的版本，建議在 `printf(...)` 後補上 `fflush(stdout);`，並將驅動 `myip_read` 的輪詢逾時時間與應用層週期對齊，避免輸出緩衝造成畫面看似卡在第一行。)*

### 2.4（選配）更新作業四硬體位元流 `hw2.bit.bin`

若需替換為新版 `design_HW2_wrapper.hdf` 的位元流，先在 Ubuntu 外層將 `.hdf` 複製至 `~/`（容器內 `/work`），再用 `bootgen` 轉換：

```bash
cp /mnt/c/SOC/1029/design_HW2_wrapper.hdf ~/
sudo docker exec -u plnx -w /tmp plnx_dev bash -c '
  source /opt/pkg/petalinux/settings.sh
  rm -rf /tmp/hdf_extract /tmp/bit.bif
  unzip -q /work/design_HW2_wrapper.hdf -d /tmp/hdf_extract
  BIT_FILE=$(find /tmp/hdf_extract -name "*.bit" | head -n 1)
  echo "all:{ $BIT_FILE }" > /tmp/bit.bif
  bootgen -image /tmp/bit.bif -arch zynq -process_bitstream bin -w
  cp /tmp/hdf_extract/*.bit.bin /work/sd_boot/hw2.bit.bin
  ls -lh /work/sd_boot/hw2.bit.bin
'
```

最後打開 Windows 檔案總管前往 `\\wsl$\Ubuntu\home\smallrun\sd_boot`，將 **`blink.ko`** 與 **`app`**（以及視需要更新的 **`hw2.bit.bin`**）複製至 FAT32 格式 SD 卡根目錄。

---

## 3. 上板掛載、驗證與指令解析 (Deployment & Verification)

開發板開機進入 Linux 並登入 `root` 後，依序執行硬體燒錄、驅動掛載與驗證。

### 3.1 動態燒錄硬體與掛載驅動

```bash
rmmod blink 2>/dev/null || true
mount /dev/mmcblk0p1 /mnt 2>/dev/null || true
mkdir -p /lib/firmware
cp /mnt/hw2.bit.bin /lib/firmware/
echo 0 > /sys/class/fpga_manager/fpga0/flags
echo hw2.bit.bin > /sys/class/fpga_manager/fpga0/firmware
echo 43c00000.myip > /sys/bus/platform/drivers/uio_pdrv_genirq/unbind 2>/dev/null || true
insmod /mnt/blink.ko
```

若希望簡化每次上板的操作，可將上述指令包成一個 `.sh` 腳本放在 `/mnt/` 下執行：

```sh
#!/bin/sh
mkdir -p /lib/firmware
cp /mnt/hw2.bit.bin /lib/firmware/
echo 0 > /sys/class/fpga_manager/fpga0/flags
echo hw2.bit.bin > /sys/class/fpga_manager/fpga0/firmware
insmod /mnt/blink.ko
```

### 3.2 逐行指令功能說明

* **`rmmod blink 2>/dev/null || true`**：卸載先前已載入的核心模組以避免衝突；`2>/dev/null || true` 為防呆寫法，若原本未載入則忽略錯誤並繼續往下執行。
* **`mount /dev/mmcblk0p1 /mnt 2>/dev/null || true`**：將 SD 卡第一個分割區掛載到 `/mnt`，讓 Linux 能讀取 `hw2.bit.bin`、`blink.ko` 與 `app`。
* **`mkdir -p /lib/firmware`**：建立 Linux 核心韌體載入器預設讀取目錄（`-p` 代表已存在不報錯）。
* **`cp /mnt/hw2.bit.bin /lib/firmware/`**：將位元流複製至 `/lib/firmware/` 供 FPGA Manager 讀取。
* **`echo 0 > /sys/class/fpga_manager/fpga0/flags`**：寫入 `0` 代表以「完整位元流」模式燒錄 PL 端。
* **`echo hw2.bit.bin > /sys/class/fpga_manager/fpga0/firmware`**：觸發核心透過 Zynq 介面燒錄 FPGA（完成後板子 **`DONE` 指示燈亮起**）。
* **`echo 43c00000.myip > /sys/bus/platform/drivers/uio_pdrv_genirq/unbind`**：若系統預設驅動佔用了 `0x43C00000` 區段，先解除綁定。
* **`insmod /mnt/blink.ko`**：在硬體就緒後將驅動模組載入核心，完成 `ioremap` 映射並註冊 `/dev/myip_led`。

### 3.3 觀察掛載前後差異與實測結果

```bash
lsmod | grep blink
dmesg | tail -n 10
ls -l /dev/myip_led
```

| 檢查項目 | 掛載驅動前 | 掛載驅動後（開發板狀態） |
| :--- | :--- | :--- |
| **`DONE` 指示燈** | 熄滅 | 燒錄 `hw2.bit.bin` 後亮起 |
| **`lsmod \| grep blink`** | 無輸出 | 實測顯示：`blink 16384 0 - Live 0xbf008000 (O)` |
| **`dmesg \| tail -n 10`** | 僅有 `fpga_manager fpga0: writing hw2.bit.bin to Xilinx Zynq FPGA Manager` | 實測印出：`blink: loading out-of-tree module taints kernel.` 與 `myip_led: /dev/myip_led registered`（v3 版顯示 `(DT-free mode)`；v4 中斷版預期印出 `Interrupt System Initialized!`） |
| **`ls -l /dev/myip_led`** | 不存在 (`No such file or directory`) | 實測顯示：`crw-rw-rw- 1 root root 10, 58 ... /dev/myip_led`（`c` 代表字元裝置節點） |

### 3.4 測試讀寫與安全卸載

```bash
# 方式一：執行使用者層 C 測試程式（需先確認 /dev/myip_led 已存在）
/mnt/app

# 方式二：直接對裝置節點做快速 1-byte 讀寫測試
printf "\xaa" > /dev/myip_led
hexdump -n 1 -C /dev/myip_led

# 方式三：（僅適用於 v4 中斷版驅動）確認中斷註冊與撥動 SW7 後的核心紀錄
cat /proc/interrupts | grep myip
dmesg | tail -n 15

# 演示結束後卸載驅動並安全退出 SD 卡（避免 FAT-fs 損毀警告）
rmmod blink
umount /mnt
```

*(註：若驗收僅要求「開機進 Linux 後掛載驅動」，確認 `lsmod` 列出 `blink` 且 `dmesg` 與 `/dev/myip_led` 正常即可先不跑 `app`。)*

---

### 3.5 驗收結果確認

## 影片連結
[HW4_1](https://youtu.be/q3PKv7Po7UM)
[HW4_2](https://youtu.be/7pHglO0TagA)

## 4. 作業四檔案存放位置速查表 (File Locations)

| 檔案名稱 | Docker 容器 `plnx_dev` 內 | 外層 Ubuntu / Windows 檔案總管 | 開發板 Linux（掛載後） |
| :--- | :--- | :--- | :--- |
| **`blink.c`**（驅動原始碼） | `/tmp/blink_build/blink.c`（或 `/home/plnx/hw3_plnx/project-spec/meta-user/recipes-modules/blink/files/blink.c`） | 若有複製出來：`~/sd_boot/blink.c`（`\\wsl$\Ubuntu\home\smallrun\sd_boot\blink.c`） | 不在開發板內 |
| **`blink.ko`**（核心驅動模組） | `/work/sd_boot/blink.ko`（與 `/tmp/blink_build/blink.ko`） | `~/sd_boot/blink.ko`（`\\wsl$\Ubuntu\home\smallrun\sd_boot\blink.ko`） | `/mnt/blink.ko` |
| **`app` / `app.c`**（測試程式） | `/work/sd_boot/app` 與 `/work/sd_boot/app.c` | `~/sd_boot/app` 與 `app.c`（`\\wsl$\Ubuntu\home\smallrun\sd_boot\`） | `/mnt/app`（無副檔名執行檔） |

在電腦端一次檢視三個檔案位置（並備份 `blink.c` 至 `~/sd_boot/`）：

```bash
mkdir -p ~/sd_boot && sudo docker start plnx_dev && sudo docker exec -u plnx -w /tmp plnx_dev bash -c '
  cp /tmp/blink_build/blink.c /work/sd_boot/blink.c 2>/dev/null || true
  ls -lh /tmp/blink_build/blink.c /work/sd_boot/blink.ko /work/sd_boot/app /work/sd_boot/app.c 2>/dev/null
'
ls -lh ~/sd_boot/
```

---

## 5. 作業四遇到的問題與解決紀錄 (Troubleshooting Log)

### A. 掛載與操作問題

1. **輸入 `insmod` 報錯 `Usage: insmod FILE [SYMBOL=VALUE]...`**
   * **原因**：未在 `insmod` 後面指定 `.ko` 完整檔案路徑。
   * **解決**：改輸入 `insmod /mnt/blink.ko`。

2. **在 `/dev` 目錄下找不到 `blink.ko`**
   * **原因**：`/dev` 存放的是硬體裝置節點（如 `/dev/myip_led`、`mmcblk0`、`ttyPS0`），驅動模組 `.ko` 不會出現在 `/dev`。
   * **解決**：外部掛載版位於 `/mnt/blink.ko`（內建版則位於 `/lib/modules/$(uname -r)/extra/`）。

3. **執行 `/mnt/app` 報錯 `open /dev/myip_led failed: No such file or directory`**
   * **原因**：開發板重開機後只執行了 `mount /dev/mmcblk0p1 /mnt`，忘記先 `insmod /mnt/blink.ko`，導致 `/dev/myip_led` 尚未建立。
   * **解決**：依序補上燒錄 `hw2.bit.bin`、`insmod /mnt/blink.ko`，用 `ls -l /dev/myip_led` 確認節點出現後再跑 `/mnt/app`。

4. **`dmesg` 出現 `FAT-fs (mmcblk0p1): Volume was not properly unmounted. Some data may be corrupt.`**
   * **原因**：先前直接斷電或拔卡前未先卸載 SD 卡，可能導致新覆蓋的 `blink.ko` 或 `app` 未完整寫入。
   * **解決**：每次更新檔案後於電腦端安全移除硬體，在開發板拔卡或斷電前務必執行 `rmmod blink` 與 `umount /mnt`，必要時以 `ls -lh /mnt/blink.ko /mnt/app` 核對時間與大小。

### B. 交叉編譯與核心載入問題

5. **Docker 內 `unzip: cannot find or open /mnt/c/SOC/1029/design_HW2_wrapper.hdf`**
   * **原因**：`plnx_dev` 容器只掛載了外層 Ubuntu 家目錄 `~/` 為 `/work`，未掛載 Windows 的 `/mnt/c`。
   * **解決**：先在外層 Ubuntu 執行 `cp /mnt/c/SOC/1029/design_HW2_wrapper.hdf ~/`，再進容器讀取 `/work/design_HW2_wrapper.hdf`。

6. **`insmod /mnt/blink.ko` 報錯 `Cannot allocate memory` (`-ENOMEM`)**
   * **原因**：先前 `KBUILD` 誤指向精簡版的 `kernel-build-artifacts` 導致未成功重新編譯；加上 `MYIP_SIZE` 設為 `0x10000` 過大，以及系統預設驅動 `uio_pdrv_genirq` 可能佔用 `0x43C00000`。
   * **解決**：`KDIR` 改指向完整的 `linux-plnx_zynq7-standard-build`，將 `MYIP_SIZE` 縮為實際需要的 `0x1000`（4KB），並於掛載前嘗試解除 `uio_pdrv_genirq` 綁定。

7. **獨立編譯 `Makefile` 報 `Error 2`（找不到交叉編譯器）**
   * **原因**：在 `Makefile` 寫死的 `CROSS_COMPILE=arm-xilinx-linux-gnueabi-` 未能在同一個 subshell 正確對應工具絕對路徑。
   * **解決**：在編譯指令內動態搜尋 `REAL_GCC=$(find /opt/pkg/petalinux/tools -name "*linux-gnueabi*-gcc" -type f | head -n 1)` 並去除字尾 `gcc` 作為 `CROSS_COMPILE`。

8. **編譯中斷版 `blink.c` 出現 `Error 2` 且 `cp` 誤複製舊檔**
   * **現象**：上板 `dmesg` 仍印出舊版 `myip_led: /dev/myip_led registered`，而不是新版中斷訊息 `Interrupt System Initialized!`；回頭檢查發現 `blink.ko` 時間戳記仍是舊檔。
   * **原因**：初版中斷碼使用了不建議外部模組直接存取的內部核心符號（`desc->irq_data.hwirq`、`irq_get_default_host()`）導致編譯失敗，但先前指令未加 `rm -f blink.ko` 與 `&&`，使 `cp` 把舊檔又複製回 SD 卡。
   * **解決**：改用公開 API（`of_find_compatible_node(NULL, NULL, "arm,cortex-a9-gic")` + `irq_create_of_mapping`），並在編譯指令加入 `rm -f blink.ko` 與 `&& cp`。

### C. 裝置樹、中斷與硬體行為問題

9. **裝置樹無 PL 中斷節點，報錯 `Failed to find Linux IRQ for HW SPI #61` (`-ENODEV`) 且 `app` 阻塞無輸出**
   * **現象**：在開發板執行 `find /proc/device-tree -name "interrupts"` 搜尋 `43c00000` 附近完全沒有輸出；中斷版 `blink.ko` 回傳 `-ENODEV`；阻塞等待喚醒的 `/mnt/app` 也因此一直停在 `read()`。
   * **解決**：
     * **免重編 `image.ub` 方案（v3）**：改採 DT-free 模式，在 `myip_read()` 輪詢 `0x04` 開關暫存器變化並清除 `0x08` 後回傳使用者空間。
     * **中斷映射方案（v4）**：透過 `of_find_compatible_node("arm,cortex-a9-gic")` 與 `irq_create_of_mapping()` 動態映射硬體 SPI #61。

10. **燒錄 `hw2.bit.bin` 後 LED 立刻自跑，且還沒 `insmod` 撥開關就能反向**
    * **原因**：SD 卡中的 `hw2.bit.bin` 為自動跑馬燈舊版硬體，Verilog 內部時脈會持續覆寫 `slv_reg0` 且直接以 `sws_8bits[7]` 控制方向，並未經過驅動程式。
    * **解決**：讀取 `slv_reg1 (0x04)` 不受跑馬燈影響；若要求「未撥開關維持單向、中斷進驅動後才切換方向」，需在 Verilog 中移除 `sws_8bits[7]` 對方向的直控，改由 `slv_reg0[0]`（驅動/ISR 寫入）決定方向、`sws_8bits` 變化僅觸發 `irq_out`，並重轉 `hw2.bit.bin`。

11. **輪詢版 `/mnt/app` 畫面停在第一行 `Polling /dev/myip_led every 0.5s`**
    * **原因**：驅動 `myip_read()` 內設定 `timeout < 200` 搭配 `msleep(20)`，未撥動開關時需等滿 **4 秒**才會逾時回傳一次；加上 `stdout` 緩衝尚未刷新（以及誤觸未切換的輸入法），看起來像程式卡住。
    * **解決**：調整驅動輪詢逾時以對應應用層預期週期，並在 `printf()` 後加上 `fflush(stdout);`。

---

## 6. 核心觀念補充與官方參考 (Concepts & Reference)

### 6.1 使用 `insmod` 掛載 `blink.ko` 的 4 個核心用處
1. **動態載入核心**：免重開機或重編 `image.ub`，隨時抽換測試外部驅動。
2. **打通實體硬體位址**：透過 `ioremap(0x43C00000, 0x1000)` 取得暫存器合法虛擬位址存取權。
3. **建立裝置節點窗口**：向核心註冊並自動產生 `/dev/myip_led`，綁定 `.read` / `.write`。
4. **連接使用者層應用**：讓 `app` 能以標準 `open()` / `read()` / `write()` 操作硬體。

### 6.2 `insmod` vs `modprobe`
* **`insmod /mnt/blink.ko`**：從指定外部絕對路徑直接掛載單一 `.ko` 檔，適合開發階段隨時替換。
* **`modprobe blink`**：自動前往 `/lib/modules/$(uname -r)/` 搜尋模組並處理相依性，適用於內建於系統中的模組。

### 6.3 中斷版 `blink.c` 與裸機 `main.c` 關係
* Linux 驅動 `blink.c` 的 `myip_irq_handler()` 對應裸機 `main.c` 的 `Custom_IP_ISR()`，同樣負責讀開關（`0x04`）、切換方向（`0x00`）與寫入 `0x01` 至 `0x08` 清除中斷。
* 差異在於 Linux 驅動改採 `ioremap` / `ioread32` / `iowrite32` 與 `request_irq()`（取代裸機的 `Xil_In32` / `Xil_Out32` 與 `XScuGic_Connect()`），並額外透過 `misc_register` 提供 `/dev/myip_led` 介面。

### 6.4 官方參考資料
* AMD/Xilinx Zynq-7000 Embedded Design Tutorials (UG1165) — Example 12: Device Driver Development：
  https://xilinx.github.io/Embedded-Design-Tutorials/docs/2021.1/build/html/docs/Introduction/Zynq7000-EDT/8-custom-ip-driver-linux.html#example-12-device-driver-development
