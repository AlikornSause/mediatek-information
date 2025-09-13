This article describes the start-up process for Android.

System start architecture diagram:

android-boot-up.png
The Loader Layer

1. Boot ROM:
After powering, BootRom is activated.引导芯片代码Start from the predefined place (curing in ROM) and then load the boot program toRAM. .

2. Boot Loader Boot
Boot Loader is a bootloader before starting the Android system, the boot program is the OEM or operator lock and limit the place, it is for specific motherboards and chips. OEMs either use popular bootloaders such asredboot,uboot,ARMbootWait or develop your own bootloader, which is not part of the Android operating system.
Boot Loader's main function is to check RAM, initialize hardware parameters and other functions.

The Preloader:
(1) Preloader is a loader unique to the MTK platform to prevent the chip from being pulled by a loader, the bootrom of the MTK platform will first load the preloader into the SRAM, the preloader will first initialize some HW components, such as the communication port (USB/Uart), the external storage device (Emmc or Nand), the memory device (DRAM Calibration), etc., and finally the Load LK to the DRAM and run LK (U-boot).
The LK will load boot images from external storage devices, including Linux kernel and Ramdisk, to DRAM. Finally, LK will jump to the Linux kernel to run the start kernel.
(3) Linux kernel will complete some initialization actions first, mount root file system and start the first user process (init process)
Second, the kernel layer

The Android kernel is similar to the Linux kernel. Kernel start-up process:

    alps/kernel/init/main.c
    start_kernel() ==> rest_init() ==> kernel_thread(kernel_init) ==> kernel_init()

2.1 rest_init()

1
2
3
4
5
6
7
8
9
10
11

	

static noinline void __ref rest_init(void)
{
    ...
    kernel_thread(kernel_init, NULL, CLONE_FS);
    pid = kernel_thread(kthreadd, NULL, CLONE_FS | CLONE_FILES);
    ...
    init_idle_bootup_task(current);
    schedule_preempt_disabled();
    ...
    cpu_idle();
}

    The call to the kernel_thread function in rest_init starts two kernel threads: kernel_init and kthreadd.
    Calling the schedule function opens the kernel's scheduling system, and the Linux system has started to turn around.
    rest_init finally calls the cpu_idle function to end the startup of the entire kernel.
    In other words, the Linux kernel finally ends with a function CPU_idle. There must be a dead loop in this function.
    Simply put, the final state of the Linux kernel is: to do something to do when to do something to do to do meaningful work (executing each process task), really do not work when the dead loop is to go to the dead circle (in fact, the dead loop can also be regarded as a task).
    The kernel scheduling system has been started before, and the scheduling system will be responsible for evaluating all the processes in the system, and only one of these processes needs to be run, and the dispatching system will terminate the cpu_idle dead-cycle process (free process) and turn to the process of meaningful work. The operating system turned around.

Process 0:
Swapper process (pid=0): Also known as the idle process, called idle process, is automatically created by the system, running in the kernel state.
The system initialization process Kernel is the first process created by nothing, and is the only one that does not occur through fork or kernel_thread.
The swapper process is used to initialize process management, memory management, loading Display, Camera Driver, Binder Driver, and other related work.

Process 1
init process (pid=1): Created by process 0 through kernel_thread, after initialization in the kernel space, the init program is loaded, and finally run in the user space,init进程是所有用户进程的鼻祖. .

Process 2
The kthreadd process (pid=2): Created by the 0-level process through kernel_thread, is a kernel process on the Linux system that creates kernel worker thread kworkder, soft interrupt thread ksoftirqd, thermal and other kernel daemons.
kthreadd runs in kernel space and is responsible for scheduling and management of all kernel threads. kthreadd进程是所有内核进程的鼻祖. .
2.2 kernel_init()

The init process is created by kernel_init, which is in the kernel state at this time, so how to step by step to the user state?

    kernel_init->init_post->run_init_process->kernel_execve

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19

	

