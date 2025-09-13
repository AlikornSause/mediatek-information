I.mtk display architecture

When analyzing the code, you will see the file at the beginning of ddp-xxx, ddp refers to the display data path, the following is the ddp structure of 6582, the older chip, the new is not found, but the general process should be similar.

    1 – The Rotator

　　Image rotation, support for multiple directions, also support local rotation

    2. The scaler

　　Image zoom, horizontal vertical zoom

    The Color Engine

　　Image color processing, PQ processing, change brightness color coordinates, etc.

    4. OVL (overlayer)

　　Data entry: direct link scaler format, YUV or RGB;memory source format. Can be entered directly from the parent module SCL or PQ directly from memory

　　Supports 4 groups of players: support ROI (region of interest), customize the size, starting address, and display area of each layer

　　Supports data remaps: such as conversion between RGB and BGR

　　Support for data type conversion: for example YUV to RGB

    5. WDMA (write DMA)

　　The module is responsible for data writing to DRAM, OVL->WDMA1 implementation screenshot function

    6. RDMA (read DMA)

　　Modules are responsible for writing data from DRAM to display modules such as DSI, DPI, DBI (these are MIPI display interface types)

　　RDMA0 supports two types of inputs, direct link and memory input; RDMA1 only supports memory input

    7. BLS (backlight related)

　　Adjust the backlight by pwm and other adjustments, change the backlight brightness (CABC) according to the picture display content

Some basic concepts of display

Video mode and command mode

    　　Video mode: Displays the data stream directly to the lcd via driver IC, for real-time data
    　　command mode: The data is updated to ram and then refreshed from ram to LCD. <1> This mode requires ic with ram, and when the platform does not have data updates, the display content is updated from ram to LCD, saving power consumption. <2>1/2 or 1/3 ram (ram size 1/2 1/3) can realize the platform's smaller data input, output a higher resolution effect, platform side compression display data, driver IC decompression data and display to LCD.

2. DSI, DBI and DPI

    　　DSI, serial interface for higher data transmission
    　　DPI, parallel interface, real-time transmission
    　　DBI, parallel interface, driver IC with ram

Types of Video Mode

　　

    　 Non-Burst Mode with Sync Pulses: Syntactic pulse included in transfers

    　　Non-Burst Mode with Sync Events: Compared to a normal Sync Event

    　　Burst mode : The rest of the time the RGB signal is transmitted on the scan line is LP11 mode

4. MIPI DSI Interface PLL Calculation

　　Total data volume = (VS+VBP+VACT+VFP)*(HS+HBP+HACT+HFP)* fps * format_bit(format_bit based on a pixel data bit, mostly 24 bits, RGB888)

　　The amount of data per lane = total data volume/lane number

　　DSI is a differential signal, a clock inside the double-sampling, transmission of 2bit data

　　The final PLL rate is 2 per lane data.

　　

Third, lcm in lk to add a new drive

    1. The /dev/lcm/mtxx_lcm_list contains such an array of structures, and the data defines various lcm devices. For example, the red is the new lcm.

Copy code

LCM_DRIVER *lcm_driver_list[] = {

#if defined(NT35595_FHD_DSI_CMD_TRULY_8163)
    &nt35595_fhd_dsi_cmd_truly_8163_lcm_drv,
#endif

#if defined(OTM1284A_HD720_DSI_VDO_TM)
    & otm1284a_hd720_dsi_vdo_tm_lcm_drv,
#endif
#if defined(R69338_FHD_DSI_VDO_JDI)
    and r69338_fhd_dsi_vdo_jdi_drv,
#endif
#if defined(FT8707_FHD_DSI_VDO_LGD)
    & ft877_fhd_dsi_vdo_lgd_drv,
#endif

#if defined(OTM1285A_HD720_DSI_VDO_TM)
    & otm1285a_hd720_dsi_vdo_tm_lcm_drv,
#endif
   ...
}

Copy code

    2. Add the drive code for nt35595 and intercept the LCM_DRIVER part of the code

Copy code

LCM_DRIVER nt35595_fhd_dsi_cmd_truly_8163_lcm_drv = {
    .name = "nt35595_fhd_dsi_cmd_truly_8163"nt35595_fhd_dsi_cmd_truly_8163",
    .set_util_funcs = lcm_set_util_funcs,
    .get_params = lcm_get_params,
    .init = lcm_init,
    .suspend = lcm_suspend,
    .resume = lcm_resume,
    .init_power = lcm_init_power,
    .resume_power = lcm_resume_power,
    .suspend_power = lcm_suspend_power,
#if (LCM_DSI_CMD_MODE)
    .update = lcm_update,
#endif

};

Copy code

    3. Add a new lcm to /project/xx.mk and initialize the corresponding driver according to the name

CUSTOM_LK_LCM=" nt35595_fhd_dsi_cmd_truly_8163nt35595_fhd_dsi_cmd_truly_8163"

 

IV. lk display code analysis

1.platform_init code analysis
Copy code

The size of the framebuffer
g_fb_size = mt_disp_get_vram_size();
The starting address of the framebuffer
g_fb_base = mblock_reserve(&g_boot_arg->mblock_info, g_fb_size, 0x10000, 0xa00000, RANKMAX);
//mtk display system initialization
mt_disp_init((void *)g_fb_base);
// FB pre-populated black
mt_disp_fill_rect(0, 0, CFG_DISPLAY_WIDTH, CFG_DISPLAY_HEIGHT, 0x0);
Update the FB content to the lcm
mt_disp_update(0, 0, CFG_DISPLAY_WIDTH, CFG_DISPLAY_HEIGHT);
mboot_common_load_logo((unsigned long)mt_get_logo_db_addr_pa(), ""logo"");
// Select the loaded logo according to the start method and fill it into FB
mt_disp_show_boot_logo();
Turn on the backlight.
mt65xx_backlight_on();
mt_disp_update(0, 0, CFG_DISPLAY_WIDTH, CFG_DISPLAY_HEIGHT);

