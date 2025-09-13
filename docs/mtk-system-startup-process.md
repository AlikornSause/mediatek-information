
1. At a glance, the ATF (arm trust firmware) is not considered in the picture, and an ATF is inserted between the preloader and the LK.

2. Start process analysis

11. Start the code in the ROM after powering

    Start with reset vector.
    Initialize the stack space
    Find and initialize the boot device (sd/nand/emmc)
    Load the preloader into the SRAM and jump to the preloader to execute the code

22. preloader execution

    Creating a C Operating Environment
    Necessary hardware initialization
    Loading ATF (Security-Related)
    Load and jump to lk execution

Copy code

33.lk implementation

    Get the parameters passed in the preloader
    Makes Mmu
    Initialize the necessary hardware equipment
    Set up startup mode
    Load and jump to kernel execution

Copy code
Copy code

4Kernel execution

    Function execution portal stext
    Start Kernel
    Boot param
    Kthread
    kernel_init
    init.rc

Copy code