static int __ init kernel_init(void * unused)  
{  
    *Wait until kthreadd is all set-up. */  
    wait_for_completion(&kthreadd_done);  
     
    // Mainly initializes the device driver and completes the initialization of other drivers (modules directly compiled into the kernel).
    do_basic_setup();  
    Mounting the root file system
    if (sys_open((const char __user*)"/dev/console", O_RDWR, 0) < 0)  
        printk(KERN_WARNING "Warning: unable to open an initial console.\n"); 
    Definition of the init process 
    If (!) ramdisk_execute_command)  
        ramdisk_execute_command = "/init""/init";  
    // Finally, call init_post, start the process responsible for initializing the user space 
    init_post();  
}

Next positioning.init_postThe function body, the code is as follows:

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15

	

static noinline int init_post(void)  
{  
    ... omit part of the code  
    if (ramdisk_execute_command) {  
    //run_init_process will not return after execution  
    run_init_process(ramdisk_execute_command);  
    }  
    if (execute_command) {  
       run_init_process(execute_command);  
    }  
    run_init_process("/sbin/init");  
    run_init_process("/etc/init");  
    run_init_process("/bin/init");  
    run_init_process("/bin/sh");  
}

execute_command is a parameter that the bootloader passes to the kernel, usually /init (i.e., the init program in the root directory), that is, the init process that calls the file system. If you can't find it, you will continue to look for "/sbin/init", "/etc/init", "/bin/sh", and run_init_process when you find it, and no longer return. The function body of run_init_process is very simple, just encapsulating the kernel_execve function, as follows:

1
2
3
4
5

	

static void run_init_process(const char *init_filename)  
{  
  argv_init[0] = init_filename;  
  kernel_execve(init_filename, argv_init, envp_init);  
}

kernel_execveIt is a method interface for creating user processes in the Linux kernel, and its implementation is located in

    arch/arm/kernel/sys_arm.c.

So far, we have done a detailed analysis of how the Android Kernel boots and how the user space 1 process (init process) starts.
The Init Process
3.1 Init process

The native layer here mainly describes the init process, and when the kernel Initialize is complete, the system will execute the first user process init.
We can say that it is the root process or the parent process of all processes. Init process related code:

    /system/core/init/init.cpp:
    /system/core/rootdir/init.rc
    /system/core/init/readme.txt

The Init process startup is the execution of the main function in the code init.cpp, and let’s see what it does:

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58
59
60
61
62
63
64
65
66
67
68
69
70
71
72
73
74
75
76
77
78
79
80
81
82
83
84
85
86
87
88
89
90
91
92
93
94
95
96
97
98
99
100
101
102
103
104
105
106
107
108
109
110
111
112
113
114
115
116
117
118
119
120
121
122
123
124
125
126
127
128
129
130
131
132
133
134
135
136
137
138
139
140
141
142
143
144
145
146
147
148
149
150
151
152
153
154
155
156
157
158
159
160
161
162
163
164
165
166
167
168
169
170
171
172
173
174

	

