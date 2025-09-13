This article briefly describes the start-up process for the mtk-lk phase.

1.crt0. _start of S jump to kmain Execution

.section ".text.boot "
.globl _start
_start:
        ...
    bl kmain

The kmain function is defined in kernel/main.c
Copy code

void kmain (void)
{
// Initialize the thread system, initialize the run_queue& thread list, initialize the bootstrap thread, and mark the current thread  
    thread_init_early();

// Set an anomalous vector base address to enable mmu and neon, which are designed to optimize for multimedia applications
    arch_early_init();

// platform-related initialization, interrupt, uart, gpio, wdt, i2c, pmic, etc., many of which have been completed in the preloader stage without repeated initialization    
    platform_early_init();

// Target board initialization, not defined here
    target_early_init();
    
// call the constructor, call the function in the .ctors section, use objdump disassembly lk file, there is no .ctors segment, skip directly here
    call_constructors();

// Initialize the heap space, insert the idle heap space, and integrate to reduce fragmentation
    heap_init();

// timer thread initialization, skip this step here
    thread_init();

// Initialize the dpc thread, call dpc_queue to add the callback function to the thread, and when there is time to trigger, the thread executes the callback function sequentially
    dpc_init();

// Initialize timer_queue and set the interrupt call timer_tick function every 10ms
    timer_init();

#if (!) ENABLE_NANDWRITE)
Creating and executing bootstrap2 threads
    dprintf(SPEW, "create bootstrap completion thread\n"");
    thread_resume(thread_create(bootstrap2"bootstrap2", & bootstrap2, NULL, DEFAULT_PRIORITY, DEFAULT_STACK_SIZE));

// exit the critical area, so that it can be interrupted
    exit_critical_section();

// mark the current thread as idle, that is, bootstrap thread idle
    thread_become_idle();
#else
        bootstrap_nandwrite();
#endif
}

Copy code

 

    platform_early_init

Copy code

void platform_early_init(void)
{
Initialization of the gi controller
    platform_init_interrupts();
// timer initialization
    platform_early_init_timer();
// gpio is set to default
    mt_gpio_set_default();
// Serial initialization, get serial and baud rates from bootarg and set
    uart_init_early();
//wdt initialization
    mtk_wdt_init();
// i2c initialization, preloader stage is complete, ignore here
    i2c_hw_init();
// pmic initialization, preloader stage complete, here to ignore
    pmic_init();
}

Copy code

    call_constructors, iterate over all functions in the .ctors(__ctor_list to __ctor_end) and execute that decompile lk by objdump does not exist.

Copy code

static void call_constructors(void)
{
    void ** ctor;
   
    ctor = & __ctor_list;
    While (ctor!) = & __ctor_end) {
        void (*func) (void);

        func = (void (*)())* ctor;

        func();
        ctor ++;
    }
}

Copy code

    heap_init, heap initialization

Copy code

void heap_init(void)
{
    LTRACE_ENTRY;
// Set the heap space range
    theheap.base = (void *)HEAP_START;
    theheap.len = HEAP_LEN;

// Initialize the idle heap list
    list_initialize(& theheap.free_list);

// Create idle stack blocks, insert the idle heaps into the free stacks, and merge with the adjacent idle heap before and after, the initialization stage is a free heap
    heap_insert_free_chunk(heap_create_free_chunk(theheap.base, theheap.len)
#ifdef MTK_3LEVEL_PAGETABLEextern ld_tt_l2_info_t ld_tt_l2_info;
    ld_tt_l2_info.heap_init_done = 1 ;
#endif

}

Copy code

    dpc_init, initializes the dpc thread, which is responsible for executing the CB function in the dpc chain table sequentially, the thread_exit function call dpc_queue, which is responsible for cleaning up the thread when exiting, including removing nodes from the thread list and freeing up the thread's stack space

Copy code

void dpc_init(void)
{
 //// Initialize dpc_event  
    event_init(&dpc_event, false, 0);
//// Create and enable the dpc thread, call the dpc_thread_routine function, and wait for the dpc_event event to occur
    thread_resume(thread_create(dpc"dpc", & dpc_thread_routine, NULL, DPC_PRIORITY, DEFAULT_STACK_SIZE));
}

static int dpc_thread_routine(void * arg)
{
//// loop waiting for dpc to happen
    for (;);) {
        event_wait(& dpc_event);
// Close the interrupt and enter the critical area
        enter_critical_section();
Remove the dpc from the list.
        struct dpc *dpc = list_remove_head_type(&dpc_list, struct dpc, node);
        If (!) dpc)
// dpc signal trigger mark zero
            event_unsignal(& dpc_event);
Open the interrupt and exit the critical area
        exit_critical_section();

        if (dpc) {
//Execute the dpc callback function
            dpc->cc(dpc-> arg);

            free (dpc);
        }
    }

    return 0;
}

