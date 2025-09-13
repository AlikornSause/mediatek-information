Pre-loader runs on ISRAM, after the initialization of the DRAM is completed, then lk is loaded into the DRAM, and finally jumps to the lk execution entry through special sys call means, and officially enters the lk initialization stage.

I. lk execution entrance:

Located in the section of .text.boot, the specific definition is:

./lk/arch/arm/system-onesegment.ld:10: .text.boot: { { *(.text.boot) }
./lk/arch/arm/system-twosegment.ld:10: .text.boot: { { *(.text.boot) }
The code entry for this segment is crt0. The S file is located at:

./lk/arch/arm/crt0. S
CRT0. S goes through a series of initialization preparation operations, and ends up jumping to the C code entry kmain function to start executing, which is where we need to focus on analyzing the focus:

./lk/ kernelkernel/main.c
From Lk to Kernel Total Time Chart

Click to view the big picture

Second, source analysis:

1 crt0. S

Section ".text.boot"

...
. Lstack_setup:
/* == set up the stack for irq, fi==q, abort, undefined, system/user, and lastly supervisor mode */
mrs r0, cpsr
bic r0, r0, #0x1f

ldr r2, =abort_stack_top
orr r1, r0, #0x12 // irq
msr cpsr_c, r1
ldr r13, =irq_save_spot /* save a pointer to a temporary dump spot used during irq delivery */

orr r1, r0, #0x11 // fiq
msr cpsr_c, r1
mov sp, r2

orr r1, r0, #0x17 // abort
msr cpsr_c, r1
mov sp, r2

orr r1, r0, #0x1b // undefined
msr cpsr_c, r1
mov sp, r2

orr r1, r0, #0x1f // system
msr cpsr_c, r1
mov sp, r2

orr r1, r0, #0x13 // supervisor
msr cpsr_c, r1
mov sp, r2
...

bl kmain
CRT0. S Summary:

The main thing here is to create a check in various modes such as fiq/irq/abort, initialize the vector table, and then switch to management mode (pre-loader runs on EL3, lk runs on EL1), and finally jump to the C code entry kmain to execute.

2 The KMain:

void kmain (void)
{
boot_time = get_timer(0);

/* Early initialization of the context of the thread pool, including running queues, the establishment of thread linked lists, etc.,
The lk architecture supports multithreading, but only one CPU is online at this stage, so there is only one code execution path.
*/
thread_init_early();

/* Architecture initialization, including DRAM, MMU initialization enable, enabling coprocessor,
The preloader runs on ISRAM, which belongs to the physical address, while lk runs in DRAM, you can choose to open the MMU or turn off, and the MMU can accelerate the loading process of lk.
*/
arch_early_init();

/*
Early initialization of platform hardware, including irq, timer, wdt, uart, led, pmic, i2c, gpio, etc.
Initialize the platform hardware and establish the basic operating environment of lk.
*/
platform_early_init();

boot_time = get_timer(0);

// This is a reserved empty function.
target_early_init();

dprintf (CRITICAL, "welcome to lk\n\n");

/*
Execute the constructor defined in the system-onesegment.ld description, less clear about the specific mechanism:
__ctor_list = ;
.ctors: {*(.ctors) }
__ctor_end = ;
*/
call_constructors();

// Kernel heap list context initialization, etc.
heap_init();

// Thread pool initialization, provided that PLATFORM_HAS_DYNAMIC_TIMER needs support.
thread_init();

What is a DPC system? It is said that it is a work_queue-like East, what the abbreviation of Dpc is not clear.
dpc_init();

// Initialize the kernel timer
timer_init();

// Create a system initialization worker thread, perform app initialization, and lk treat the business part as an app.
thread_resume(thread_create("bootstrap2", &bootstrap2, NULL, DEFAULT_PRIORITY, DEFAULT_STACK_SIZE));

// Enables to interrupt.
exit_critical_section();

// become the idle thread
thread_become_idle();
}
Summary of kmain:

. . Initialize the thread pool, establish a thread management list, run queue, etc.;

. . Initialize various platform hardware, including irq, timer, wdt, uart, LED, pmic, i2c, gpio, etc., to establish the basic operating environment of lk;

. . Initialize kernel heap, kernel timer, etc.;

. . Create the system initialization main thread, enter bootstrap2 execution, so that the interrupt can be interrupted, the current thread into the Idle;

Bootstrap2 analysis:

Static int bootstrap2 (void *arg)
{
...
/*
Platform-related initialization, including nand/emmc, LCM display driver, startup mode selection, loading logo resources,
The specific code flow is as follows in the sequence diagram.
*/
platform_init();
...

/*
The app initializes, jumps to the mt_boot_init portal and starts executing, corresponding to ".apps" section.
*/
apps_init();

return of 0;
}
The platform_init time series diagram:

Click to view the big picture

The apps_init jump mechanism is a bit special:

extern const struct app_descriptor __apps_start;
extern const struct app_descriptor __apps_end;
void apps_init(void)
{
const struct app_descriptor *app;

* What exactly is being done here? How do I jump to the mt_boot_init entry? A little unknown.
From __apps_start to __apps_end What is the East?
*/
for (app = &__apps_start; app !) = &__apps_end; app++) {
if (app->init)
app -> init (app);
}

...
}
What is the definition of __apps_start and __apps_end? What is it? Here you need to understand a little bit of the compiled link principle and the memory layout of the east, which actually refers to the start & end address interval of a read-only segment in the memory, which is defined in this file:

./lk/arch/arm/system-onesegment.ld:47: __apps_start = ;

.rodata: {
...
. = ALIGN(4);
__apps_start = ;
KEEP (* (.apps))
__apps_end = ;
. = ALIGN(4);
__rodata_end = .;
}
The mem address interval is [__apps_start, __apps_end], and obviously the interval is the section content of ".apps". Where is this section initialized? Continue to see:

./lk/app/mt_boot/mt_boot.c:1724:

APP_START(mt_boot)
.init = mt_boot_init,
APP_END
Launching the app_START:

#define APP_START(appname) struct app_descriptor _app_##appname __SECTION(".apps") = { .name = #appname,
#define APP_END };
It is obvious here that the compiled link system will record the mt_boot_init address to the "apps" section! So the following code is very clear, after executing the app->init(app) is equivalent to calling the void mt_boot_init(const struct app_descriptor *app) function.

for (app = &__apps_start; app !) = &__apps_end; app++) {
if (app->init)
app -> init (app);
}
Summary of bootstrap2 function:

. . Platform-related initialization, including nand/emmc, display the relevant drive, start-up mode selection, load logo resources detect whether DA mode, detect whether there is KE information in the partition, if the KE information, from the partition load to DRAM, light backlight, display logo, prohibit I/D-cache and MMU, jump to DA (??), configure the secondary cache size to get the bat, determine whether the low power shows the charging logo, etc. The timing chart (platform_init) can be more clear and intuitive to describe the specific details

. . Jump to the mt_boot_init function, corresponding to ".apps" section, which has been described in detail above and is not repeated.

4, mt_boot_init analysis

void mt_boot_init(const struct app_descriptor *app)
{
unsigned usb_init = 0;
unsigned sz = 0;
int sec_ret = 0;
char tmp[SN_BUF_LEN+1] = {0};
unsigned ser_len = 0;
The U64 key;
u32 chip_code;
char serial_num[SERIALNO_LEN];

/* Get the string string */
key = get_devinfo_with_index(13);
key = (key << 32) | (unsigned int)get_devinfo_with_index(12);

/* Chip code */
chip_code = board_machtype();

If (key!) = 0)
get_serial(key, chip_code, serial_num);
else
memcpy(serial_num, DEFAULT_SERIAL_NUM, SN_BUF_LEN);
/* copy serial from serial_num to sn_buf */
memcpy(sn_buf, serial_num, SN_BUF_LEN);
dprintf(CRITICAL,"serial number %s\n",serial_num);

/* Get the product sn number from a specific partition and use the default DEFAULT_SERIAL_NUM */ if the acquisition fails
#ifdef SEARAL_NUM_FROM_BARCODE
ser_len = read_product_info(tmp);
if (ser_len == 0) {
ser_len = strlen(DEFAULT_SERIAL_NUM);
strncpy(tmp, DEFAULT_SERIAL_NUM, ser_len);
}
memset( sn_buf, 0, sizeof(sn_buf));
strncpy( sn_buf, tmp, ser_len);
#endif
sn_buf[SN_BUF_LEN] = '\0';
surf_udc_device.serialno = sn_buf;

The mtk platform does not support fastboot by default */
if (g_boot_mode == FASTBOOT)
goto fastboot;

/* Secure boot related */
#ifdef MTK_SECURITY_SW_SUPPORT
#if MTK_FORCE_VERIFIED_BOOT_SIG_VFY
g_boot_state = BOOT_STATE_RED;
#else
If (0! = sec_boot_check(0)) {
g_boot_state = BOOT_STATE_RED;
}
#endif
#endif