int main(int argc, char ** argv) {
    If (!) strcmp(basename(argv[0], "ueventd""ueventd")) {
        return ueventd_main(argc, argv);
    }
    If (!) strcmp(basename(argv[0], "watchdogd")) {
        return watchdogd_main(argc, argv);
    }
    Clear the umask.
    umask (0)0;
    add_environment("PATH_DEFPATH");
    bool is_first_stage = (argc == 11) || (strcmp(argv1[1], "--second-stage") ! = 0);
    // Mount tmpfs, devpts, proc, sysfs file systems
    if (is_first_stage) {
        mount("tmpfs", "/dev", "tmpfs", MS_NOSUID, "mode=0755");
        mkdir("/dev/pts", 0755);
        mkdir("/dev/socket", 0755);
        mount("devpts", "/devpts", "devpts", 0, NULL);
        # define MAKE_STR(x) __STRING(x)
        mount("proc", "/proc", "proc", 0, "hidepid=2,gid=" MAKE_STR(AID_READPROC));
        mount("sysfs", "/sys", "sysfs", 0, NULL);
    }
    We must have some place other than / to create the device nodes for
    // kmsg and null, otherwise we won't be able to remount / read-only
    // later on. Now that tmpfs is mounted on /dev, we can actually talk
    to the outside world.
    Shield the standard input and output, that is, the standard input and output are directed to the NULL device.  
    open_devnull_stdio();
    //kernel log initialization
    klog_init();
    klog_set_level (KLOG_NOTICE_LEVEL);
    NOTICE("init %s started!) \n", is_first_stage ? "First stage": "second stage";
    If (!) is_first_stage) {
        Indicate that booting is in progress to background fw loaders, etc.
        close("/dev/.booting", O_WRONLY | O_CREAT | O_CLOEXEC, 0000));
        // Create a shared piece of memory space for attribute services
        property_init();
        // If arguments are passed both on the command line and in DT,
        // properties set in DT always have priority over the command-line ones.
        Setting the basic properties 
        process_kernel_dt();
        process_kernel_cmdline();
        Propagate the kernel variables to internal variables
        // used by init as well as the current required properties.
        export_kernel_boot_props();
    }
    Set up SELinux, including loading the SELinux policy if we're in the kernel domain.
    Loading SELinux
    selinux_initialize(is_first_stage);
    If we're in the kernel domain, re-exec init to transition to the init domain now
    // that the SELinux policy has been loaded.
    if (is_first_stage) {
        if (restorecon("/init""/init") == -1) {
            ERROR("restorecon failed: %s\n", strerror(errno));
            security_failure();
        }
        char * path = argv[0];
        char * args[] = { path, const_cast < char *>("--second-stage"), nullptr };
        if (execv(path, args) == -1) {
            ERROR("execv(\"%s\") failed: %s\n", path, strerror(errno));
            security_failure();
        }
    }
    // These directories were necessarily created before initial policy load
    // and therefore need their security restored context to the proper value.
    // This must happen before /dev is populated by ueventd.
    NOTICE("Running restorecon...\n");
    restorecon("/dev");
    restorecon("/dev/socket");
    restorecon("/dev/__properties__""/dev/__properties__");
    restorecon("/property_contexts");
    restorecon_recursive("/sys");
    epoll_fd = epoll_create1 (EPOLL_CLOEXEC);
    if (epoll_fd == -1) {
        ERROR("epoll_create1 failed: %s\n", strerror(errno));
        exit 1(1);
    }
    // Initialization of the signal processing process exited by the subprocess
    signal_handler_init();
    Loading the /default.prop file
    property_load_boot_defaults();
    export_oem_lock_status();
    Start the property service
    start_property_service();
    const builtinFunctionMap function_map;
    Action::set_function_map(&function_map);
    // Add the service, on, import parser
    Parser and parser = Parser::GetInstance();
    parser.AddSectionParser("service",std ::make_unique<ServiceParser>());
    parser.AddSectionParser("on", std ::make_unique<ActionParser>());
    parser.AddSectionParser("import", std ::make_unique<ImportParser>());
    // Parsing the init rc file
    parser.ParseConfig("/init.rc");
    ActionManager& am = ActionManager::GetInstance();
    // execute the statement with the trigger in the rc file as on early-init
    am.QueueEventTrigger("early-init");
    // Create wait_for_coldboot_done action and add it to the action vector and trigger_queue_
    am.QueueBuiltinAction(wait_for_coldboot_done_action, "wait_for_coldboot_done");
    am.QueueBuiltinAction(mix_hwrng_into_linux_rng_action, "mix_hwrng_into_linux_rng");
    am.QueueBuiltinAction(set_mmap_rnd_bits_action, "set_mmap_rnd_bits");
    am.QueueBuiltinAction(keychord_init_action, "keychord_init");
    am.QueueBuiltinAction(console_init_action, "console_init");
    // execute the statement that the trigger in the rc file is on init
    Trigger all the boot actions to get us started.
    am.QueueEventTrigger("init");
    // Repeat mix_hwrng_into_linux_rng in case /dev/hw_random or /dev/random
    // wasn't ready immediately after wait_for_coldboot_done
    am.QueueBuiltinAction(mix_hwrng_into_linux_rng_action, "mix_hwrng_into_linux_rng");
    Don't mount filesystems or start core system services in charger mode.
    stdstd: string stringbootmode = property_get("ro.bootmode");
    if (bootmode == "charger""charger") {
        // in charge mode, execute the statement that the trigger in the rc file is the charger
        am.QueueEventTrigger("charger");
    } else {
        // in non-charging mode, execute the statement with a trigger in the rc file as late-init
        am.QueueEventTrigger("late-init");
    }
    Run all property triggers based on current state of the properties.
    // Create the queue_property_triggers action and add it to the action vector and trigger_queue_
    am.QueueBuiltinAction(queue_property_triggers_action, "queue_property_triggers");
    while (true) {
        If (!) waiting_for_exec) {
            am.ExecuteOneCommand();
            Restart some key processes
            restart_processes();
        }
        int timeout = -1;
        if (process_needs_restart) {
            timeout = (process_needs_restart - gettime()) * 10001000;
            if (timeout < 0)
                timeout = 0;
        }
        if (am.HasMoreCommands()) {
            timeout = 0;
        }
        bootchart_sample(&timeout);
        epoll_event ev;
        // cycle waiting for the event to occur
        int nr = TEMP_FAILURE_RETRY(epoll_wait(epoll_fd, &ev, 1, 1timeout));
        if (nr == -1-1) {
            ERROR("epoll_wait failed: %s\n", strerror(errno));
        } else if (nr == 11) {
            ((void (*)) ev.data.ptr) ();
        }
    }
    return 0;
}