Copy code

2. First, let’s look at the following structure.
Copy code

// LCM_DRIVER, lcm related to a series of operating functions
typedef struct {
    const char * name; -- used to match lcm
    void (*set_util_funcs) (const LCM_UTIL_FUNCS * util); -- Set the lcm operation, gpio, reset, delay, write/read cmd
    void (*get_params) (LCM_PARAMS * params); - Get lcm parameters, interfaces, resolution, porch, PLL clock, data format, etc.

    void (*init) (void); --lcm initialization, generally initialization of power-up reset
    void (*suspend) (void); --pm-related
    void (*resume) (void);

    /* for power-on sequence refinement */
    void (*init_power) (void); ---up initialization
    void (*suspend_power) (void);
    void (*resume_power) (void);

    void (*update) (unsigned int x, unsigned int inty, unsigned int width, unsigned int intheight); -- Set the display area (x,y)->(x+width, y+height) to use only in command mode
    unsigned int (*compare_id) (void);
    void (*parse_dts) (const LCM_DTS *DTS, unsigned char force_update); - parses the device tree

    /* ///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
    void (*set_backlight) (unsigned int level); ---backlight-related function
    void (*set_backlight_cmdq) (void *handle, unsigned int level)
    void (*set_pwm) (unsigned int divider)
    unsigned int (*get_pwm) (unsigned in dividet)
    void (*set_backlight_mode) (unsigned int mode)
    /*  ///////////////////////// /////////////////////////////////////////////////////////////

    int (*adjust_fps) (void *cmdq, int fps); /*  ///////////ESD_RECOVERY////////////////////// ///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
    unsigned int (*esd_check) (void); --ESD detection related, open the function, the system will periodically detect lcm register state, state NG will reset lcm
    unsigned int (*esd_recover) (void);
    unsigned int (*check_status) (void);
    unsigned int (*ata_check) (unsigned char * buffer);
    void (*read_fb) (unsigned char * buffer);
    int (*ioctl) (LCM_DRV_IOCTL_CMD cmd, unsigned int data);
    /* ///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

    void (*enter_idle) (void)
    void (*exit_idle) (void);
    void (*change_fps) (unsigned int mode)

    /* //switch mode */
　　 void *(*switch_mode) (int mode); - for switching mode, command mode and video modevoid (*set_cmd) (void *handle, int *mode, unsigned int cmd_num);
    void (*set_lcm_cmd) (void *handle, unsigned int *lcm_cmd, unsigned int int*lcm_cm,
                         unsigned int * lcm_value);
    /*  /////////////PWM///////////////////////////// ///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
    void (*set_pwm_for_mix) (int enable);
lCM_DRIVER;

Copy code
Copy code

//LCM_PARAMS,lcm参数设置
typedef struct {
    LCM_TYPE type;　　--lcm的接口类型，分为DSI、DBI、DPI        
    LCM_CTRL ctrl;   --lcm寄存器的访问方式，普遍通过MIPI LP下指令，也有的支持spi/i2c等接口访问   
    LCM_INTERFACE_ID lcm_if;　　--lcm的接口id，分为DSI0、DSI1、dual port DSI、DBI0、DPI0、DPI1
    LCM_INTERFACE_ID lcm_cmd_if;　　--cmd模式接口，和lcm_if一致
    /* common parameters */
    unsigned int lcm_x;　　--（lcm_x,lcm_y）定义显示的起始pixel，（virtual_width,virtual_height）or（width，height）定义显示区域的宽和高
    unsigned int lcm_y;　　
    unsigned int width;
    unsigned int height;
    unsigned int virtual_width;　　
    unsigned int virtual_height;
    unsigned int io_select_mode;    /* DBI or DPI should select IO mode according to chip spec */

    /* particular parameters */
    LCM_DBI_PARAMS dbi;　　--DBI参数
    LCM_DPI_PARAMS dpi;　　--DPI参数
    LCM_DSI_PARAMS dsi;　　--DSI参数
    unsigned int physical_width;
    unsigned int physical_height;
    unsigned int od_table_size;
    void *od_table;　　--光学相关表格，gamma节点
} LCM_PARAMS;

Copy code
Copy code

typedef struct {
    LCM_PARAMS          *params;　　
    LCM_DRIVER          *drv;　　
    LCM_INTERFACE_ID    lcm_if_id;　　--接口id　　  
    int                 module;
    int                 is_inited;　　--lcm是否初始化
    int                 is_connected;　　--lcm是否连接
} disp_lcm_handle, *pdisp_lcm_handle;

Copy code

 
Copy code

//ddp内容结构体
typedef struct {
    int                             state;　　
    int                         need_trigger_overlay;　　--overlay是否需要触发
    DISP_PRIMARY_PATH_MODE  mode;　　--ddp模式，这里选择DIRECT_LINK_MODE
    unsigned int                    last_vsync_tick;　　
#ifndef DDP_LK_BOOT
    struct mutex                    lock;
#endif
    disp_lcm_handle *               plcm;　　--lcm相关
    cmdqRecHandle               cmdq_handle_config;　　--配置线程cmdq句柄
    cmdqRecHandle               cmdq_handle_trigger;　　--触发线程cmdq句柄
    disp_path_handle                    dpmgr_handle;　　--ddp manager句柄
    disp_path_handle                ovl2mem_path_handle;
} display_primary_path_context;

Copy code

 
Copy code