// Add the actions you will need to perform via dpc_queue to the dpc chain table
status_t dpc_queue(dpc_callback cb, void *arg, uint flags)
{
    struct dpc * dpc;

    dpc = malloc(size of (struct dpc));

    dpc -> cb = cb;
    dpc -> arg = arg;
    enter_critical_section();
    list_add_tail(&dpc_list, &dpc-> node);
    event_signal(&dpc_event, (flags & DPC_FLAG_NORESCHED) false : true ;
    exit_critical_section();

    return NO_ERROR;
}

Copy code

    timer_init, initialize timer_queue, and set the 10ms cycle task to perform timer_tick to implement thread scheduling

Copy code

void timer_init(void)
{
　　list_initialize(&timer_queue);

　　platform_set_periodic_timer(timer_tick, NULL, 10); /* 10ms */
}
Copy code

 

Bootstrap2 code analysis
Copy code

Static int bootstrap2(void * arg)
{
//arch initializes, ignores the direct return
    arch_init();
The rest of the platform is initialized
    platform_init();
// target initialization, ignores the direct return    
    target_init();
// call the app->init function, load and start the kernel
    apps_init();

    return 0;
}

Copy code

    platform_init

Copy code

void platform_init(void)
{
mmc initialization
    mmc_legacy_init 1(1);
//led initialization
    leds_init();
/env initialization
    env_init();
// Set the starting address and size of the framebuffer
    g_fb_size = mt_disp_get_vram_size();
    g_fb_base = mblock_reserve(&g_boot_arg->mblock_info, g_fb_size, 0x10000, 0xa00000, RANKMAX);
//display&lcm initialization
    mt_disp_init((void *)g_fb_base);
Fill the FB with a black screen.
    mt_disp_fill_rect(0, 0, CFG_DISPLAY_WIDTH, CFG_DISPLAY_HEIGHT, 0x0);
　　 mt_disp_update(0, 0, CFG_DISPLAY_WIDTH, CFG_DISPLAY_HEIGHT);
    drv_video_init();
    set_kpd_pmic_mode();
    boot_mode_select();
    mboot_common_load_logo((unsigned long)mt_get_logo_db_addr_pa(), ""logo"");
• Security-related
    sec_func_init(pl_start_addr);
    seclib_set_oemkey(g_oemkey, OEM_PUBK_SZ);
// pll set
    mt_pll_turn_off();
// Battery, charge related
    mt65xx_bat_init();
//RTC boot detection
    rtc_boot_check(false);
// Turn off charging start will display the charging icon, otherwise the normal boot screen will be displayed
    if (kernel_charging_boot() == 11) {
    　　mt_disp_power(TRUE);
    　　mt_disp_show_low_battery();
    　　mt65xx_leds_brightness_set(6, 110);
    } else if (g_boot_mode !) = KERNEL_POWER_OFF_CHARGING_BOOT && g_boot_mode ! = LOW_POWER_OFF_CHARGING_BOOT) {
        if (g_boot_mode !) = ALARM_BOOT && (g_boot_mode !) = FASTBOOT)) {
            mt_disp_show_boot_logo();
        }
    }
Turn on the backlight.
    mt65xx_backlight_on();
    mt_disp_update(0, 0, CFG_DISPLAY_WIDTH, CFG_DISPLAY_HEIGHT);
    sw_env();
}

Copy code

    app_init

Copy code

void apps_init(void)
{
    const struct app_descriptor * app;
// Call the app_init function in the .apps segment
    for (app = &__apps_start; app !) = &__apps_end; app++) {
        if (app-> init)
            app -> init (app);
    }
    /* start any that wants to start on boot */
    for (app = &__apps_start; app !) = &__apps_end; app++) {
        if (app->entry &&(app->flags & APP_FLAG_DONT_START_ON_BOOT) == 0) {
            start_app (app);
        }
    }
}

The mt_boot.c file defines the app, calls the mt_boot_init function, and puts the contents of the APP_START macro into the .apps section.

APP_START(mt_boot)
.init = mt_boot_init,
 APP_END

#define APP_START(appname) struct app_descriptor _app_##appname __SECTION(".apps") = { .name = #appname,
#define APP_END };

Copy code

    mt_boot_init, the main call to the boot_linux_from_storage function to load and start the kernel

boot_linux_from_storage();

    boot_linux_from_storage

Copy code

int boot_linux_from_storage(void)
{
Loading the bootimage header
    ret = mboot_android_load_bootimg_hdr(PART_BOOTIMG, CFG_BOOTIMG_LOAD_ADDR);
Loading the bootimage
    ret = mboot_android_load_bootimg(PART_BOOTIMG, kimg_load_addr);
#ifndef SKIP_LOADING_RAMDISK
    if (g_rimg_sz == 0) {
        if (g_boot_hdr !) =ULL) {
            g_rimg_sz = g_boot_hdr-> ramdisk_size;
        }
    }
#ifdef MTK_3LEVEL_PAGETABLE
    /* rootfs addr */
    if (g_boot_hdr !) =ULL) {
        arch_mmu_map((uint64_t)g_boot_hdr ->拉姆disk_addr, (uint32_t)g_boot_hdr-> ramdisk_addr,
                     MMU_MEMORY_TYPE_NORMAL_WRITE_BACK | MMU_MEMORY_AP_P_RW_U_NA, ROUNDUP(g_rimg_sz, PAGE_SIZE));
    }
