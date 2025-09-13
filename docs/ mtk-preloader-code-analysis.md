Here is a brief introduction to the start-up process of the preloader, and the implementation part of the ATF can be found at https://blog.csdn.net/chenying126/article/details/78638944.

1. Link_descriptor.ld defines the entry function of the preloader

OUTPUT_ARCH(arm)

ENTRY(_start)

Init.S defines _start and jumps to main execution
Copy code

.globl _start
_start:
    B resethandler
/* 
Set up the svc32 mode 
:: Discontinuation of Fiq&IRQ 
* Clear BSS 
The setup stack 
* Jump to main execution 
*/        
    ...
The entry:
    LDR r0, = bldr_args_addr　　
    B main

Copy code

3.main function, cut part of the code
Copy code

void main(u32 * arg)
{/* Get the bldr argument */
    p_bldr_param = & bldr_param;
// in the _start function, pass bldr_args_addr as an argument to main, where 0 is
    memcpy((void *) p_bldr_param,(void*) *arg, sizeof(bl_param_t));
The necessary hardware initialization
    mtk_uart_init(UART_SRC_CLK_FRQ, CFG_LOG_BAUDRATE);    
bldr_pre_process();
//usb/uart handshake, no in-depth look
    handler.priv = NULL;
    handler.attr = 0;
    handler.cb = bldr_cmd_handler;
    bldr_handshake(& handler);
//trustzone initialization 1
    trustzone_pre_init();
Loading the ATF&LK image
    bldr_load_images(&jump_addr)
Check whether the battery is plugged in and initializes the bootarg
    bldr_post_process();
//trustzone initialization 2, initialize atf_boot_arg
    trustzone_post_init();
//jump_arg definition, passed as an argument to bldr_jump64
    jump_arg = (u32) &(g_dram_buf-> boottag);
// Jump to ATF, lk to perform the follow-up process
    bldr_jump64(jump_addr, jump_arg, sizeof(boot_arg_t));
}

Copy code

    bldr_pre_process
    Copy code

    static void bldr_pre_process(void)
    {
    //Initialize the necessary hardware devices, timer/uart/pll/pmic, etc.
        platform_pre_init();
        g_boot_mode = NORMAL_BOOT;
    //Initialize wdt, keypad, DRAM, mmc
        platform_init();
    // Start device partition initialization
        part_init();
        part_dump();
    //Initialization of security lib
        sec_lib_init();
     }
    　　

    Copy code

    void platform_init(void)
    {
        mtk_wdt_init(); -- watchdog initialization
        set_kpd_pmic_mode(); ----keypad pmic mode support
        g_boot_reason = reason = platform_boot_status(); -- detects startup status
        if (reason == BR_RTC || reason == BR_POWER_KEY || reason == BR_USB || reason == BR_WDT || reason == BR_WDT_BY_PASS_PWK || reason= BR_2SEC_REBOOT)
            rtc_bbpu_power_on(); --bbpu refers to the baseband power-up, calling the function to lock the RTC PWBB to keep the device powered at all the time, and the power key will not be turned off.
        mt_mem_init(); --DRAM
        init_dram_buffer(); --DRAM buffer
        ram_console_init(); --ram console
        ret = boot_device_init(); --emmc
        mt_usb_phy_init(); --usb
        mt_usb11_phy_savecurrent();
        bootarg.dram_rank_num = get_dram_rank_nr(); --save DRAM information into bootarg
        get_dram_rank_size(bootarg.dram_rank_size);
        get_orig_dram_rank_info(& bootarg.orig_dram_info);
        setup_mblock_info(&bootarg.mblock_info, &bootarg.orig_dram_info, & bootarg.lca_reserved_mem);
    }

    Copy code
    Copy code

    void platform_pre_init(void)
    {
        mtk_timer_init(); --timer
        mt_pll_init(); --pll   
        mtk_uart_init(UART_SRC_CLK_FRQ, CFG_LOG_BAUDRATE); --uart
        pwrap_init_preloader(); --pwrapp
        i2c_hw_init(); --i2c
        pmic_ret = pmic_init(); --pmic
        mt_pll_post_init(); --post pll
        PMIC_enable_long_press_reboot(); --Restart by long press
    }

    Copy code
    Copy code

 

    bldr_load_images
    Copy code

    static int bldr_load_images(u32 * jump_addr)
    {
    // Load lk to DRAM, CFG_UBOOT_MEMADDR defined in default.mak, CFG_UBOOT_MEMADDR :=0x4600000
    // lk entry address is set to CFG_UBOOT_MEMADDR
    #elif CFG_LOAD_UBOOT
        addr = CFG_UBOOT_MEMADDR;
        ret = bldr_load_part_lk(bootdev, &addr, & size); *jump_addr = addr;
    #endif
    // Load ATF to SRAM, define CFG_ATF_ROM_MEMADDR :=0x00101000-0x800-0x800-0x240 in default.mak
    // tee_entry_addr set to CFG_ATF_ROM_MEMADDR
    #if CFG_ATF_SUPPORT
        addr = CFG_ATF_ROM_MEMADDR;
        ret = bldr_load_tee_part(" "tee1", "bootdev, &addr, 0, & size);
        addr = CFG_ATF_ROM_MEMADDR;
        ret = bldr_load_tee_part(" "tee2", "bootdev, &addr, 0, & size); #endif
    }

    Copy code
    bldr_post_process

    static void bldr_post_process(void)
    {
        platform_post_init();
    }

    Copy code

    void platform_post_init(void)
    {
    #if CFG_BATTERY_DETECT
    // normal boot battery detection
        if (g_boot_mode == NORMAL_BOOT && ! hw_check_battery() && usb_accessory_in()) {
    Turn off pre-charger lead
            pl_close_pre_chr_led();
    // Enables mandatory charging mode
            pl_charging 1(1);
            do {
                mdelay (300);
    Recirculation to detect the presence of batteries
                if (hw_check_battery())
                    The break;
    Feed the dog.
                platform_wdt_all_kick();
            } while 1(1);
    Turn off the forced charging mode.
            pl_charging(0);
        }
    #endif   
    // Set bootarg as a feed to lk 
    platform_set_boot_args();
    }

    Copy code
    bldr_jump64
    Copy code

    void bldr_jump64(u32 addr, u32 arg1, u32 arg2)
    {
    //Feed the dog to prevent time-out restarting
        platform_wdt_kick();
    Call jump to jump to ATF, then jump to lk and start the lk journey
    //// jumparch64 is defined in init.S
    　　trustzone_jump(addr, arg1, arg2);
    }

    Copy code

Preloader stage some common settings

    Serial port settings

    Define the output serial port in cut_bldr.mak
        CFG_UART_LOG : = UART2
    defaultThe serial port baud rate is defined in default.mak
        CFG_LOG_BAUDRATE : = 921600

    Open the debug timestamp to see the running time for each stage

    Add to platform/<platform>/makefile.mak
    C_OPTION += -DPL_PROFILING

    Configure the mcp

    in customer/<project>/inc/cust_Memorydevice.h
        #define CS_PART_NUMBER[0] xxx0
        #define CS_PART_NUMBER[1] xxx1
    The mcp model is in the Part_Number of preloader\tools\emigen\MT6755\MemoryDeviceList_<platform>.xls, which is compatible with two different types of flash.

    Select the MtK validated chip when selecting

