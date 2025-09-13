Based on MT6750T

1. Hardware block diagram

USB 2.0 IP consists of the following parts:

    PHY & MAC is responsible for high, full, and low speed connections.
    USB2.0 supports on-the-go (OTG) function, one person is divided into two corners, can attack and withstand, invincible
    When playing as a host, the Extension Host Controller Interface (XHCI) manages the connected device with the root HUB on it.
    When playing peripheral, the dev controller takes over.

 

2. As a Host

    Supports high, full, low speed devices
    Low Power Management (LPM)
    Supports four types of pipe types: Control, Bulk, Interrupt, and Isochronous, corresponding to 4 types of transmission methods.
    Intelligent scheduling algorithm
    Up to 15 devices can be connected
    Maximum of 32 endpoints for configuration

 

3. as a Device

    Support for high and full speed hosts
    Queue management with scatter/gather DMA
    LPM
    Supports up to 8 OUT endpoints and 8 IN endpoints, excluding ep0
    Each endpoint is assigned a separate FIFO
    Each endpoint supports Bulk, Interrupt, and Isochronous, and Control is performed by the default ep0.

 

 

