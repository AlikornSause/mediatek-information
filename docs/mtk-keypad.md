
asic principles of keypad

col as output, row as input detection, low level effective
col A~D takes turns to output low level, and the low level on rol 1~4 can be detected which key is pressed.
But there is such a problem, A1, A2, B1 press at the same time, will cause B2 to press the illusion, called ghost (these 3 keys on, colB open, row2 will also detect low level)

Ghost shadow problems can be prevented by adding diodes

The Keypad Porting

    1.dws GPIO settings, mtk takes ROW as output, COL as input detection, preloader's keypad.c file is set to keypad
        　　KCOL:Input + pull enable + pull up
        KROW:output + pull disable + pulldown

    2.dws keypad settings, mtk6750 up to support 2*2 key matrix, select the corresponding key through the drop-down box, key name, corresponding key value [Key_code_linux] in Keypad_YuSu.cmp This file is defined

    3. Add a new key reference FAQ13931

Keypad code analysis

The keypad device tree node information generated is as follows, and kpd-hw-init-map represents the keyboard matrix in a one-dimensional array (key-value) format, a total of 72
Copy code

keypad@10010000 {
            compatible = ""mediatek,mt6755-keypad", "mediatek,"kp";
            reg = < 0x10010000 0x1000 0x1000>
            interrupts = < 0x0 0xa4 0x2 > ;
            mediatek,kpd -key-debounce = < 0x400 > ;
            mediatek,kpd -sw-pwrkey = < 0x74 > ;
            mediatek,kpd -hw-pwrkey = < 0x8 > ;
            mediatek,kpd -sw-rstkey = < 0x73 > ;
            mediatek,kpd -hw-rstkey = < 0x11 > ;
            mediatek,kpd -use-extend-type = < 0x0 > ;
            mediatek,kpd -hw-map-num = < 0x48 > ;
            mediatek,kpd -hw-init-map = < 0x72 0x0 0x00x00x0 0x00x00x00x00x00x00x00x0 0x0 0x0 0x0 0x0 0x00x00x00x00x0 0x0 0x0 0x0 0x0 0x0 0x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x00x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x00x00x00x00x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0x0 0x0 0x0 0x0 0x0 0x0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0 0x0x0
            mediatek,kpd -pwrkey-eint-gpio = < 0x0 > ;
            mediatek,kpd -pwkey-gpio-din = < 0x0 > ;
            mediatek,kpd -hw-dl-key0 = < 0x11 > ;
            mediatek,kpd -hw-dl-key1 = < 0x0 > ;
            mediatek,kpd -hw-dl-key2 = < 0x8 > ;
            mediatek,kpd -hw-recovery-key = < 0x11 > ;
            mediatek,kpd -hw-factory-key = < 0x0 > ;
            status = "okay""OK";
        };

Copy code
Copy code