//ddp handle结构体
typedef struct {
    cmdqRecHandle           cmdqhandle;　　--配置线程cmdq句柄
    int                     hwmutexid;　　
    int                     power_sate;　　--是否上电
    DDP_MODE                mode;　　--分为video和cmd mode,这里为video mode
    //struct mutex            mutex_lock;
    DDP_IRQ_EVENT_MAPPING   irq_event_map[DISP_PATH_EVENT_NUM];　　--event与irq映射数组
    DPMGR_WQ_HANDLE         wq_list[DISP_PATH_EVENT_NUM];　　--waitqueue数组，每类事件对应一个wq
    DDP_SCENARIO_ENUM       scenario;　　--ddp index，根据index从ddp二维数组获得ddp
    disp_ddp_path_config    last_config;　　--overlay相关
} ddp_path_handle_t, *ddp_path_handle;

//disp_ddp_path_config

typedef struct {
// for ovl
　　unsigned int ovl_dirty;　　--模块bypass的标志
　　unsigned int rdma_dirty;
　　unsigned int wdma_dirty;
　　unsigned int dst_dirty;
　　OVL_CONFIG_STRUCT ovl_config[4];
　　RDMA_CONFIG_STRUCT rdma_config;
　　WDMA_CONFIG_STRUCT wdma_config;
　　LCM_DSI_PARAMS dsi_config;
　　LCM_DPI_PARAMS dpi_config;
　　unsigned int lcm_bpp;
　　unsigned int dst_w;
　　unsigned int dst_h;
} disp_ddp_path_config;



//display相关事件

typedef enum{
　　DISP_PATH_EVENT_FRAME_START = 0,
　　DISP_PATH_EVENT_FRAME_DONE,
　　DISP_PATH_EVENT_FRAME_REG_UPDATE,
　　DISP_PATH_EVENT_FRAME_TARGET_LINE,
　　DISP_PATH_EVENT_FRAME_COMPLETE,
　　DISP_PATH_EVENT_FRAME_STOP,
　　DISP_PATH_EVENT_IF_CMD_DONE,
　　DISP_PATH_EVENT_IF_VSYNC,
　　DISP_PATH_EVENT_AAL_TRIGGER,
　　DISP_PATH_EVENT_COLOR_TRIGGER,
　　DISP_PATH_EVENT_NUM,
　　DISP_PATH_EVENT_NONE = 0xff,
}DISP_PATH_EVENT;
Copy code
Copy code

//定义了支持的ddp num，即mtk支持这么多种显示方案，每种显示方案对应由不同的模块组成，构成一个二维数组，module_list_scenario
typedef enum {
    DDP_SCENARIO_PRIMARY_DISP = 0,
    DDP_SCENARIO_PRIMARY_RDMA0_COLOR0_DISP,
    DDP_SCENARIO_PRIMARY_RDMA0_DISP,
    DDP_SCENARIO_PRIMARY_BYPASS_RDMA,
    DDP_SCENARIO_PRIMARY_OVL_MEMOUT,
    DDP_SCENARIO_PRIMARY_DITHER_MEMOUT,
    DDP_SCENARIO_PRIMARY_UFOE_MEMOUT,
    DDP_SCENARIO_DISPLAY_INTERFACE,
    DDP_SCENARIO_PRIMARY_ALL,
    DDP_SCENARIO_SUB_DISP,
    DDP_SCENARIO_SUB_RDMA1_DISP,
    DDP_SCENARIO_SUB_OVL_MEMOUT,
    DDP_SCENARIO_SUB_ALL,
    DDP_SCENARIO_MAX
} DDP_SCENARIO_ENUM;
int module_list_scenario[DDP_SCENARIO_MAX][DDP_ENING_NUM] = {
　　/*PRIMARY_DISP*/ {DISP_MODULE_OVL0, DISP_MODULE_COLOR0, DISP_MODULE_CCORR, DISP_MODULE_AAL, DISP_MODULE_GAMMA, DISP_MODULE_DITHER, DISP_MODULE_RDMA0, DISP_MODULE_PWM0, DISP_MODULE_DSI0, -1, -1, -1},
　　/*PRIMARY_RDMA0_COLOR0_DISP*/ {DISP_MODULE_RDMA0, DISP_MODULE_COLOR0, DISP_MODULE_CCORR, DISP_MODULE_AAL, DISP_MODULE_GAMMA, DISP_MODULE_DITHER,DISP_MODULE_UFOE, DISP_MODULE_PWM0, DISP_MODULE_DSI0, -1, -1, -1},
　　/*PRIMARY_RDMA0_DISP*/ {DISP_MODULE_RDMA0, DISP_MODULE_DSI0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1},
　　/*PRIMARY_BYPASS_RDMA*/ {DISP_MODULE_OVL0, DISP_MODULE_COLOR0, DISP_MODULE_CCORR, DISP_MODULE_AAL, DISP_MODULE_GAMMA, DISP_MODULE_DITHER, DISP_MODULE_UFOE, DISP_MODULE_PWM0, DISP_MODULE_DSI0, -1, -1, -1},
　　/*PRIMARY_OVL_MEMOUT*/ {DISP_MODULE_OVL0, DISP_MODULE_WDMA0, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1},
　　/*PRIMARY_DITHER_MEMOUT*/ {DISP_MODULE_OVL0, DISP_MODULE_COLOR0, DISP_MODULE_CCORR, DISP_MODULE_AAL, DISP_MODULE_GAMMA, DISP_MODULE_DITHER, DISP_MODULE_WDMA0, -1, -1, -1, -1, -1},
　　/*PRIMARY_UFOE_MEMOUT*/ {DISP_MODULE_OVL0, DISP_MODULE_COLOR0, DISP_MODULE_CCORR,DISP_MODULE_AAL, DISP_MODULE_GAMMA, DISP_MODULE_DITHER, DISP_MODULE_RDMA0, DISP_MODULE_UFOE, DISP_MODULE_WDMA0,-1, -1, -1},
　　/*SUB_DISP*/ {DISP_MODULE_OVL1, DISP_MODULE_RDMA1, DISP_MODULE_DPI, -1,-1,-1,-1,-1,-1,-1,-1},
　　/*SUB_RDMA1_DISP*/ {DISP_MODULE_RDMA1, DISP_MODULE_DPI, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1},
　　/*SUB_OVL_MEMOUT*/ {DISP_MODULE_OVL1, DISP_MODULE_WDMA1, -1,-1,-1,-1,-1,-1,-1,-1,-1,-1},
　　/*PRIMARY_ALL*/ {DISP_MODULE_OVL0, DISP_MODULE_WDMA0, DISP_MODULE_COLOR0,DISP_MODULE_CCORR, DISP_MODULE_AAL, DISP_MODULE_GAMMA, DISP_MODULE_DITHER,DISP_MODULE_RDMA0,DISP_MODULE_PWM0, DISP_MODULE_DSI0, -1, -1},
　　/*SUB_ALL*/ {DISP_MODULE_OVL1, DISP_MODULE_WDMA1, DISP_MODULE_RDMA1, DISP_MODULE_DPI, -1,-1, -1,-1,-1,-1, -1,-1},
　　/*MULTIPLE_OVL*/ {DISP_MODULE_OVL1, DISP_MODULE_OVL0, DISP_MODULE_WDMA0, -1, -1, -1, -1, -1, -1,-1,-1,-1},
};

