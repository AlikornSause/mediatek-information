The Block Dragram

In general, GPIO pin function reuse, can be used as EINT, GPIO, or I2C, SPI, etc., selected by GPIO_MODE.

GPIO_DIR: Controls the direction of the input and output, 0 as input, 1 as output, and 0 by default.

GPIO_DIN: Through the access to the register, you can know whether the input is high or low.

GPIO_OUT: Control output high and low level

GPIO_PULLEN: Does it support up and down?

The mtk documentation does not complete the block dragram, and set the properties of up and down, SMT, slew rate

 

 

Configuration in DWS

Let's look at the GPIO configuration:

    EintMode: Interrupt Mode
    M0~M7: Model selection supported by GPIO
    Def.Mode: Default mode, select the default mode according to the M0~M7 selected later
    InPull En: Does it support up and down?
    InPull Sel High: Select pull-up or pull-down, check means pull-up
    Def.Dir: Input or Outlook
    In: input
    Out: out of put
    OutHigh: High or low output
    SMT#: The SMT Group
    SMT: Whether SMT (schmitt trigger) function is supported, waveform filtration, output square wave or pulse wave, delay hysteresis has the function of noise cancellation. Usually no selection.

Finally generate two header files: cust_gpio_boot.h and cust_gpio_usage.h, take GPIO8 to see the actual content, or more at a glance
Copy code

cust_gpio_boot.h
//Configure for Pin 8
#define GPIO8_MODE GPIO_MODE_00
#define GPIO8_DIR GPIO_DIR_OUT
#define GPIO8_PULLEN GPIO_PULL_DISABLE
#define GPIO8_PULL GPIO_PULULL_DOWN
#define GPIO8_DATAOUT GPIO_OUT_Zero
#define GPIO8_SMT GPIO_SMT_DISABLE

Copy code
Copy code

cust_gpio_usage.h
#define GPIO_FLASH_LED_EN (GPIO8 | 0x80000000)
#define GPIO_FLASH_LED_EN_M_GPIO GPIO_MODE_00
#define GPIO_FLASH_LED_EN_M_PWM GPIO_MODE_01
#define GPIO_FLASH_LED_EN_M_PCC_PPC_IO_IO_MODE_02
#define GPIO_FLASH_LED_EN_M_CONN_MCU_TRST_B GPIO_MODE_04
#define GPIO_FLASH_LED_EN_M_C2K_DM_JTINTP GPIO_MODE_05
#define GPIO_FLASH_LED_EN_M_IO_JTAG_TRSTTN GPIO_MODE_06
#define GPIO_FLASH_LED_EN_M_DBG_MON_A GPIO_MODE_07

Copy code

Initialize gpio in the lk phase
Copy code

void mt_gpio_set_default(void)
{
    // mt_gpio_set_avoid_leakage();
    mt_gpio_set_default_chip();
    // mt_gpio_set_driving();
    // mt_gpio_set_power();
    mutex_init(& gpio_mutex);
    return;
}

void mt_gpio_set_default_chip(void)
{
unsigned pin = 0;;
    for (pin = 0 ; pin < MT_GPIO_BASE_MAX; pin++) {
        /* set GPIOx_MODE */
        mt_set_gpio_mode(0x80000000 + pin ,gpio_array[pin].mode]);

        /* set GPIOx_DIR */
        mt_set_gpio_dir(0x80000000 + pin ,gpio_array[pin].dir);
        // GPIOVER("fwq2.\n");

        /* set GPIOx_PULEN */
        mt_set_gpio_pull_enable(0x80000000 + pin ,gpio_array[pin].pullen);
        // GPIOVER("fwq3.\n");

        /* set GPIOx_PULL */
        mt_set_gpio_pull_select(0x80000000 + pin ,gpio_array[pin].pull);

        /* set GPIOx_DATAOUT */
        mt_set_gpio_out(0x80000000 + pin ,gpio_array[pin].dataout);

        // GPIOVER("fwq5.\n");
        /* set GPIO0_SMT */
        mt_set_gpio_smt(0x80000000 + pin ,gpio_array[pin].smt);
}