As you can see, the init process is mainly the following functions:

    Mount tmpfs, devpts, proc, sysfs文件系统. .
    To run the init.rc script, init will parse init.rc and execute the command in init.rc.
    Restart some critical processes when they die;
    Provides Android system attribute services

3.2 Introduction to the file system

The tmpfs file system

tmpfs is a virtual memory file system, so it stores all files in virtual memory, and everything under tmpfs is temporary, and if you uninstall the tmpfs file system, then all the content under it will no longer exist. TMPFS is a separate file system, not a block device, as long as it is mounted, it can be used immediately.

The devpts file system

The devpts file system provides a standard interface for pseudo-terminals, and its standard mount point is /dev/pts. As long as pty's main composite device /dev/ptmx is opened, a new pty device file is created dynamically under /dev/pts.

The proc file system

The proc file system is a very important virtual file system, which can be regarded as an interface to the internal data structure of the kernel, through which we can obtain information about the system, and at the same time can modify specific kernel parameters at runtime.

Sysfs file system

Similar to the proc file system, the sysfs file system is also a virtual file system that does not occupy any disk space. It is usually attached to the /sys directory. The sysfs file system was introduced by the Linux 2.6 kernel, which organizes devices and buses connected to the system into a hierarchical file that makes them accessible in user space.
Init rc files and syntax

The init rc file syntax is a line-tailed unit, with a space-space-space-space-space syntax, starting with # to represent the comment line. The RC file is mainly included.Action,Service,Command,OptionsThe names of the action and service are unique, and the duplicate names are considered invalid.
4.1 Action

Action: With a trigger, a statement that starts with on, decides when to perform the corresponding service.

    on early-init ; Triggered in the early stages of initialization;
    on init ; triggered during the initialization phase;
    on late-init; triggered in the late stage of initialization;
    on boot/charger : When the system is started/charged, there are other situations, which are not listed here;
    On property:=: Triggered when the attribute value satisfies the condition;

4.2 Service services

Service service, starting with service, is started by the init process, and generally runs on another init subprocess, so you need to determine whether the corresponding executable file exists before starting the service. The child process generated by init, defined in the rc file, where each service generates the child process by means of fork at startup.

For example: service servicemanager /system/bin/servicemanagerThe service is called servicemanager, which is the path of the service, that is, the service runs /system/bin/servicemanager when it performs operations.
4.3 Command