Copy code

 

 

3.代码分析

<3.1>找到匹配的lcm并进行disp_lcm_handle结构体初始化
Copy code

 mt_disp_get_vram_size();
    -->DISP_GetVRamSize();
        -->DISP_GetFBRamSize();
            -->DISP_GetScreenWidth();
                -->primary_display_get_width();
　　　　　　　　　　　　-->disp_lcm_probe(NULL, LCM_INTERFACE_NOTDEFINED);

Copy code
Copy code

//disp_lcm_probe，根据lcm_driver_list找到匹配的lcm，实现plcm结构体初始化
disp_lcm_handle* disp_lcm_probe(char* plcm_name, LCM_INTERFACE_ID lcm_id)
{
    if (_lcm_count() == 0) {
        DISPERR("no lcm driver defined in linux kernel driver\n");
        return NULL;
    } else if (_lcm_count() == 1) {
        lcm_drv = lcm_driver_list[0];　　　　--这里只连接一个lcm

        isLCMFound = true;
    } else {        
                ......
        }
    plcm = &_disp_lcm_driver[0];
    lcm_param = &_disp_lcm_params;
    if (plcm && lcm_param) {
        plcm->params = lcm_param;
        plcm->drv = lcm_drv;
　　}
    plcm->drv->get_params(plcm->params);　　--执行get_params函数，初始化plcm->params
    plcm->lcm_if_id = plcm->params->lcm_if;　　--接口id
}
　
//其中一颗FHD IC的驱动参数

Copy code

static void lcm_get_params(LCM_PARAMS * params)
{
    memset(params, 0, sizeof(LCM_PARAMS));

    params->type = LCM_TYPE_DSI;　　--接口类型，还可以是DBI、DPI

    params->width = FRAME_WIDTH;　　--显示宽度
    params->height = FRAME_HEIGHT;　　--显示高度

    // enable tearing-free
    params->dbi.te_mode = LCM_DBI_TE_MODE_DISABLED;　　--TE模式disable
    params->dbi.te_edge_polarity = LCM_POLARITY_RISING;　　--DBI相关，这里表示上升沿采样

     #if (LCM_DSI_CMD_MODE)
     params->dsi.mode   = CMD_MODE;
   #else
     params->dsi.mode   = SYNC_PULSE_VDO_MODE;//BURST_VDO_MODE;　　--video mode
   #endif
    // DSI
    /* Command mode setting */
    params->dsi.LANE_NUM = LCM_FOUR_LANE;　　--mipi four lane//The following defined the fomat for data coming from LCD engine.
    params->dsi.data_format.color_order = LCM_COLOR_ORDER_RGB;　　--pixel的color顺序，这里是RGB，有些panel pixel是BGR排列
    params->dsi.data_format.trans_seq = LCM_DSI_TRANS_SEQ_MSB_FIRST;　　--高位先传输
    params->dsi.data_format.padding = LCM_DSI_PADDING_ON_LSB;　　--这个暂时不清楚？？？
    params->dsi.data_format.format = LCM_DSI_FORMAT_RGB888;　　--RGB888的排列

    // Highly depends on LCD driver capability.
    params->dsi.packet_size = 256;　　--包的最大byte数

    // Video mode setting    
    params->dsi.PS = LCM_PACKED_PS_24BIT_RGB888;　　--24bit RGB888排列
    params->dsi.vertical_sync_active = 3;　　--vs,porch设定，需要满足driver IC spec的要求
    params->dsi.vertical_backporch = 5;　　--vbp
    params->dsi.vertical_frontporch = 8;　　--vfp
    params->dsi.vertical_active_line = FRAME_HEIGHT;　　--vact 

    params->dsi.horizontal_sync_active = 50;　　--hs
    params->dsi.horizontal_backporch = 100;　　--hbp
    params->dsi.horizontal_frontporch = 100;　　--hfp
    params->dsi.horizontal_active_pixel = FRAME_WIDTH;　　--hact

    params->dsi.PLL_CLOCK = 481;　　--mipi速率
}