/* There are more things to do here, follow up with g_boot_mode to choose a variety of startup modes, such as:
normal, factory, fastboot, recovery, etc., and then find it from the boot.img partition in ROM.
The addresses of ramdisk and zImage loader to the specific address of the DRAM, and the kernel ultimately loads the address in the DRAM.
(DRAM_PHY_ADDR + 0x8000) == 0x000008000.
read the data of boot (size = 0x811800)
*/
boot_linux_from_storage();

Fastboot:
target_fastboot_init();
If (!) usb_init)
Hong-Rong: wait for porting*
udc_init(&surf_udc_device);

mt_part_dump();
sz = target_get_max_flash_size();
fastboot_init(target_get_scratch_address(), sz);
udc_start();

}
mt_boot_init analysis summary:

. . Get device string string string, chip code, sn number, etc.

. . If secure boot is implemented, the sec boot check is performed.

. . Go to boot_linux_from_storage function initialization, which is important and does a lot of things, as analyzed below.

Boot_linux_from_storage analysis:

int boot_linux_from_storage(void)
{
int ret = 0;
...

switch (g_boot_mode) {
case of NORMAL_BOOT:
case META_BOOT:
case ADVMETA_BOOT:
case SW_REBOOT:
case ALARM_BOOT:
case KERNEL_POWER_OFF_CHARGING_BOOT:
case LOW_POWER_OFF_CHARGING_BOOT:
/* Check if the header of the boot partition has a bootopt identifier and if it is not reported */
ret = mboot_android_load_bootimg_hdr("boot", CFG_BOOTIMG_LOAD_ADDR);
if (ret < 0) {
msg_header_error("Android Boot Image");
}

/* 64bit & 32-bit kimg addresses are not the same*/
if (g_is_64bit_kernel) {
kimg_load_addr = (unsigned int)target_get_scratch_address();
} else {
kimg_load_addr = (g_boot_hdr!) =NULL)? g_boot_hdr->kernel_addr : CFG_BOOTIMG_LOAD_ADDR;
}

/*
Remove bootimage from EMMC boot partition to load to DRAM
dprintf(Critical, "> from - 0x%016llx (skip boot img hdr)\n", start_addr);
dprintf(CRITICAL, "> to - 0x%x (starts with kernel img hdr)\n",addr);
len = dev->read(dev, start_addr, (uchar*)addr, g_bimg_sz); <<= system callload to DRAM
Start the log:
[3380] > from - 0x0000000000001d20800 (skip boot img hdr)
[3380] > to - 0x80008000 (starts with kernel img hdr)
*/
ret = mboot_android_load_bootimg("boot", kimg_load_addr);
if (ret < 0) {
msg_img_error("Android Boot Image");
}

dprintf(CRITICAL,"[PROFILE] ----load boot.img takes %d ms -- -- \n", (int)get_timer(time_load_bootimg));

The break;

Case RECOVERY_BOOT:
...
The break;

case Factory_BOOT:
case ATE_FACTORY_BOOT:
...

The break;
...

}

/* Repositioning the root file system (ramdisk) address */
memcpy((g_boot_hdr!) =NULL)? (char *) g_boot_hdr->ramdisk_addr: (char *)CFG_RAMDISK_LOAD_ADDR, (char*)(g_rmem_off), g_rimg_sz);
g_rmem_off = (g_boot_hdr!) =NULL)? g_boot_hdr->ramdisk_addr : CFG_RAMDISK_LOAD_ADDR;

...

/* Pass cmdline and set selinux */
#if SELINUX_STATUS == 1
cmdline_append("androidboot.selinux=disabled");
#elif SELINUX_STATUS == 2
cmdline_append("androidboot.selinux=permissive");
#endif

Start the Linux kernel */
boot_linux((void*)CFG_BOOTEMG_LOAD_ADDR, (unsigned *)CFG_BOOTORGS_ADDR,
(char *) cmdline_get(), board_machtype(), (void *)CFG_RAMDISK_LOAD_ADDR, g_rimg_sz);

while (1);

return of 0;
}
Boot_linux_from_storage Summary:

. . Follow g_boot_mode to select a variety of start-up modes, such as: normal, factory, fastboot, recovery, etc., and then find (unpack) from the boot partition in the EMC (unpacked) ramdisk and zImage address through the read system call to the DRAM address, the kernel finally loads to the DRAM address: (DRAM_PHY_ADDR + 0x8000);

. . Relocating the root file system address;

. . Jump to boot_linux and officially pull up the kernel.

Analysis of boot_linux:

boot_linux actually runs boot_linux_fdt, this function has to do on the dtb loading, the operation is quite complex, here is only a simple focus on the main process.