List the following commonly used commands

    class_start Commence all services belonging to the same class;
    start : Start the specified service, skip if it has started;
    Stop Stopping the running service
    setprop : Set the property value
    MKdir : Create a specified directory
    Symlink Creating a connectionthe 'ssymbolic links;
    Write Write a string to the filepath;
    exec: executes and executes, blocking the init process until the program is complete.
    exprop : setting environment variables;
    Loglevel Setting the log level

4.4 Optional Options

Options are optional for services, used with services.

    disabled: does not start automatically with class, only according to the service name;
    oneshot: service does not restart after exiting;
    user/group: Sets the user/user group that executes the service, all of which are root by default;
    class: Set the class name to which it belongs, and when the class starts/exits, the service also starts/stops, defaults to default;
    onrestart: Execute the command when the service restarts.
    Socket: Creates a name for /dev/socket/The Socket
    critical: If the service is restarted within the specified time, the system will restart and enter recovery mode.

*default: This means disabled=false, oneshot=false, critical=false.

All services have only the service manager , zygote , and surfaceflinger , which have the onrestart keyword to trigger the other service start-up process.
The Daemon daemon process

init.rc starts some daemon processes, such as ueventd, adbd, servicemanager, vold, netd, debuggerd, and so on.

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38

	

service ueventd /sbin/ueventd  
    Class Core  
    Critical  
  
service console /system/bin/sh  
    Class Core  
    the console  
    Disabled  
    User Shell  
    Group log  
  
service adbd /sbin/adbd  
    Class Core  
    Disabled  
      
service service manager /system/bin/servicemanager  
    Class Core  
    User system  
    Group system  
    Critical  
    onrestart restart zygote  
    onrestart media restart  
    onrestart restart surfaceflinger  
    onrestart restart drm  
  
service fold /system/bin/vold  
    Class Core  
    socket vold stream 0660 root mount  
    Ioprio be 2  
  
service netd /system/bin/netd  
    Class Main  
    socket netd stream 0660 root system  
    socket dnsproxyd stream 0660 root inet  
    socket mdns stream 0660 root system  
  
service debuggerd /system/bin/debuggerd  
    Class Main

The ServiceManager

ServiceManager is also a daemon, it is android service steward, is a very important service:

1
2
3
4
5
6
7
8
9
10
11

	

//servicemanager can trigger healthd, zygote, media, surfaceflinger, drm restart
service service manager /system/bin/servicemanager
    Class Core
    User system
    Group system
    Critical
    onrestart restart health
    onrestart restart zygote
    onrestart media restart
    onrestart restart surfaceflinger
    onrestart restart drm

service servicemanager /system/bin/servicemanagerIndicates that the service is called servicemanager and will run when the service is running./system/bin/servicemanager. .
7 The Zygote

Zygote was the first Java process and is the parent of all Java processes. In the init.zygote32.rc file, the zygote service is defined as follows:

1
2
3
4
5
6
7
8

	

//zygote can trigger media, netd restart
service zygote /system/bin/app_process -Xzygote /system/bin --zygote --start-system-server
    Class Main
    The socket zygote stream 660 root system
    onrestart write /sys/android_power/request_state wake
    onrestart write /sys/power/state on
    onrestart media restart
    onrestart restart netd

Zygote portal and related classes:

    /frameworks/base/cmds/app_process/App_main.cpp (includes AppRuntime class)
    /frameworks/base/core/jni/AndroidRuntime.cpp
    /frameworks/base/core/java/com/android/internal/os/ZygateInit.java
    /frameworks/base/core/java/com/android/internal/os/Zygate.java
    /frameworks/base/core/java/android/net/LocalServerSocket.java
    /system/core/libutils/Threads.cpp

Explain the first line of parameters:

    zygote : Service name
    systen/bin/app_process : The executable for zygote is to create a subprocess by calling pid =fork()
    The remaining four parameters are the zygote process.启动参数The last parameter.--start-system-serverIt means that after the zygote process is started, the system process is started immediately.

The zygote startup procedure call stack:

1
2
3
4
5
6
7
8
9

	

App_main.main()
    AndroidRuntime.start()
        StartVM()
        StartReg()
        ZygoteInit.main()
            ResgisterZygateSocket()
            preload()
            startSystemServer()
            runSelectLoop()