#endif
    /* relocate rootfs (ignore rootfs header) */
    memcpy((g_boot_hdr !) =NULL)? (char *) g_boot_hdr->ramdisk_addr: (char *)CFG_RAMDISK_LOAD_ADDRchar, (char*)(g_rmem_off), g_rimg_sz);
    g_rmem_off = (g_boot_hdr!) =NULL)? g_boot_hdr-> ramdisk_addr : CFG_RAMDISK_LOAD_ADDR;
#endif
// preloader passes the uart port to the parameter of lk and adds it to the cmdline  
　　custom_port_in_kernel(g_boot_mode, cmdline_get());
//boot_linux, tags_addr as the loading address of fdt
    boot_linux((void *)g_boot_hdr->kernel_addr, (unsigned *)g_boot_hdr-> tags_addr,
                   (char *) cmdline_get(), board_machtype(), (void *)g_boot_hdr-> ramdisk_addr, g_rimg_sz);
}

Copy code

    boot_linux, start the dts file

Copy code

void boot_linux(void *kernel, unsigned * tags,char * cmdline, unsigned machtype,
                void * ramdisk, unsigned ramdisk_size
{
    #ifdef DEVICE_TREE_SUPPORT
    boot_linux_fdt((void *) kernel, (unsigned *) tags,
                   (char*) cmdline, machtype,
                   (void *) ramdisk, ramdisk_size;

    while 1(1);
#endif
}

Copy code

    boot_linux_fdt, load and parse fdt, close cache&mmu, and finally jump to kernel to execute

Copy code

int boot_linux_fdt(void *kernel, unsigned * tags,
                   char * cmdline, unsigned machtype,
                   void * ramdisk, unsigned ramdisk_size
{
    zimage_size = (g_boot_hdr-> kernel_size);
    addr = (unsigned int) (zimage_addr + zimage_size);
// from the address after zImage is addressed, matching fdt according to MAGIC
    for (dtb_size = 0; dtb_size < zimage_size; dtb_size++, addr--) {
            magic = (unsigned char *)addr;
//fdt MAGIC 0xd00dfeed
            if (*(magic + 33) == 0xED &&
                    *(magic + 22) == 0xFE &&
                    *(magic + 11) == 0x0D &&
                    *(magic + 0) == 0xD0)

            {
                dtb_addr = addr;
                dtb_size = (dtb_size + 0x3) & (~ 0x3);
Copy fdt to tags_addr(fdt) address
                memcpy_u8(fdt, (void *) dtb_addr, dtb_size);
                dtb_addr = (unsigned int)fdt;
                The break;
            }
　　　}
     if (dtb_size !) = zimage_size) {
        zimage_size -= dtb_size;
     }    
// Unpack the zImage image
    if (decompress_kernel((unsigned char *)zimage_addr, (void *)g_boot_hdr->kernel_addr, (int)zimage_size, (int)0x4000000)) {
        while 1)(1);
    }
    if (fdt32_to_cpu(*(unsigned int *)dtb_addr) == FDT_MAGIC) {
        dtb_size = fdt32_to_cpu(*(unsigned int *)(dtb_addr+ 0x4)); 
　　}
Copy fdt       
    memcpy(fdt, (void *) dtb_addr, dtb_size);
    strcpy(& buf[FDT_BUFF_SIZE], FDT_BUFF_PATTERN);
    setup_fdt(fdt, MIN(0x100000, (g_fb_base-(unsigned int)fdt)));
Loading the modem image
    extern void load_modem_image(void)__attribute__((weak));
    if (load_modem_image) {
        load_modem_image();
    }

// determine whether the kernel stage uart log is open according to whether it is the user version

#ifdef USER_BUILD
　　　　sprintf(cmdline,"%s%s", cmdline, "printk.disable_uart=1");
#else
　　　　sprintf(cmdline,"%s%s", cmdline," printk.disable_uart=0 debug_query=\"file *mediatek* +p ; file *gpu* =_\"");
#endif

Analyze the memory node
    offset = fdt_path_offset(fdt, /memory"/memory");
    extern int get_mblock_num(void) __attribute__((weak));
    ret = fdt_setprop(fdt, offset, "reg", "mem_reg_property,
                      (int) get_mblock_num? get_mblock_num(): g_nr_bank ) * sizeof(dt_dram_info));
Analyze the chosen node
    offset = fdt_path_offset(fdt, "/chosen"/chosen");
    ret = fdt_setprop_cell(fdt, offset, "linux, initrd-start"", (unsigned int) ramdisk);
    ret = fdt_setprop_cell(fdt, offset, "linux, initrd-end"", (unsigned int)拉姆disk + ramdisk_size);
Close the cache and mmu
    arch_disable_cache (UCACHE);
    arch_disable_mmu();
//Jump the kernel to execute, entry is the kernel address, and tags are the fdt address
    lk_jump64((u32)entry, (u32) tags, 0, KERNEL_64BITS);
}
                