Copy code

3, debugging GPIO under the shell

// You can cat check the pin foot state and analyze whether the gpio is consistent with the expected value
cat /sys/devices/ virtual /misc/mtgpio/pin

See the mt_gpio_store_pin function.

IV. MTK Old Time API (MTK does not recommend this method)

Set mode >> Set dir >> Set up up and drop to enable up and down >> Set up pull-up and drop-down

GPIO Set to Interrupt: mode0 >> input >> Up and down according to the actual connection settings
Copy code

mt-plat/mt- gpio.h
Direction direction*/
int mt_set_gpio_dir(unsigned long pin, unsigned long longdir);
int mt_get_gpio_dir(unsigned long pin);

/* pull enable */
int mt_set_gpio_pull_enable(unsigned long pin, unsigned long longenable);
int mt_get_gpio_pull_enable(unsigned long pin);

/* Schmitt trigger */
int mt_set_gpio_smt(unsigned long pin, unsigned long longenable);
int mt_get_gpio_smt(unsigned long pin);

/* IES */
int mt_set_gpio_ies(unsigned long pinlong, unsigned long enable);
int mt_get_gpio_ies(unsigned long pin);

/* pull select */
int mt_set_gpio_pull_select(unsigned long pin, unsigned long longselect););
int mt_get_gpio_pull_select(unsigned long pin);

/* data inversion */
int mt_set_gpio_inversion(unsigned long pin, unsigned long longenable);
int mt_get_gpio_inversion(unsigned long pin);

/* input/output */
int mt_set_gpio_out(unsigned long pin, unsigned long longoutput);
int mt_get_gpio_out(unsigned long pin);
int mt_get_gpio_in(unsigned long pin);

/* mode control */
int mt_set_gpio_mode(unsigned long pin, unsigned long longmode);
int mt_get_gpio_mode(unsigned long pin);

Copy code

The Pinctrl Method

The way to set pinctrl in dts is as follows:
Copy code

and device { 
　　...
　　pinctrl -names = "aaa"aaa", bbb """, ccc"ccc";
　　pinctrl - 0 = <& xxx >
　　pinctrl - 1 = <& yyy > ;
   pinctrl - 2 = <& zzz >
　　...
};
& pio {
    xxx : config0 {
        pins_cmd_dat {
        pins = <PINMUX_GPIO1__FUNC_GPIO1> ; - Set GPIO mode, defined in mtxxxx-pinfunc.h in boot/dts/
        slew -rate = < 0 > ; - Set GPIO dir, 0 to input, 1 to output
        bias-pull-down = < 11 > ; ---set pull-down, drop-down, and the back 11 have no effect.
        input-schmitt-enable = < 0 > ; --set SMT enable        
        };
    };
    yyy : config1 {
        pins_cmd_dat {
        pins = <PINMUX_GPIO1__FUNC_GPIO1>;
        slew -rate = < 1 > ;
        bias-pull-up = < 11 > ;
        output - low; - Set low-level output, only valid when slew-rate is set to 1, output-high is set to high level output
        input-schmitt-enable = < 0 > ;         
        };
    };
    zzz : config2 {
        pins_cmd_dat {
        pins = <PINMUX_GPIO1__FUNC_GPIO1>;
        slew -rate = < 1 > ;
        Bias - disable; - no ups and downs settings, can not coexist with bias-pull-down/up
        output - low;
        input-schmitt-enable = < 0 > ;         
        };
    };
};

Copy code

 

Drive to get pinctrl and configure
Copy code

struct pinctrl* pinctrl0;
struct pinctrl_state* config0, *config1, *config2;

// Get the pinctrl handle
pinctrl0 = devm_pinctrl_get(&pdev-> dev);

// Configure gpio according to the handle, match according to the pinctrl-name property
config0 = pinctrl_lookup_state(pinctrl0, "aaa"");
config1 = pinctrl_lookup_state(pinctrl0, "bbb"");
config2 = pinctrl_lookup_state(pinctrl0, "ccc"");

// Configuration is in effect
pinctrl_select_state(pinctrl0, config0);