The main tasks of the zygote process are as follows:

    Parse the parameters in init.zygote.rc, create AppRuntime, and call the AppRuntime.start() method.
    Call the startVM() method of AndroidRuntime to create the virtual machine, and then call the startReg() to register the JNI function.
    Call ZygoteInit.main() via JNI to enter the Java world for the first time.
    registerZygoteSocket() establishes the socket channel, and zygote serves as the server for communication to respond to client requests;
    preload() preloads common classes, drawable and color resources, openGL, and shared libraries, and WebView to improve ap startup efficiency.
    zygote completes most of the work, and then through startSystemServer(), fork can help the system_server process, which is also the running carrier of the upper framework.
    The zygote succeeds, calls runSelectLoop(), is on call, and immediately wakes up and executes the corresponding work when the request is received to create a new process request.

8, the system_server

As mentioned above, startSystemServer() is called during the Zygote startup process, and it can be seen that the startSystemServer() function is the starting point of the system_server startup process, and the system_server related class function is as follows:

    /frameworks/base/core/java/android/app/ActivityThread.java
    /frameworks/base/core/java/android/app/LoadedApk.java
    /frameworks/base/core/java/android/app/ContextImpl.java
    /frameworks/base/core/java/com/android/server/LocalServices.java
    /frameworks/base/services/java/com/android/server/SystemServer.java
    /frameworks/base/services/core/java/com/android/server/SystemServiceManager.java
    /frameworks/base/services/core/java/com/android/server/ServiceThread.java
    /frameworks/base/services/core/java/com/android/server/pm/Installer.java
    /frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java

The start flowchart is as follows:

system_server.png

After entering SystemServer.main, the call stack is as follows:

1
2
3
4
5
6
7
8
9
10
11
12

	

SystemServer.main
    SystemServer.run
        createSystemContext
            ActivityThread.systemMain
                ActivityThread.attach
                    LoadedApk.makeApplication
            ActivityThread.getSystemContext
                ContextImpl.createSystemContext
        startBootstrapServices(); //start the boot service
        startCoreServices(); // Start the core service
        startOther Services(); // start other services
        Looper.loop();

Interested readers can follow the source code step by step, due to space constraints, only to do summary, system_server's most important work is to start the system service. 3 methods by startBootstrapServices(), startCoreServices(), startOtherServices().
startBootstrapServices();

[SystemServer.java ] Start the boot service

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50

	

