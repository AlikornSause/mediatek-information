

1, mtk boot basic process:

Boot rom - "Preloader - "lk - "kernel -" android
The Boot ROM:

Each chip has its own boot rom, boot when it is powered up, and then loader into the internal sram, because the external ram has not yet been initialized, and the preloader is required to initialize.
The Preloader:

vendor/mediatek/proprietary/bootable/bootloader/platform/mt6765/src
init: init.s

Completed, the main four switching system to SVC mode (super user mode), the platform if there is an implementation of EL3, the preloader will run in EL3, otherwise run on EL1, and is responsible for prohibiting irq/fiq, setting stack, etc., and then jump to the main function at the beginning of the C language.
core: main function in main.c starting with C

Complete the basic initialization of various hardware, such as uart, timer, rtc, wdt, mem, pmic, etc.
The boot mode of the system that gets the rtc record, the boot reason, etc., saved to the global variable bootsgs
Security Check, and Security Related
Find the address where lk is loaded into dram (is a fixed address), find the address of the lk partition from ROM,
battery check, if there is no battery while (1)
Jump to lk
Key functions:

bldr_load_images: Locate the lk partition address and the address that lk loaded into the dram, ready to jump to lk
bldr_post_process: Mainly the platform_post_init function inside, which checks whether the battery exists
platform_init: rtc, pmic, wdt, gpio, i2c, buttery, mem, etc. initialization,
Also here through the USB phy listening handshake to determine whether there is USB insertion
lk (little kernel):

After entering lk, some of the hardware may also need to reset the initialization to ensure a relatively clean environment, such as timer.
lk/arch/arm/crt0. S:
lk/kernel/main.c:kmain

Powered by MMU, cache

Enable Uart, Interrupt, Timer, DRAM Banks, wot, Display

Creating a Bootstrap2 Thread
Bootstrap 2:

platform_init: boot mode selection, battery, display logo, backlight opening, setting the software's environment variables

target_init: Empty

Apps_init:
Start_app in app.c under lk/app/app.c to create an app_thread_entry thread

The definitions of __apps_start and __apps_end, which do not exist in all source files, exist in the arch/arm/*.ld link script, and all apps implement a plug-in system by registering in a special segment .apps, which is a very clever design. Any subsequent new app only needs to be registered to the .apps section using the following two macro declarations, traversing the .apps section to get the aboot description, and calling the init function of aboot.

Examples:

APP_START (aboot)

APP_START(mt_boot)

If g_boot_mode is FASTBOOT, go fastboot mode otherwise boot_linux_from_storage()
boot_linux_from_storage()
boot_linux jump to kernel

Which boot_mode is entered here, differentiated by the global variable g_boot_mode?
Platform_init in platform.c:

Global environment variable reading
LED Backlight Disp and Init
Display the first frame logo according to different modes
boot_mode_select:

It will detect whether the power and other buttons are pressed, follow the key in boot_mode.c and key combination to go the corresponding process, if the current start is the USB charger, not the power button, the battery module will wait for the user to press the power button to start.
5 The kernel:

lk jumps to kernel and ramdisk image addresses via boot_linux
Head.s:

Decompression zimage,head.S first initializes self-decompression-related environments such as memory, and then calls decompress_kernel to decompress (./arch/arm/boot/com/pressedmisc.c)
start_kernel:

satrt kernel startup kernel in init/main.c
start_kernel is a general initialization function for any version of the Linux kernel, which initializes a lot of things, outputs Linux versions of the information, sets the architecture-related environment, the initialization of the page table structure, the self-entry port of the system, the initialization of the system IRQ, the initialization of the core scheduler, etc.
Finally, call rest_init:

Call the kernel_init thread, then the kernel initialization is completed after the fork out the init process, and then pull up the init program in ramdisk (ramdisk role), start the task scheduling, enter the user space initialization, the init process fork out the zygote process... until the entire Android startup completes
-------------------------