Copy code
Copy code

<3.2>ddp中各个模块和lcm配置初始化

mt_disp_init((void *)g_fb_base);

    <3.2.1>创建显示路径（display data path）

 
Copy code

int primary_display_init(char *lcm_name)
{
        ......

    pgc->plcm = disp_lcm_probe( lcm_name, LCM_INTERFACE_NOTDEFINED);

  if (primary_display_mode == DIRECT_LINK_MODE) {
        _build_path_direct_link();    
        ......
}

Copy code
Copy code

static int _build_path_direct_link(void)
{
    DISP_MODULE_ENUM dst_module = 0;
    pgc->mode = DIRECT_LINK_MODE;

    pgc->dpmgr_handle = dpmgr_create_path(DDP_SCENARIO_PRIMARY_DISP, pgc->cmdq_handle_config);  --根据显示方案设置ddp_path_handle
    dst_module = _get_dst_module_by_lcm(pgc->plcm);　　--根据lcm接口类型获得目标模块，这里为DISP_MODULE_DSI0
    dpmgr_path_set_dst_module(pgc->dpmgr_handle, dst_module);    --设置ddp的最后一个模块为DISP_MODULE_DSI0
    dpmgr_set_lcm_utils(pgc->dpmgr_handle, pgc->plcm->drv);  --设置各个模块中lcm相关的操作函数，调用ddp_dsi_set_lcm_utils，最终调用lcm_drv->set_util_funcs(utils)将操作函数赋给lcm_util
}

disp_path_handle dpmgr_create_path(DDP_SCENARIO_ENUM scenario, cmdqRecHandle cmdq_handle)
{
    int i =0;
    int module_name ;
    ddp_path_handle path_handle = NULL;
    int * modules = ddp_get_scenario_list(scenario);
    int module_num = ddp_get_module_num(scenario);
    DDP_MANAGER_CONTEXT * content = _get_context();
    //path_handle = kzalloc(sizeof(uint8_t*) * sizeof(ddp_path_handle_t), GFP_KERNEL);
    memset((void*)(&g_handle), 0, sizeof(ddp_path_handle_t));
path_handle = &g_handle;
    if (NULL != path_handle) {
path_handle->cmdqhandle = cmdq_handle;
path_handle->scenario = scenario;
path_handle->hwmutexid = acquire_mutex(scenario);
        assign_default_irqs_table(scenario,path_handle->irq_event_map);
        DISP_LOG_I("create handle 0x%p on scenario %s\n",path_handle,ddp_get_scenario_name(scenario));
        for ( i=0; i< module_num; i++) {
           module_name = modules[i];
           DISP_LOG_V(" scenario %s include module %s\n",ddp_get_scenario_name(scenario),ddp_get_module_name(module_name));
           content->module_usage_table[module_name]++;
           content->module_path_table[module_name] = path_handle;
        }
    content->handle_cnt ++;
    content->handle_pool[path_handle->hwmutexid] = path_handle;
    } else {
        DISP_LOG_E("Fail to create handle on scenario %s\n",ddp_get_scenario_name(scenario));
    }
    return path_handle;
}

 

Copy code

 

    <3.2.2>ddp设置显示模式，video mode or command mode

dpmgr_path_set_video_mode(pgc->dpmgr_handle, primary_display_is_video_mode());

Copy code

int dpmgr_path_set_video_mode(disp_path_handle dp_handle, int is_vdo_mode)
{
    ddp_path_handle handle = NULL;
    ASSERT(dp_handle != NULL);
    handle = (ddp_path_handle)dp_handle;
    handle->mode = is_vdo_mode ?  DDP_VIDEO_MODE : DDP_CMD_MODE;
    DISP_LOG_I("set scenario %s mode %s\n",ddp_get_scenario_name(handle->scenario),
               is_vdo_mode ? "Video Mode":"Cmd Mode");
    return 0;
}

Copy code

 

    <3.2.3>ddp上各个模块的初始化，ovl0、ovl1、rdma0、rdma1、color、aal、gamma、dither、dsi0

dpmgr_path_init(pgc->dpmgr_handle, CMDQ_DISABLE);

Copy code

//调用各个模块的init函数
int  dpmgr_path_init(disp_path_handle dp_handle, int encmdq)
{
    ddp_path_handle handle = (ddp_path_handle)dp_handle;
    int * modules = ddp_get_scenario_list(handle->scenario);
    int module_num = ddp_get_module_num(handle->scenario);
    cmdqRecHandle cmdqHandle = encmdq ? handle->cmdqhandle : NULL;//turn off m4u
    ddp_path_m4u_off();
    //open top clock
    ddp_path_top_clock_on();
    //seting mutex
    ddp_mutex_set(handle->hwmutexid,
                  handle->scenario,
                  handle->mode,
                  cmdqHandle);
    //connect path;
    ddp_connect_path(handle->scenario,cmdqHandle);
    // each module init
    for ( i=0; i< module_num; i++) {
        module_name = modules[i];
        if (ddp_modules_driver[module_name] != 0) {
            if (ddp_modules_driver[module_name]->init!= 0) {
                ddp_modules_driver[module_name]->init(module_name, cmdqHandle);
            }
            if (ddp_modules_driver[module_name]->set_listener!= 0) {
                ddp_modules_driver[module_name]->set_listener(module_name,dpmgr_module_notify);
            }
        }
    }
    //after init this path will power on;
    handle->power_sate = 1;
    return 0;
}

Copy code

 

    <3.2.4>Configuration of individual modules on ddp

Copy code

//data_config structure describes lcm resolution, interface type, data arrangement and other information
　　disp_ddp_path_config data_config;
    memset(((void *)&data_config, 0, sizeof(disp_ddp_path_config));

    memcpy(&(data_config.dsi_config), &(lcm_param->dsi), sizeof(LCM_DSI_PARAMS));

    data_config.dst_w = disp_lcm_width(pgc-> plcm);
    data_config.dst_h = disp_lcm_height(pgc-> plcm);
    if (lcm_param->type == LCM_TYPE_DSI) {
        if (lcm_param->dsi.data_format.format == LCM_DSI_FORMAT_RGB888)
            data_config.lcm_bpp = 24;
        else if (lcm_param->dsi.data_format.format == LCM_DSI_FORMAT_RGB565)
            data_config.lcm_bpp = 16;
        else if (lcm_param->dsi.data_format.format == LCM_DSI_FORMAT_RGB666)
            data_config.lcm_bpp = 18
    } else if (lcm_param->type == LCM_TYPE_DPI) {
        if ( lcm_param->dpi.format == LCM_DPI_FORMAT_RGB888)
            data_config.lcm_bpp = 24;
        else if ( lcm_param->dpi.format == LCM_DPI_FORMAT_RGB565)
            data_config.lcm_bpp = 16;
        if ( lcm_param->dpi.format == LCM_DPI_FORMAT_RGB666)
            data_config.lcm_bpp = 18
    }
    data_config.dst_dirty = 1; -- Opens the DSI0 module configuration (the config function checks dst_dirty, 0 returns directly)

    ret = dpmgr_path_config(pgc->dpmgr_handle, &data_config, CMDQ_DISABLE);

Copy code
Copy code

//调用各个模块的config函数
int dpmgr_path_config(disp_path_handle dp_handle, disp_ddp_path_config * config, int encmdq)
{
    int i=0;
    int module_name ;
    ASSERT(dp_handle != NULL);
    ddp_path_handle handle = (ddp_path_handle)dp_handle;
    int * modules =  ddp_get_scenario_list(handle->scenario);
    int module_num = ddp_get_module_num(handle->scenario);
    cmdqRecHandle cmdqHandle = encmdq ? handle->cmdqhandle : NULL;
    memcpy(&handle->last_config, config, sizeof(disp_ddp_path_config));
    for ( i=0; i< module_num; i++) {
        module_name = modules[i];
        if (ddp_modules_driver[module_name] != 0) {
            if (ddp_modules_driver[module_name]->config!= 0) {
                ddp_modules_driver[module_name]->config(module_name, config, cmdqHandle);
            }
        }
    }
    return 0;
}

Copy code

 

    <3.2.5>lcm初始化，通过回读0x0A寄存器判断lcm是否连接

Copy code

//依次调用lcm的init_power和init函数，实现上电复位初始化的动作，并通过回读0x0A寄存器判断跟lcm之前是否连接OK
int disp_lcm_init(disp_lcm_handle *plcm)
{
    LCM_DRIVER *lcm_drv = NULL;
    bool isLCMConnected = false;

    if (_is_lcm_inited(plcm)) {
        lcm_drv = plcm->drv;

        if (lcm_drv->init_power) {
            lcm_drv->init_power();
        }

        if (lcm_drv->init) {
            if (!disp_lcm_is_inited(plcm)) {
                lcm_drv->init();
            }
        } else {return -1;
        }
        if (LCM_TYPE_DSI == plcm->params->type) {
            ret = DSI_dcs_read_lcm_reg_v2(_get_dst_module_by_lcm(plcm), NULL, 0x0A, (UINT8 *)&buffer,1);
            if (ret == 0) {
                isLCMConnected = 0;
            } else {
                isLCMConnected = 1;
            }
        }
        if (plcm->params->dsi.edp_panel == 1) {
            isLCMConnected = 1;
        }
        plcm->is_connected = isLCMConnected;

        return 0;
    } else {
        return -1;
    }
}

Copy code

 

    <3.2.6>关联event与irq，并且使能event，例如一帧刷完这个event，便产生一个中断

Copy code

//映射event和中断，并且使能中断事件
if (primary_display_is_video_mode()) {
        if (lcm_param->dsi.lfr_enable == 1) {
            dpmgr_map_event_to_irq(pgc->dpmgr_handle, DISP_PATH_EVENT_IF_VSYNC, DDP_IRQ_DSI0_FRAME_DONE);
        } else {
            dpmgr_map_event_to_irq(pgc->dpmgr_handle, DISP_PATH_EVENT_IF_VSYNC, DDP_IRQ_RDMA0_DONE);
        }
    } else {

    }

    dpmgr_enable_event(pgc->dpmgr_handle, DISP_PATH_EVENT_IF_VSYNC);
    dpmgr_enable_event(pgc->dpmgr_handle, DISP_PATH_EVENT_FRAME_DONE);

    pgc->state = 1;

Copy code
Copy code

int dpmgr_enable_event(disp_path_handle dp_handle, DISP_PATH_EVENT event)
{
    ASSERT(dp_handle ! = NULL);
    ddp_path_handle handle = (ddp_path_handle)dp_handle;
    DPMGR_WQ_HANDLE *wq_handle = & handle->wq_list[event];
               ddp_get_scenario_name(handle -> scenario),
               The event,
               handle ->irq_event_map[event].irq_bit);
    If (!) wq_handle-> init) {
        // init_waitqueue_head(&(wq_handle->wq));
        wq_handle->init = 1 ;
        wq_handle -> data= 0;
        wq_handle -> event = event ;
    }
    return 0;
}