private void startBootstrapServices() {
    Block waiting to create a socket channel with installd
    Installer installer = mSystemServiceManager.startService(Installer.class);
    Launching the ActivityManager Service
    mActivityManagerService = mSystemService.startService(
            ActivityManagerService.Lifecycle.class).getService();
    mActivityManagerService.setSystemServiceManager (mActivityManager)
    mActivityManagerService.setInstaller(installer)
    Launching the PowerManager Service
    mPowerManagerService = mSystemService.startService(PowerManager.class);
    Initialization of power management
    mActivityManagerService.initPowerManagement();
    Start the LightsService
    mSystemServiceManager.startService(LightsService.class)
    Launching the DisplayManagerService
    mDisplayManagerService = mSystemService.startService(DisplayManagerService.class);
    // Phase100: The default display is required before the package manager is initialized.
    mSystemServiceManager.startBootPase(SystemService.PHASE_WAIT_FOR_DEFAULT_DISPLAY);
    // When the device is encrypted, only the core is running
    String cryptState = SystemProperties.get("vold.decrypt");
    if (ENCRYPTING_STATE.equals(cryptState)) {
        mOnlyCore = true;
    } else if (ENCRYPTED_STATE.equals(cryptState)) {
        mOnlyCore = true;
    }
    Start the PackageManagerService
    mPackageManagerService = PackageManagerService.main(mSystemContext, installer,
            mFactoryTestMode ! = FactoryTest.FACTORY_TEST_OFF, mOnlyCore;
    mFirstBoot = mPackageManagerService.isFirstBoot();
    mPackageManager = mSystemContext.getPackageManager();
    // Start the service UserManagerService, create a new directory /data/user/
    ServiceManager.addService(Context.USER_SERVICE, UserManagerService.getInstance());
    AttributeCache.init(mSystemContext);
    Setting up AMS
    mActivityManagerService.setSystemProcess();
    Start the sensor service
    startSensorService();
}

Services created by this method:
ActivityManagerService, , PowerManagerService, , LightsService, , DisplayManagerService, , PackageManagerService, , UserManagerService, , SensorServiceservices.
8.2 startCoreServices();

[SystemServer.java ] Start the core service

1
2
3
4
5
6
7
8
9
10
11
12
13
14

	

private void startCoreServices() {
    // Start service BatteryService, which is used to count battery power, requires LightService.
    mSystemServiceManager.startService(BatteryService.class);
    // Start the Userservice UsageStatsService for statistical application usage
    mSystemServiceManager.startService (UsageStatsService.class)
    mActivityManagerService.setUsageStatsManager(
            LocalServices.getService (UsageStatsManagerInternal.class)
    mPackageManagerService.getUsageStatsIfNoPackageUsageInfo();
    Launching the WebViewUpdate Service
    mSystemServiceManager.startService(WebViewUpdateService.class)
}

Start-up serviceBatteryService, ,UsageStatsService, ,WebViewUpdateService. .
8.3 start other services()

[SystemServer.java ] Start other services

The method is relatively long, with nearly a thousand lines of code, the logic is very simple, mainly to start a series of services:

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36

	

private void otherServices() {
        ...
        SystemConfig.getInstance();
        mContentResolver = context.getContentResolver(); // resolver
        ...
        mActivityManagerService.installSystemProviders(); //provider
        mSystemServiceManager.startService(AlarmManagerService.class); // alarm
        The watchdog
        watchdog.init(context, mActivityManagerService) 
        inputManager = new InputManagerService(context); // input
        wm = WindowManagerService.main(...); // window
        inputManager.start(); //start input
        mDisplayManagerService.windowManagerAndInputReady();
        ...
        mSystemServiceManager.startService(MOUNT_SERVICE_CLASS); // mount
        mPackageManagerService.performBootDexOpt(); //dexopt operation
        ActivityManagerNative.getDefault().showBootMessage(...); //shows the startup interface
        ...
        statusBar = new StatusBarManagerService(context, wm); //statusBar
        The Dropbox
        ServiceManager.addService(Context.DROPBOX_SERVICE),
                    new DropBoxManagerService(context, new File("/data/system/dropbox""/data/system/dropbox"))
         mSystemServiceManager.startService(JobSchedulerService.class); //JobScheduler
         lockSettings.systemReady(); //lockSettings
        //phase480 and phase500
        mSystemServiceManager.startBootPhase(SystemService.PHASE_LOCK_SETTINGS_READY);
        mSystemServiceManager.startBootPhase(SystemService.PFASE_SYSTEM_SERVICES_READY);
        ...
        // Prepare Windows, Power, Package, and Display Services
        wm.systemReady();
        mPowerManagerService.systemReady(...);
        mPackageManagerService.systemReady();
        mDisplayManagerService.systemReady(...);
        See the analysis below.
        mActivityManagerService.systemReady(new Runnable() {...}}});

The general process of AMS.systemReady() is as follows:

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22

	

public final class ActivityManagerService extends ActivityManagerNative
    implements Watchdog.Monitor, BatteryStatsImpl.BatteryCallback {
        
    public void systemReady(final Runnable goingCallback)
        //update related
        mSystemReady = true
        
        Kill all non-persistent processes
        removeProcessLocked(proc, true, false, "system update done");
        mProcessesReady = true ; 
        goCallback.run(); //[see subsection 1.6.2]
        
        addAppLocked(info, false, null); //start all strivent processes
        mBooting = true; 
        
        Start the home
        startHomeActivityLocked(mCurrentUserId, "systemReady"); 
        // restore the activity at the top of the stack
        mStackSupervisor.resumeTopActivitiesLocked();
    }
}