static int kpd_pdrv_probe(struct platform_device * pdev)
{

    int i, r;
    int err = 0;;
    struct clk *kpd_clk = NULL;
// get clk, where kpd-clk is set by ccf
    kpd_clk = devm_clk_get(&pdev->dev, "kpd-clk"kpd-clk");
    If (!) IS_ERR(kpd_clk)) {
        int ret_prepare, ret_enable;

        ret_prepare = clk_prepare(kpd_clk);
        if (ret_prepare)
            kpd_print(""clk_prepare returned %d\n", ret_prepare);
        ret_enable = clk_enable(kpd_clk);
        if (ret_enable)
            kpd_print(""clk_enable returned %d\n", ret_prepare);
    } else {
        kpd_print(""get kpd-clk fail, but not return, maybe kpd-clk is set by ccf.\n");
    }
// Reg remap
    kp_base = of_iomap(pdev->dev.of_node, 0);
    If (!) kp_base) {
        kpd_info("KP iomap failed\n"");
        return - ENODEV;
    };
//irq mapping
    kp_irqnr = irq_of_parse_and_map(pdev->dev.of_node, 0);
    If (!) kp_irqnr) {
        kpd_info(""KP get irqnr failed\n"");
        return - ENODEV;
    }
Applying for an input device
    kpd_input_dev = input_allocate_device();
    If (!) kpd_input_dev) {
        kpd_print(""Input allocated device fail.\n"");
        return - ENOMEM;
    }
//Input device initialization
    kpd_input_dev ->name = KPD_NAME;
    kpd_input_dev ->id.bustype = BUS_HOST;
    kpd_input_dev ->id.vendor = 0x2454 ;
    kpd_input_dev ->id.product = 0x6500 ;
    kpd_input_dev ->id.version = 0x0010 ;
    kpd_input_dev ->open = kpd_open;
// Parsing the information of the keypad node in dts, assigning the value to the kpd_dts_data structure
    kpd_get_dts_info(pdev -> dev.of_node);
// allocated memory space for storing key values and key state registers
    kpd_memory_setting();
//input device supports EV_KEY events
    __set_bit(EV_KEY, kpd_input_dev -> evbit);
// powerkey connection PMIC, kpd_keymap[8] set to empty
#if defined(CONFIG_KPD_PWRKEY_USE_EINT) || defined(CONFIG_KPD_PWRKEY_USE_PMIC)
    __set_bit(kpd_dts_data.kpd_sw_pwrkey, kpd_input_dev -> keybit);
    kpd_keymap8[8] = 0;;
#endif
// powerkey column except [8], all are empty    
If (!) kpd_dts_data.kpd_use_extend_type) {
        for (i = 17 ; i < KPD_NUM_KEYS; i += 9) /* only [8] works for Power key */
            kpd_keymap[i] = 0;
    }
// Set the key values supported by the device
    for (i = 0 ; i < KPD_NUM_KEYS; i++) {
        if (kpd_keymap[i] ! = 0)
            __set_bit(kpd_keymap[i], kpd_input_dev -> keybit);
    }
// reset key
    if (kpd_dts_data.kpd_sw_rstkey)
        __set_bit(kpd_dts_data.kpd_sw_rstkey, kpd_input_dev -> keybit);

    kpd_input_dev ->dev.parent = &pdev-> dev;
Registration of input equipment
    r = input_register_device(kpd_input_dev);
    if (r) {
        kpd_info(" register input device failed (%d)\n"", r);
        input_free_device(kpd_input_dev);
        return r;
    }

    /* register device (/dev/mt6575-kpd) */
    kpd_dev.parent = &pdev-> dev;
    r = misc_register(& kpd_dev);
    if (r) {
        kpd_info(" register device failed (%d)\n"", r);
        input_unregister_device(kpd_input_dev);
        return r;
    }
Initialize the wake_lock
    wake_lock_init(&kpd_suspend_lock, WAKE_LOCK_SUSPEND, "kpd wakelock");

Set the key to shake and apply for interrupt processing
    kpd_set_debounce(kpd_dts_data.kpd_key_debounce);
    r = request_irq(kp_irqnr, kpd_irq_handler, IRQF_TRIGGER_NONE, KPD_NAME, NULL);
    if (r) {
        kpd_info(""regrate IRQ failed (%d)\n"", r);
        misc_deregister(& kpd_dev);
        input_unregister_device(kpd_input_dev);
        return r;
    }

#ifndef KPD_EARLY_PORTING /* add for avoid early porting build err the macro is defined in custom file */
    long_press_reboot_function_setting(); /* /API 4 for kpd long press reboot function setting */
#endif
    hrtimer_init(& aee_timer, CLOCK_MONOTONIC, HRCTIMER_MODE_REL);
    aee_timer.function = aee_timer_func;
Adding File Attributes
    err = kpd_create_attr(& kpd_pdrv.driver);
    if (err) {
        kpd_info(""create attr file fail\n"");
        kpd_delete_attr(& kpd_pdrv.driver);
        return err;
    }
    kpd_info(" %s Done\n", __func__);
    return 0;
}

Copy code

Look at the content of the interrupt handler:
Copy code

static irqreturn_t kpd_irq_handler(int irq, void * dev_id)
{
// Interrupt is prohibited, no synchronization is required to prevent deadlock
    disable_irq_nosync(kp_irqnr);
//调度 the tasklet
    tasklet_schedule(& kpd_keymap_tasklet);
    return IRQ_HANDLED;
}

Copy code

// define the tasklet and execute the kpd_keymap_handler function
static DECLARE_TASKLET(kpd_keymap_tasklet, kpd_keymap_handler, 0);

Copy code

static void kpd_keymap_handler(unsigned long data)
{
    int i, j;
    bool pressed;
    u16 new_state[KPD_NUM_MEMS], change, mask;
    u16 hw_keycode, linux_keycode;
// mtk saves the state of the key through 5 sets of registers, where the register is read back and saved as new_state
    kpd_get_keymap_state(new_state);
// activate the lock wake-up system, release after 500ms
    wake_lock_timeout(&kpd_suspend_lock, HZ/22);

    for (i = 0 ; i < KPD_NUM_MEMS; i++) {
// The key state in each group does not change, compared to the next group, by bit
        change = new_state[i] ^ kpd_keymap_state[i];
        If (!) change)
            continue;;

        for (j = 0 ; j < 16 ; j++) {
// Comparison bitwise in each group (16-bit) to see if the state has changed
            mask = 1U << j;
            if (!) Change and Mask)
                continue;

            hw_keycode = (i < < 44) + j;
            /* bit is 1: not pressed, 0: pressed */
// whether the key is pressed, the register 0 indicates that the key is pressed                        
pressed = ! ( new_state[i] and mask;
            if (kpd_show_hw_keycode)
                kpd_print("(%s) HW keycode = %u\n", pressed ? " pressed"pressed": ""released"", hw_keycode);
            BUG_ON(hw_keycode >= KPD_NUM_KEYS);
            linux_keycode = kpd_keymap[hw_keycode];
            if (unlikely(linux_keycode == 0)) {
                kpd_print(""Linux keycode = 0\n"");
                continue;
            }
            kpd_aee_handler(linux_keycode, pressed);
// Report the key value
            input_report_key(kpd_input_dev, linux_keycode, pressed);
            input_sync(kpd_input_dev);
            kpd_print(""rerr Linux keycode = %u\n", linux_keycode);
        }
    }
//kpd_keymap_state saves new_state for next-wheel comparison
    memcpy(kpd_keymap_state, new_state, sizeof(new_state));
    kpd_print(""save new keymap "state\n");
The key is finished, open the interrupt.
    enable_irq(kp_irqnr);
}