void boot_linux(void *kernel, unsigned *tags,
char *cmdline, unsigned mactype,
void *ramdisk, unsigned ramdisk_size)
{
...
// The new architecture is going to the fdt branch.
#ifdef DEVICE_TREE_SUPPORT
boot_linux_fdt((void *) kernel, (unsigned *) tags,
(char*) cmdline, machtype,
(void *) ramdisk, ramdisk_size;

while (1);
#endif
...

int boot_linux_fdt(void *kernel, unsigned *tags,
char *cmdline, unsigned mactype,
void *ramdisk, unsigned ramdisk_size)
{
...
void (*entry) (unsigned, unsigned, unsigned*) = kernel;
...

Find dt from kernel img
if (fdt32_to_cpu(*(unsigned int *)dtb_addr) == FDT_MAGIC) {
dtb_size = fdt32_to_cpu(*(unsigned int *)(dtb_addr+0x4));
} else {
dprintf (CRITICAL, "Can't find device tree." Please check your kernel image\n");
while (1);
}
...

If (!) has_set_p2u) {
/* Control the output of uart after entering the kernel, the non-eng version is closed by default, if the debugging needs to be changed here.
"printk.disable_uart=0"
*/

#ifdef USER_BUILD
sprintf(cmdline,"%s%s", cmdline, "printk.disable_uart=1");
#else
sprintf(cmdline,"%s%s", cmdline," printk.disable_uart=0 debug_query=\"file *mediatek* +p ; file *gpu* =_\"");
#endif
...
}

...

Lead, irq is closed.
platform_unit();

// Closes I/D-cache, closes the MMU, the condition of the kernel today.
arch_disable_cache (UCACHE);
arch_disable_mmu();

The sec init
extern void platform_sec_post_init(void)__attribute__((weak));
if (platform_sec_post_init) {
platform_sec_post_init();
}

// If it is charging, the power key is detected and reset is executed.
if (kernel_charging_boot() == 1) {
if (pmic_detect_powerkey()) {
dprintf(Critical,[%s] PowerKey Pressed in Kernel Charging Mode Before Jumping to Kernel, Reboot Os\n", __func__);
mtk_arch_reset (1);
}
}
#endif
...

// Output key information.
dprintf(Critical, cmdline: %s\n", cmdline);
dprintf(CRITICAL," lk boot time = %d ms\n", lk_t);
dprintf(CRITICAL," lk boot mode = %d\n", g_boot_mode);
dprintf(Critical,"lk boot reason = %s\n", g_boot_reason[boot_reason]);
dprintf(Critical," lk finished --> jump to linux kernel %s\n\n", g_is_64bit_kernel? "64Bit": "32Bit");

// Execute the system call and jump to the kernel, where the entry is actually the entry address of the previous kernel in the DRAM.
if (g_is_64bit_kernel) {
lk_jump64((u32)entry, (u32) tags, 0, KERNEL_64BITS);
} else {
dprintf(CritICAL,"[mt_boot] boot_linux_fdt entry:0x%08x, mactype:%d\n",entry,machtype);
entry(0, machtype, tags);
}
while (1);
return of 0;
}
Booting log printing information:

[4260] cmdline: console =tty0 console=ttyMT0,921600n1 root=/dev/ram vmalloc=496M androidboot.hardware=mt6580 androidboot.verifiedstateboot=green bootopt=64S3,32S1,32S1 print.disable_uart=1 boot.pl_t=1718 bootprof.lk_t=2178 boot_liber

[4260] lk boot time = 2178 ms

[4260] lk boot mode = 0

[4260] lk boot reason = power_key

[4260] lk finished --> jump to linux kernel 32Bit

[4260] [mt_boot] boot_linux_fdt entry:0x80008000, machtype:6580
Summary of boot_linux:

. . Initialize DTB (device tree block);

. . Prepare various cmdline parameters to be passed to the kernel;

. . Close I/D-cache, MMU;

. . Print key information and officially pull up the kernel.

Here, the bootloader two stages are finished!

Bootloader starts a simple summary:

Pre-loader - "lk main things":

1, initialization of DRAM, etc. must be hardware;

2, with flashtool USB handshake, download related detection & sec boot detection;

3, lk loaded into the DRAM, if EL3 is implemented, the atf is loaded into memory;

Jump to lk, if EL3 is achieved, then jump to atf, initialize atf and then jump back to lk initialization;

lk - "The main things kernel do:

Open the MMU, so that I/D-cache, accelerate the execution of lk, display the logo, charging related;

Remove boot.img decompression from the boot partition in the emmc, and remove the root file system (ramdisk), zImage load to the DRAM;

3, parse dtb, write to the specified area of DRAM;

Close the MMU, irq/fiq, turn off the I/D-cache, pull up the kernel.