Copy code
Copy code

//Mtk display supports 16 class events
typedef enum{
    DISP_PATH_EVENT_FRAME_START = 0,
    DISP_PATH_EVENT_FRAME_DONE,
    DISP_PATH_EVENT_FRAME_REG_UPDATE,
    DISP_PATH_EVENT_FRAME_TARGET_LINE,
    DISP_PATH_EVENT_FRAME_COMPLETE,
    DISP_PATH_EVENT_FRAME_STOP,
    DISP_PATH_EVENT_IF_CMD_DONE,
    DISP_PATH_EVENT_IF_VSYNC,
    DISP_PATH_EVENT_AAL_TRIGGER,
    DISP_PATH_EVENT_COLOR_TRIGGER,
    DISP_PATH_EVENT_NUM,
    DISP_PATH_EVENT_NONE = 0xff,
DISP_PATH_EVENT;

Copy code
Copy code

//display相关的中断类型，ddp irq由模块和其包含的中断组成
typedef enum {
    DDP_IRQ_RDMA0_REG_UPDATE =      (DISP_MODULE_RDMA0 <<16  | 0x1<<0),
    DDP_IRQ_RDMA0_START =           (DISP_MODULE_RDMA0 <<16  | 0x1<<1),
    DDP_IRQ_RDMA0_DONE  =           (DISP_MODULE_RDMA0 <<16  | 0x1<<2),
    DDP_IRQ_RDMA0_UNDERFLOW =       (DISP_MODULE_RDMA0 <<16  | 0x1<<3),
    DDP_IRQ_RDMA0_TARGET_LINE =     (DISP_MODULE_RDMA0 <<16  | 0x1<<4),

    DDP_IRQ_RDMA1_REG_UPDATE =      (DISP_MODULE_RDMA1 <<16  | 0x1<<0),
    DDP_IRQ_RDMA1_START =           (DISP_MODULE_RDMA1 <<16  | 0x1<<1),
    DDP_IRQ_RDMA1_DONE  =           (DISP_MODULE_RDMA1 <<16  | 0x1<<2),
    DDP_IRQ_RDMA1_UNDERFLOW =       (DISP_MODULE_RDMA1 <<16  | 0x1<<3),
    DDP_IRQ_RDMA1_TARGET_LINE =     (DISP_MODULE_RDMA1 <<16  | 0x1<<4),

    DDP_IRQ_RDMA2_REG_UPDATE =      (DISP_MODULE_RDMA2 <<16  | 0x1<<0),
    DDP_IRQ_RDMA2_START =           (DISP_MODULE_RDMA2 <<16  | 0x1<<1),
    DDP_IRQ_RDMA2_DONE  =           (DISP_MODULE_RDMA2 <<16  | 0x1<<2),
    DDP_IRQ_RDMA2_UNDERFLOW =       (DISP_MODULE_RDMA2 <<16  | 0x1<<3),
    DDP_IRQ_RDMA2_TARGET_LINE =     (DISP_MODULE_RDMA2 <<16  | 0x1<<4),

    DDP_IRQ_WDMA0_FRAME_COMPLETE =  (DISP_MODULE_WDMA0<<16   | 0x1<<0),
    DDP_IRQ_WDMA1_FRAME_COMPLETE =  (DISP_MODULE_WDMA1<<16   | 0x1<<0),

    DDP_IRQ_DSI0_EXT_TE =           (DISP_MODULE_DSI0 <<16  | 0x1<<2),
    DDP_IRQ_DSI0_FRAME_DONE =       (DISP_MODULE_DSI0 <<16  | 0x1<<4),

    DDP_IRQ_UNKNOW =                (DISP_MODULE_UNKNOWN<<16 | 0x1<<0),

} DDP_IRQ_BIT;

Copy code

 

    <3.2.7>显示输入的配置--各层layer的初始化

 
Copy code

// lk stage defines 2 layers of layer layer (up to 4 layers of layer), FB_LAYER and BOOT_MENU_LAYER,    
disp_input_config input;
    memset(&input, 0, sizeof(disp_input_config));
    input.layer = BOOT_MENU_LAYER;
    input.layer_en = 1 ;
    input.fmt = redoffset_32bit? eBGRA8888: eRGBA8888;
    input.addr = boot_mode_addr;
    input.src_x = 0 ;
    input.src_y = 0;
    input.src_w = CFG_DISPLAY_WIDTH;
    input.src_h = CFG_DISPLAY_HEIGHT;
    input.src_pitch = CFG_DISPLAY_WIDTH* 4;
    input.dst_x = 00;
    input.dst_y = 0;
    input.dst_w = CFG_DISPLAY_WIDTH;
    input.dst_h = CFG_DISPLAY_HEIGHT;
    input.aen = 1 ;
    input.alpha = 0xff0xff;

    primary_display_config_input(& input);

    memset(&input, 0, sizeof(disp_input_config));
    input.layer = FB_LAYER;
    input.layer_en = 1 ;
    input.fmt = redoffset_32bit? eBGRA8888: eRGBA8888;
    input.addr = fb_addr_pa;
    input.src_x = 0 ;
    input.src_y = 0;
    input.src_w = CFG_DISPLAY_WIDTH;
    input.src_h = CFG_DISPLAY_HEIGHT;
    input.src_pitch = ALIGN_TO(CFG_DISPLAY_WIDTH, MTK_FB_ALIGNMENT)* 4
    input.dst_x = 00;
    input.dst_y = 0;
    input.dst_w = CFG_DISPLAY_WIDTH;
    input.dst_h = CFG_DISPLAY_HEIGHT;

    input.aen = 1 ;
    input.alpha = 0xff0xff;
    primary_display_config_input(&input);

Copy code
Copy code

int primary_display_config_input(disp_input_config* input)
{
    // all dirty should be cleared in dpmgr_path_get_last_config()
    memcpy((voc*)&data_config, (void *) dpmgr_get_last_config(pgc->dpmgr_handle), sizeof(disp_ddp_path_config));
    // no need do this dirty = 0; dpmgr_path_get_last_config do this.
    data_config.dst_dirty = 0;
    data_config.ovl_dirty = 00;
    data_config.rdma_dirty = 00;
    data_config.wdma_dirty = 00;
        if (pgc->mode == DIRECT_LINK_MODE || pgc->mode == DECOUPLE_MODE) {
        if (dpmgr_path_is_busy(pgc-> dpmgr_handle)) { -- Check that individual modules are in the busy state
            if (primary_display_is_video_mode()) {
                dpmgr_wait_event_timeout(pgc ->dpmgr_handle, DISP_PATH_EVENT_FRAME_DONE, HZ* 1);
            }
        }
        ret = _convert_disp_input_to_ovl(&(data_config.ovl_config[input-> layer]), input); -- passes layer layer information to overlay
        data_config.ovl_dirty = 1; -- Open the overlay module configuration and executes the config function (the config function checks ovl_dirty, 0 is returned directly, the equivalent of bypass)
        ret = dpmgr_path_config(pgc->dpmgr_handle, & data_config, primary_display_use_cmdq);

        //This is used for decouple mode, to indicate whether we need to trigger ovl
        pgc->need_trigger_overlay = 1 ; --set display to trigger overlay
    } 
}

Copy code
Copy code

disp_ddp_path_config * dpmgr_path_get_last_config(disp_path_handle dp_handle)
{
    ddp_path_handle handle = (ddp_path_handle)dp_handle;
    handle ->last_config.ovl_dirty = 0 ;
    handle ->last_config.rdma_dirty = 00;
    handle ->last_config.wdma_dirty = 0 ;
    handle -> last_config.dst_dirty = 00;
    return &handle-> last_config;
}

Copy code

 

<3.3>填充framebuffer并显示到lcm上

mt_disp_fill_rect(0, 0, CFG_DISPLAY_WIDTH, CFG_DISPLAY_HEIGHT, 0x0);

Copy code

void mt_disp_fill_rect(UINT32 left, UINT32 top,
                       UINT32 right, UINT32 bottom,
                       UINT32 color)
{
    dprintf(INFO, "[lk logo: %s %d]\n",__FUNCTION__, __LINE__);
    init_fb_screen();
    RECT_REGION_T rect = {left, top, right, bottom};

    fill_rect_with_color(mt_get_fb_addr(), rect, color, phical_screen);
}

Copy code
Copy code

void init_fb_screen()
{
    unsigned int fb_size = mt_get_fb_size();
    logo_addr = mt_get_logo_db_addr();
        ...
    phical_screen.need180Adjust = 1; ////necessary sync with chip driver

    if (0 == strncmp(MTK_LCM_PHYSICAL_ROTATION, "270""3, 3)) {
        phical_screen.rotation = 270;
    } else if (0 == strncmp(MTK_LCM_PHYSICAL_ROTATION, ""90""2, 2)) {
        phical_screen.rotation = 90;
    } else if (0 == strncmp(MTK_LCM_PHYSICAL_ROTATION, 180"180", 33) && (phical_screen.need180Adjust == 11)) {
        phical_screen.rotation = 180;
    } else {
        phical_screen.rotation = 0;
    }
         ...  
}

Copy code

void fill_rect_with_color( void *fill_addr, RECT_REGION_T rect, unsigned int src_color, LCM_SCREEN_T phical_screen)
{
    fill_rect_with_color_by_32bit((unsigned int *) fill_addr, rect, src_color, phical_screen);
}

Copy code

// Fill in FB according to the angle of rotation
void fill_rect_with_color_by_32bit(unsigned int *fill_addr, RECT_REGION_T rect, unsigned int src_color, LCM_SCREEN_T phical_screen)
{

    for(i = rect.top; i < rect.bottom; i++)
    {
        for(j = rect.left; j < rect.right; j++)
        {
            switch (phical_screen.rotation)
            {
                Case 90:
                    dst_addr = fill_addr + ((virtual_width * i + virtual_width - j));
                    The break;
                Case 270:
                    dst_addr = fill_addr + ((virtual_width * ( (virtual_height - i - 11)+ j));
                    The break;
                Case 180:
                    dst_addr = fill_addr + virtual_width * (virtual_height - i)- 1j-1;
                    The break;
                The default:
                    dst_addr = fill_addr + virtual_width * i + j;
            }

            fill_point_buffer(dst_addr, src_color, phical_screen, 32);
        }
    }
}

Copy code

mt_disp_update(0, 0, CFG_DISPLAY_WIDTH, CFG_DISPLAY_HEIGHT);

Copy code

// Refresh the cache related to fb and call the start and trigger functions of each module to update the fb content to lcm
void mt_disp_update(UINT32 x, UINT32 y, UINT32 width, UINT32 height)
{
    arch_clean_cache_range((unsigned int)fb_addr, DISP_GetFBRamSize());
    primary_display_trigger(TRUE);
}

Copy code

int primary_display_trigger(int blocking)
{
    dpmgr_path_start(pgc -> dpmgr_handle, primary_display_use_cmdq);
    dpmgr_path_trigger(pgc -> dpmgr_handle, NULL, primary_display_use_cmdq);
}

V. Replace the lk boot screen

/dev/logo/ directory defines a series of resolution logo folders, /project/xx.mk contains the following macro definition, that is, the logo screen in the /dev/logo/fhd directory

BOOT_LOGO := fhd

It contains the charging/normal boot type of boot screen, you can replace the screen you want.

