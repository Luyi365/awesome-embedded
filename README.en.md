# Awesome Embedded [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<!-- i18n:language-selector:start -->
[中文](README.md) | **English**
<!-- i18n:language-selector:end -->

<!--lint disable awesome-list-item double-link-->

> A carefully curated collection of open-source embedded code libraries, classified in detail by function and covering 💥 **most** development scenarios.  
> Unlike most Awesome lists, it collects relevant repositories and records **key usage notes** for selected libraries. 📝

A good open-source project is the result of community effort. If anything below interests you, please leave a comment through [Issues](https://github.com/Luyi365/Awesome-Embedded/issues):

- Recommend a strong embedded open-source library, including code snippets;
- Write up your experience using a listed library, such as an introductory tutorial or hard-won pitfalls;
- Report documentation errors or share suggestions;

<ins>For classification details and other collections, see [✨ Additional Resources](#-additional-resources).</ins>

#### TODO

- [ ] Add a maker-project category
- [ ] Add a tools category
- [ ] Add related skills, knowledge bases, and more
- [ ] Open up the repositories in the list that require access permissions

---

## 📚 Contents

#### Single-purpose

- [Pin and Control Library](#pin-and-control-library)
- [Timer and Time Library](#timer-and-time-library)
- [Memory and File System Library](#memory-and-file-system-library)
- [Board-Level Bus Protocol Libraries](#board-level-bus-protocol-libraries)
- [Data Structure and Data Processing Libraries](#data-structure-and-data-processing-libraries)
- [Communication Protocol and Format Parsing Library](#communication-protocol-and-format-parsing-library)
- [Logging and Terminal Interaction Library](#logging-and-terminal-interaction-library)
- [Validation, Security, Boot, and Update Library](#validation-security-boot-and-update-library)
- [UI and Menu Library](#ui-and-menu-library)
- [Kernel and Foundation Framework Library](#kernel-and-foundation-framework-library)
- [Exception Snapshot and Testing Libraries](#exception-snapshot-and-testing-libraries)
- [Algorithms and AI Libraries](#algorithms-and-ai-libraries)

#### Integrated-purpose

- [System and Thread Library](#system-and-thread-library)
- [Module Collection Packages](#module-collection-packages)

#### Other

- [Chip and Toolchain Adaptation Libraries](#chip-and-toolchain-adaptation-libraries)
- [Engine (Simulation) Libraries](#engine-simulation-libraries)

---

## [Pin and Control Library](./io-control-lib/README.en.md)

### [Buttons](./io-control-lib/README.en.md#buttons)

- [key_detect](./io-control-lib/README.en.md#key_detect) - Simple button-detection component that uses button registration and lets you set single-click/double-click/long-press properties for each button individually.
- [key_module](./io-control-lib/README.en.md#key_module) - Simple button-detection module that uses event callbacks and provides the other basic functions apart from matrix keys.
- [FlexibleButton](./io-control-lib/README.en.md#flexiblebutton) - Stable button-processing library that scans and processes all button states in one pass, with triggers for a variety of button events, and leaves notes on how to implement combination buttons and interrupt triggering.
- [MultiButton](./io-control-lib/README.en.md#multibutton) - State-machine button library designed with an object-oriented approach, so that each button object is managed by its own data structure.
- [cotKey](./io-control-lib/README.en.md#cotkey) - Listener-based button-recognition library that is more flexible than other button libraries, covering single click, double click, multiple click, short press, long press, and other requirements.
- [key_board](./io-control-lib/README.en.md#key_board) - Uses button registration and heap memory by default, scanning and processing all button states at once, and includes matrix-keypad and combination-button functionality.
- [LwBTN](./io-control-lib/README.en.md#lwbtn) - Professional button-event management library with rich configuration and comprehensive features.

### [LED](./io-control-lib/README.en.md#led)

- [cotLed](./io-control-lib/README.en.md#cotled) - Lightweight LED control module capable of driving multiple LED mode states (blinking, breathing, custom, and so on).
- [led_module](./io-control-lib/README.en.md#led_module) - Simple LED display library built on object-oriented and simple-factory patterns, with no custom modes but with color attributes.

### [PID](./io-control-lib/README.en.md#pid)

- [pid_temperature_control](./io-control-lib/README.en.md#pid_temperature_control) - PID temperature control; a solid example whose approach extends well to other domains.

### [CNC](./io-control-lib/README.en.md#cnc)

- [Grbl](./io-control-lib/README.en.md#grbl) - An industry-renowned open-source CNC codebase used for laser cutters, automated handwriting machines, drilling machines, graffiti painters, and quirky plotters; a maker favorite and an industry standard.
- [µCNC](./io-control-lib/README.en.md#µcnc) - General-purpose CNC firmware for microcontrollers that keeps its features compact and its components modular.

---

## [Timer and Time Library](./timer-time-lib/README.en.md)

### [Timers](./timer-time-lib/README.en.md#timers)

- [MultiTimer](./timer-time-lib/README.en.md#multitimer) - Software-simulated timer module that replaces the conventional flag-checking approach, operating almost identically to a hardware timer.
- [SmartTimer](./timer-time-lib/README.en.md#smarttimer) - A very practical timer scheduler for bare-metal systems. Besides basic polling callbacks, it can also set the number of polling iterations.
- [microseconds](./timer-time-lib/README.en.md#microseconds) - Microsecond-level timer library with blocking and non-blocking delays. It mainly abstracts the different clocks on the same chip, making it easier to switch the underlying timer.
- [perf_counter](./timer-time-lib/README.en.md#perf_counter) - Based on the Cortex-M SysTick, it provides not only basic timer functions but also code-section cycle measurement and timing services, so it can serve as a functional extension of an ordinary clock.
- [mx_timlib](./timer-time-lib/README.en.md#mx_timlib) - Lightweight timer component that works on both bare metal and RTOS, supporting one-shot triggering, pausing, changing the period on the fly, and more.

### [Watchdogs](./timer-time-lib/README.en.md#watchdogs)

- [LwWDG](./timer-time-lib/README.en.md#lwwdg) - Lightweight watchdog library aimed mainly at operating systems. It monitors multiple threads and resets the system when one fails.

### [Time-related](./timer-time-lib/README.en.md#time-related)

- [LwDTC](./timer-time-lib/README.en.md#lwdtc) - Utility library for dates, times, and cron. Because Cron supports only numbers, rather than strings, parsing is faster.

---

## [Memory and File System Library](./mem-fs-lib/README.en.md)

### [Memory Management](./mem-fs-lib/README.en.md#memory-management)

- [memory](./mem-fs-lib/README.en.md#memory) - A minimalist memory management module that only provides memory allocation and release, with no other features.
- [mem_malloc](./mem-fs-lib/README.en.md#mem_malloc) - Simple and practical memory management module that does not produce memory fragmentation.
- [tlsf](./mem-fs-lib/README.en.md#tlsf) - Heap allocator using the TLSF algorithm. It supports dynamically adding and removing memory-pool regions, has $O(1)$ allocation complexity, and does not emphasize thread safety.
- [LwMEM](./mem-fs-lib/README.en.md#lwmem) - Professional memory management library with C++-like wrapper functions. It permits fragmented memory use and emphasizes RTOS thread safety.
- [jemalloc](./mem-fs-lib/README.en.md#jemalloc) - A high-performance memory allocator suitable for large-scale memory allocation and release in multithreaded environments.
- [LWMalloc](./mem-fs-lib/README.en.md#lwmalloc) - Lightweight dynamic memory allocator for Linux, designed to replace the default ptmalloc allocator with better performance and memory usage.
- [dlmalloc](./mem-fs-lib/README.en.md#dlmalloc) - Lightweight dynamic memory allocator with additional memory monitoring and exception logging, making it a great fit for bare-metal projects as a replacement for the native malloc library.

### [Read/Write Wrapper Layer](./mem-fs-lib/README.en.md#readwrite-wrapper-layer)

- [flashMultipleErase](./mem-fs-lib/README.en.md#flashmultipleerase) - Emulates EEPROM with FLASH and uses sequential writing to achieve more storage cycles and extend storage life.
- [eepromfs](./mem-fs-lib/README.en.md#eepromfs) - Simple file-like data read/write library based on EEPROM. What it does is not a true file system; instead, it simulates data reads and writes as files.
- [Dhara](./mem-fs-lib/README.en.md#dhara) - NAND flash translation layer (FTL) for small microcontrollers. It is mainly used to manage FLASH read, write, and erase operations. It sits between the FLASH device and the file system layer.
- [kFlashFile](./mem-fs-lib/README.en.md#kflashfile) - Lightweight file-data storage solution based on NOR Flash, primarily for projects that require data to be preserved after power loss.
- [esp_partition](./mem-fs-lib/README.en.md#esp_partition) - Partition-table library from ESP that wraps SPI Flash read/write operations and allows flash access by block.
- [NVS](./mem-fs-lib/README.en.md#nvs) - Non-volatile storage library from ESP, primarily for storing key-value data in flash. Together with other ESP tools, it supports encryption, partition-image generation, and other functions.
- [FlashStore](./mem-fs-lib/README.en.md#flashstore) - Uses A/B dual-page Flash storage with block-level access and power-loss protection; well suited to configuration parameters and infrequent updates.

### [File Systems](./mem-fs-lib/README.en.md#file-systems)

- [FatFs](./mem-fs-lib/README.en.md#fatfs) - A renowned file system library that is very easy to port, supporting the exFAT file system, 64-bit LBA, and GPT. It can be configured with macros according to functionality and emphasizes thread safety.
- [JesFs](./mem-fs-lib/README.en.md#jesfs) - Lightweight serial NOR flash file system designed for resource-constrained embedded systems. It is suitable for IoT use cases such as data collection, event logging, and firmware updates.
- [RanFs](./mem-fs-lib/README.en.md#ranfs) - Lightweight file system module providing POSIX-compatible file operations and emphasizing efficiency and data reliability.
- [littlefs](./mem-fs-lib/README.en.md#littlefs) - A safe file system designed for microprocessors, with power-loss protection, wear leveling, low resource consumption, and other features.
- [SPIFFS](./mem-fs-lib/README.en.md#spiffs) - File system designed for low memory (<=128MB), using statically sized ram buffers and providing wear leveling and other functions.
- [lwext4](./mem-fs-lib/README.en.md#lwext4) - Provides an Ext2/3/4 file system for microcontrollers, with file lookup and power-loss resilience, but without wear leveling.
- [UTFS](./mem-fs-lib/README.en.md#utfs) - Tiny TAR-like embedded file system that aims to keep the storage layout from being broken as data changes; it has no directories, wear leveling, or journaling.

---

## [Board-Level Bus Protocol Libraries](./board-bus-lib/README.en.md)

### [UART](./board-bus-lib/README.en.md#uart)

- [LwOW](./board-bus-lib/README.en.md#lwow) - Professional 1-Wire protocol library that supports communication through UART or a single GPIO and provides thread-safe APIs.
- [MUDLink](./board-bus-lib/README.en.md#mudlink) - Elevates UART serial communication to a link/transport layer, with delivery guarantees, flow control, link-performance statistics, and more.

### [CDbus](./board-bus-lib/README.en.md#cdbus)

- [CDBUS](./board-bus-lib/README.en.md#cdbus-1) - A simple, efficient fieldbus compatible with UART and RS-485 protocols and hardware. It introduces hardware packet segmentation and arbitration, allowing every node to send and receive packets freely.

### [Modbus](./board-bus-lib/README.en.md#modbus)

- [freemodbus](./board-bus-lib/README.en.md#freemodbus) - Modbus protocol stack ported by armink, supporting both master and slave functionality.
- [nanoMODBUS](./board-bus-lib/README.en.md#nanomodbus) - A compact Modbus library that can be feature-trimmed as needed and is intended for resource-constrained environments.

### [I2C](./board-bus-lib/README.en.md#i2c)

- [i2c_scanner](./board-bus-lib/README.en.md#i2c_scanner) - I2C device-scanning library that can scan the number and addresses of onboard I2C devices.
- [i2cdevlib](./board-bus-lib/README.en.md#i2cdevlib) - Abstracts I2C devices in the form of C++ classes, aiming to simplify I2C device integration and porting across different platforms.

### [SPI](./board-bus-lib/README.en.md#spi)

- [SFUD](./board-bus-lib/README.en.md#sfud) - An open-source universal serial SPI Flash driver library that supports a range of Flash chips through device tables.

### [USB](./board-bus-lib/README.en.md#usb)

- [TinyUSB](./board-bus-lib/README.en.md#tinyusb) - An open-source cross-platform USB host/device stack for embedded systems. It is memory-safe, uses no dynamic allocation, is thread-safe, and defers all interrupt events for handling in non-ISR task functions.
- [CherryUSB](./board-bus-lib/README.en.md#cherryusb) - USB host/device protocol stack for embedded systems (with USB IP). It is portable across platforms and suits chips that lack a built-in USB protocol stack.

### [Interboard Communication](./board-bus-lib/README.en.md#interboard-communication)

- [uart_stream](./board-bus-lib/README.en.md#uart_stream) - Serial data-stream processing library built on FreeRTOS and cJSON, with TX/RX buffering, framing, request-response, and more; suited to interboard communication.
- [ESSL](./board-bus-lib/README.en.md#essl) - ESP's serial slave link component, allowing a host to communicate with slaves through bus drivers and the corresponding protocol. In essence, it is MCU-to-MCU communication with an additional layer.
- [SACP](./board-bus-lib/README.en.md#sacp) - Snapmaker's device data-communication protocol, implemented in C++ for communication among multiple devices in a complete machine.

---

## [Data Structure and Data Processing Libraries](./data-struct-process-lib/README.en.md)

### [Queues](./data-struct-process-lib/README.en.md#queues)

- [CBUF](./data-struct-process-lib/README.en.md#cbuf) - C++-based macro implementation of a ring buffer that is simple and easy to use.
- [sys/queue](./data-struct-process-lib/README.en.md#sysqueue) - Queue and linked-list header files used by Linux and FreeBSD. They are implemented entirely with macros and can link arbitrary types, such as structs.
- [byte_queue](./data-struct-process-lib/README.en.md#byte_queue) - Ring queue supporting arbitrary types, wrapped with macros and simple to use.
- [queue](./data-struct-process-lib/README.en.md#queue) - General-purpose queue supporting arbitrary data types; simple and efficient to use.
- [Ring-Buffer](./data-struct-process-lib/README.en.md#ring-buffer) - A ring-buffer library suitable for programs without a specified storage size.
- [wl_queue](./data-struct-process-lib/README.en.md#wl_queue) - Ring queue supporting arbitrary data types. It uses C overloading techniques and emphasizes thread safety.
- [RingBuffer](./data-struct-process-lib/README.en.md#ringbuffer) - Practical, fully featured ring-buffer library that uses heap-memory allocation.
- [queue](./data-struct-process-lib/README.en.md#queue-1) - Simple, highly extensible queue library that also supports zero-copy queue reads and writes (suitable for individual elements that use large amounts of memory, effectively reducing function execution time).
- [QueueForMcu](./data-struct-process-lib/README.en.md#queueformcu) - Queue module for non-RTOS systems that dynamically creates queue objects and buffers.
- [ConcurrentQueue](./data-struct-process-lib/README.en.md#concurrentqueue) - An industrial-grade lock-free queue based on C++; it requires no locks and places strong emphasis on thread safety.
- [LwRB](./data-struct-process-lib/README.en.md#lwrb) - Professional FIFO ring-buffer library with no dynamic memory allocation, suitable for MDA transfers and focused on thread and interrupt safety.
- [fifofast](./data-struct-process-lib/README.en.md#fifofast) - FIFO library optimized for MCUs, intended to reduce CPU and SRAM consumption as much as possible.

### [Streams](./data-struct-process-lib/README.en.md#streams)

- [xprintf](./data-struct-process-lib/README.en.md#xprintf) - Embedded string functions that substitute for conventional printf functionality and can dynamically write strings to different peripherals. Their main purpose is to interact with multiple peripherals rather than a terminal.
- [CMSIS-Stream](./data-struct-process-lib/README.en.md#cmsis-stream) - ARM-official data-stream processing component with graphical representations, suitable for professional projects and multi-device data-stream processing.

### [Data Structure Collections](./data-struct-process-lib/README.en.md#data-structure-collections)

- [LyDSS](./data-struct-process-lib/README.en.md#lydss) - Collection library with a very comprehensive range of containers, offering a dozen or so types such as pools, queues, streams, and tables; the containers are independent of each other and can be called on their own.
- [uthash](./data-struct-process-lib/README.en.md#uthash) - Provides data-structure libraries for hashes, lists, rings, and more; header-only.

### [Databases](./data-struct-process-lib/README.en.md#databases)

- [cotParam](./data-struct-process-lib/README.en.md#cotparam) - Manages parameters in a table-driven manner, including default, minimum, and maximum values.
- [EasyFlash](./data-struct-process-lib/README.en.md#easyflash) - A simple Key-Value database that provides variable KV pairing, IAP data modification (for upgrades), log storage, and other functions.
- [FlashDB](./data-struct-process-lib/README.en.md#flashdb) - Provides both KV and TS databases; compared with EasyFlash, it focuses more on the database itself and provides fewer extra features.
- [IonDB](./data-struct-process-lib/README.en.md#iondb) - Key-value storage library for embedded devices, supporting duplicate keys and self-written query conditions.
- [EmbedDB](./data-struct-process-lib/README.en.md#embeddb) - Relational database optimized for time series; besides key-value search, it also supports SQL queries.
- [Nanopb](./data-struct-process-lib/README.en.md#nanopb) - Lightweight Protobuf implementation supporting C. Protobuf is a data format developed by Google. It can be used for data storage and communication protocols and is independent of language and platform, allowing data communication across different devices and languages.
- [ITTIA DB](./data-struct-process-lib/README.en.md#ittia-db) - A powerful real-time embedded database mainly for embedded systems and IoT devices, used for on-device monitoring, storage, and analysis of time-series data; it requires a commercial license.
- [linq4c](./data-struct-process-lib/README.en.md#linq4c) - Implements C# LINQ methods in C.
- [SQLite](./data-struct-process-lib/README.en.md#sqlite) - The most widely used industry-standard embedded database, using SQL syntax and disk files.
- [LittleD](./data-struct-process-lib/README.en.md#littled) - Provides a SQL frontend for managing data under the relational model.

### [Compression Libraries](./data-struct-process-lib/README.en.md#compression-libraries)

- [lz4](./data-struct-process-lib/README.en.md#lz4) - An extremely fast lossless compression-algorithm library, suitable for data compression during communication.
- [heatshrink](./data-struct-process-lib/README.en.md#heatshrink) - Embedded decompression library with extremely low resource consumption. Related documentation is sparse.
- [TJpgDec](./data-struct-process-lib/README.en.md#tjpgdec) - JPEG image-decompression module optimized for embedded systems.

---

## [Communication Protocol and Format Parsing Library](./protocol-format-parser-lib/README.en.md)

### [Web-Server](./protocol-format-parser-lib/README.en.md#web-server)

- [LightTPD](./protocol-format-parser-lib/README.en.md#lighttpd) - A lightweight, high-performance open-source Web server designed for high-concurrency, low-memory-use scenarios. It is more suitable for embedded devices than Apache or Nginx.
- [Mongoose](./protocol-format-parser-lib/README.en.md#mongoose) - An event-driven networking library for C / C++. Besides the basic protocol stack, it includes HTTP and MQTT service protocols, runs on bare metal and RTOS, and includes a UI builder. Commercial use has paid restrictions.
- [Boa](./protocol-format-parser-lib/README.en.md#boa) - A small open-source Web server for embedded applications. It has not been maintained since 2005 and has known security vulnerabilities, so it is not recommended.
- [mini-httpd](./protocol-format-parser-lib/README.en.md#mini-httpd) - Ultra-lightweight server with support for CGI, SSI, HTTPS, and more.
- [Tiny HTTPd](./protocol-format-parser-lib/README.en.md#tiny-httpd) - An old HTTP server library that's now outdated, but a good fit for anyone who wants to learn how servers handle requests.

### [Web-Plugin](./protocol-format-parser-lib/README.en.md#web-plugin)

- [FastCGI](./protocol-format-parser-lib/README.en.md#fastcgi) - Improves traditional CGI performance and adds distributed-computing and multi-role features.
- [libevent](./protocol-format-parser-lib/README.en.md#libevent) - Event-driven library for network servers, intended to replace event loops in event-driven network servers.
- [rtty](./protocol-format-parser-lib/README.en.md#rtty) - Access a device terminal through the Web; suitable for embedded Linux and quite interesting.
- [Nanomsg](./protocol-format-parser-lib/README.en.md#nanomsg) - A socket library for "scalability protocols" that provides several common communication patterns. Scalability protocols define how multiple application systems communicate to form a large distributed system.
- [url](./protocol-format-parser-lib/README.en.md#url) - Simple URL parsing module that can parse information from different segments.
- [tiny-curl](./protocol-format-parser-lib/README.en.md#tiny-curl) - cURL library for embedded systems that supports only HTTP.

### [RPC](./protocol-format-parser-lib/README.en.md#rpc)

- [ERPC](./protocol-format-parser-lib/README.en.md#erpc) - A remote-call framework built on the cJSON, libevent, and libuv open-source libraries, including state notification, data encryption, exception monitoring, and more.
- [EmbedXrpc](./protocol-format-parser-lib/README.en.md#embedxrpc) - RPC communication protocol that enables business logic without focusing on the protocol itself and includes a code-generation tool.
- [erpc](./protocol-format-parser-lib/README.en.md#erpc-1) - NXP's open-source Remote Procedure Call (RPC) system for multi-chip embedded systems and heterogeneous multi-core SoCs.

### [TCP/IP](./protocol-format-parser-lib/README.en.md#tcpip)

- [lwIP](./protocol-format-parser-lib/README.en.md#lwip) - A small open-source TCP/IP stack and one of the most widely used embedded network stacks, present in most IoT systems.
- [CycloneTCP](./protocol-format-parser-lib/README.en.md#cyclonetcp) - Dual IPv4/IPv6 stack for embedded applications that simplifies Internet deployment.
- [onps](./protocol-format-parser-lib/README.en.md#onps) - Domestic network protocol stack with the same design goal as Lwip, for resource-constrained microcontroller systems, providing a complete ethernet/ppp/tcp/ip protocol-family implementation. It comes with very detailed documentation, making it a great read for Chinese developers.
- [wolfIP](./protocol-format-parser-lib/README.en.md#wolfip) - A tiny TCP/IP stack with no dynamic memory allocation, intended as a better alternative to lwIP and designed to work seamlessly with the wolfSSL library.
- [dyad](./protocol-format-parser-lib/README.en.md#dyad) - Socket-based asynchronous networking library. It supports only TCP communication, for creating small standalone device servers and adding network support to existing projects.
- [tcp_socket](./protocol-format-parser-lib/README.en.md#tcp_socket) - TCP Socket wrapper library based on the POSIX interface, designed to simplify common TCP operations.

### [SSH](./protocol-format-parser-lib/README.en.md#ssh)

- [tinyssh](./protocol-format-parser-lib/README.en.md#tinyssh) - A minimalist SSH server that implements part of SSHv2 and, for security reasons, does not accept environment-variable requests from clients.
- [wolfSSH](./protocol-format-parser-lib/README.en.md#wolfssh) - Lightweight SSHv2 client and server library written in ANSI C.

### [HTTP](./protocol-format-parser-lib/README.en.md#http)

- [libevhtp](./protocol-format-parser-lib/README.en.md#libevhtp) - Low-overhead HTTP library for embedded devices.

### [MQTT](./protocol-format-parser-lib/README.en.md#mqtt)

- [Paho MQTT](./protocol-format-parser-lib/README.en.md#paho-mqtt) - MQTT library for embedded platforms, containing three sublibraries: packet serialization, C clients, and C++ clients.
- [mqttclient](./protocol-format-parser-lib/README.en.md#mqttclient) - A high-performance, highly stable cross-platform MQTT client with a concise API, seamless integration with the Mbed TLS library, and an online code-generation tool.
- [Mosquitto](./protocol-format-parser-lib/README.en.md#mosquitto) - An open-source message broker from Eclipse, mainly used to implement MQTT. Its lightweight design and low resource usage make it suitable for enterprise IoT projects.
- [wolfMQTT](./protocol-format-parser-lib/README.en.md#wolfmqtt) - Lightweight MQTT protocol client library supporting multiple platforms.

### [RF](./protocol-format-parser-lib/README.en.md#rf)

- [RadioLib](./protocol-format-parser-lib/README.en.md#radiolib) - C++-based universal wireless communication library that integrates various modules and protocols (OOK, FSK, LoRa, and more) into one unified system.

### [Thread](./protocol-format-parser-lib/README.en.md#thread)

- [OpenThread](./protocol-format-parser-lib/README.en.md#openthread) - A Google product and an open-source implementation of the Thread system.

### [Bluetooth](./protocol-format-parser-lib/README.en.md#bluetooth)

- [bluetooth_stack](./protocol-format-parser-lib/README.en.md#bluetooth_stack) - An open-source low-power dual-mode Bluetooth protocol stack for learning; its author provides many tutorials.
- [BTstack](./protocol-format-parser-lib/README.en.md#btstack) - A lightweight, open-source Bluetooth protocol stack designed for embedded systems and resource-constrained devices, suited to low-power and high-flexibility scenarios.
- [NimBLE](./protocol-format-parser-lib/README.en.md#nimble) - Open-source Bluetooth protocol stack (including host and controller) separated from Apache Mynewt; it completely replaces the proprietary SoftDevice on Nordic chipsets.

### [GNSS](./protocol-format-parser-lib/README.en.md#gnss)

- [LwGPS](./protocol-format-parser-lib/README.en.md#lwgps) - Simple NMEA message parsing library with built-in support for four GPS messages: GPGGA, GPGSA, GPGSV, and GPRMC; custom messages are also supported.
- [RTKLIB](./protocol-format-parser-lib/README.en.md#rtklib) - Benchmark library in the RTK field, widely used commercially and by the community, and also a textbook-style reference manual.
- [Ntrip](./protocol-format-parser-lib/README.en.md#ntrip) - Simple Ntrip protocol library written in C++, including a rover (Client), central server (Caster), and reference station (CORS).

### [AT](./protocol-format-parser-lib/README.en.md#at)

- [AT Command](./protocol-format-parser-lib/README.en.md#at-command) - Communication parsing module for AT commands, suited to Modem, WIFI modules, Bluetooth, and other scenarios that communicate through AT commands or ASCII command lines.
- [Xradio_atcmd](./protocol-format-parser-lib/README.en.md#xradio_atcmd) - AT command parsing library extracted from the Xradio SDK, with abundant command examples and based on RTOS.

### [Base64](./protocol-format-parser-lib/README.en.md#base64)

- [base64](./protocol-format-parser-lib/README.en.md#base64-1) - Minimalist base64 codec library containing just 2 functions: encode and decode.
- [base64](./protocol-format-parser-lib/README.en.md#base64-2) - SIMD- and OpenMP-accelerated base64 codec library that uses no dynamic memory and emphasizes thread safety.

### [CSV](./protocol-format-parser-lib/README.en.md#csv)

- [MiniCSV](./protocol-format-parser-lib/README.en.md#minicsv) - A minimalist CSV parser that handles multiple lines, escaped characters in escaped rows and columns, blank lines, rows with a variable number of columns, and Windows or Unix-style line endings.
- [CRStrLib](./protocol-format-parser-lib/README.en.md#crstrlib) - Parses strings in csv and other formats, extracts values, and validates frame headers and trailers.
- [fast-cpp-csv-parser](./protocol-format-parser-lib/README.en.md#fast-cpp-csv-parser) - C++-based CSV parser that is small, easy to use, and implemented in a single header file.

### [INI](./protocol-format-parser-lib/README.en.md#ini)

- [libinimini](./protocol-format-parser-lib/README.en.md#libinimini) - Minimalist ini parsing library for microcontrollers that works on strings, with controllable memory use.
- [inih](./protocol-format-parser-lib/README.en.md#inih) - INI parsing library suitable for embedded systems, with syntax and parsing options and comprehensive features.
- [iniparser](./protocol-format-parser-lib/README.en.md#iniparser) - INI parsing library written in C, portable to embedded systems and focused on thread safety, with a parsing style similar to cJSON.

### [TLV](./protocol-format-parser-lib/README.en.md#tlv)

- [ITLV](./protocol-format-parser-lib/README.en.md#itlv) - Optimized TLV data format that is extremely simple and lightweight. Custom data formats can be built on it, and it includes CRC validation.
- [TLV](./protocol-format-parser-lib/README.en.md#tlv-1) - Encoding implementation of the TLV format.

### [JSON](./protocol-format-parser-lib/README.en.md#json)

- [cJSON](./protocol-format-parser-lib/README.en.md#cjson) - A lightweight JSON parser in ANSI C and a fairly native JSON parsing library.
- [struct2json](./protocol-format-parser-lib/README.en.md#struct2json) - Based on cJSON, an extremely convenient library for rapid conversion between C structures and JSON.
- [cson](./protocol-format-parser-lib/README.en.md#cson) - Based on cJSON, a json-struct model parsing tool running on the C platform. It makes JSON parsing more convenient.
- [json](./protocol-format-parser-lib/README.en.md#json-1) - Simple and efficient C library for generating and parsing json, suitable for simple projects.
- [JSMN](./protocol-format-parser-lib/README.en.md#jsmn) - Minimalist JSON parser with zero-copy parsing and no parsing correction.
- [lwjson](./protocol-format-parser-lib/README.en.md#lwjson) - General JSON parser library optimized for embedded systems.
- [MojoJson](./protocol-format-parser-lib/README.en.md#mojojson) - General JSON parser library implemented with object-oriented ideas and providing a C version.
- [LJSON](./protocol-format-parser-lib/README.en.md#ljson) - Claimed to be the fastest JSON parser library, with extremely powerful features covering nearly all JSON parsing needs.
- [json-parser](./protocol-format-parser-lib/README.en.md#json-parser) - Simple, standard, practical JSON library for parsing and generation.
- [Frozen](./protocol-format-parser-lib/README.en.md#frozen) - JSON parsing and generation library with a scanf/printf-like interface, including a base64 encoder and binary data decoder.
- [sj.h](./protocol-format-parser-lib/README.en.md#sjh) - Minimalist JSON parsing library in C using a zero-copy strategy that parses the original data directly.

### [XML](./protocol-format-parser-lib/README.en.md#xml)

- [simple_xml](./protocol-format-parser-lib/README.en.md#simple_xml) - XML parsing library with complete functionality and bidirectional parsing support.
- [TinyXML-2](./protocol-format-parser-lib/README.en.md#tinyxml-2) - XML parsing library based on C++. It uses a document object model (DOM) and can conveniently convert between XML and C++ objects.

### [TOML](./protocol-format-parser-lib/README.en.md#toml)

- [TOML](./protocol-format-parser-lib/README.en.md#toml-1) - Data markup format that is more extensible than INI and lacks the deeply nested JSON and YAML indentation syntax; it is not widely known.

### [Other Formats](./protocol-format-parser-lib/README.en.md#other-formats)

- [LwPKT](./protocol-format-parser-lib/README.en.md#lwpkt) - General packet protocol library with variable data lengths and theoretically unlimited packet length. It allows multiple annotations using sender and receiver addresses on a network and includes CRC validation.
- [xpack](./protocol-format-parser-lib/README.en.md#xpack) - Converts between C++ structures and JSON/XML/YAML/BSON/MySQL/SQLite; header-only.
- [Uart_Transfer_BIN_to_exFlash](./protocol-format-parser-lib/README.en.md#uart_transfer_bin_to_exflash) - Adds frame attributes to serial communication, enabling convenient and reliable data transfer to Flash.

---

## [Logging and Terminal Interaction Library](./log-term-lib/README.en.md)

### [LOG Logging](./log-term-lib/README.en.md#log-logging)

- [dbuglib](./log-term-lib/README.en.md#dbuglib) - Compact logging library that only provides output display and can adjust log levels to filter logs at specified levels, equivalent to the printf functionality that generic SDKs include.
- [log.c](./log-term-lib/README.en.md#logc) - A minimalist logging library that only provides output display and recording. It is based on the C99 standard, so you need to redirect the output yourself when using it on embedded systems.
- [log](./log-term-lib/README.en.md#log) - Compact logging module whose output includes the time, log type, content, file name, line number, function name, and other information.
- [alog](./log-term-lib/README.en.md#alog) - Streamlined output logging component with color and mutex locking.
- [LwPRINTF](./log-term-lib/README.en.md#lwprintf) - Safe, concise standard-output utility library that allows multiple output streams to be redirected; all APIs are reentrant.
- [EasyLogger](./log-term-lib/README.en.md#easylogger) - A relatively comprehensive logging library supporting dynamic filtering and color selection. It emphasizes thread safety and supports asynchronous and buffered output modes.
- [zlog](./log-term-lib/README.en.md#zlog) - A pure C logging function library that is highly reliable, high-performance, thread-safe, flexible, and conceptually clear; it does not support content filtering or parsing.
- [logger](./log-term-lib/README.en.md#logger) - Simple, easy-to-use logging library with colors, timestamps, and locking. It supports both synchronous and asynchronous modes and works with bare-metal systems and FreeRTOS.

### [Terminal Interaction](./log-term-lib/README.en.md#terminal-interaction)

- [cmd-parser](./log-term-lib/README.en.md#cmd-parser) - Minimalist command-parsing library that triggers functions through strings, which is a pretty interesting approach.
- [LwSHELL](./log-term-lib/README.en.md#lwshell) - Lightweight shell library that is simple and easy to use and includes command descriptions.
- [debugcmd](./log-term-lib/README.en.md#debugcmd) - A feature-complete command-line parsing library providing Tab completion, help viewing, subcommand registration, and other functions.
- [Argtable3](./log-term-lib/README.en.md#argtable3) - Standardized command-line parsing library for custom operation commands that follows the POSIX interface.
- [nr_micro_shell](./log-term-lib/README.en.md#nr_micro_shell) - Standard command-line interaction library that provides Tab command completion and command history lookup, with native support for ENV tools.
- [letter shell](./log-term-lib/README.en.md#letter-shell) - A powerful embedded command-line interaction library providing nearly all shell functions and allowing functions to be executed directly through function addresses.
- [Xradio_console](./log-term-lib/README.en.md#xradio_console) - Console library extracted from Allwinner's XR806 chip. Its commands use a hierarchical structure, making it suitable when there are many commands; it is based on RTOS.
- [easyShell](./log-term-lib/README.en.md#easyshell) - Simple and easy-to-use microcontroller shell that supports Tab completion.
- [esh](./log-term-lib/README.en.md#esh) - A library that turns a serial port into a shell, supporting C/C++/assembly; user commands can be registered at compile time.
- [CherrySH](./log-term-lib/README.en.md#cherrysh) - Feature-packed shell library that feels as powerful as a PC terminal, with completion, history, and more. It supports bare metal and RTOS.

---

## [Validation, Security, Boot, and Update Library](./secure-boot-update-lib/README.en.md)

### [Validation and Security](./secure-boot-update-lib/README.en.md#validation-and-security)

- [crc-lib-c](./secure-boot-update-lib/README.en.md#crc-lib-c) - Minimalist CRC library implementing 21 commonly used CRC parameter models, with no extensions.
- [tiny-AES-c](./secure-boot-update-lib/README.en.md#tiny-aes-c) - A compact, portable AES library providing ECB, CTR, and CBC encryption modes.
- [key](./secure-boot-update-lib/README.en.md#key) - Minimalist encryption algorithm used with keys. It is single-purpose but practical, and suitable for network encryption and similar applications.
- [wolfCrypt](./secure-boot-update-lib/README.en.md#wolfcrypt) - Lightweight cryptographic library from wolfSSL that supports many popular algorithms and ciphers, suitable for enterprise projects.
- [wolfSSL](./secure-boot-update-lib/README.en.md#wolfssl) - A lightweight, portable SSL/TLS library powered by the wolfCrypt cryptography library, aimed at IoT, embedded, and RTOS environments.
- [Mbed TLS](./secure-boot-update-lib/README.en.md#mbed-tls) - TrustedFirmware project and a widely used SSL/TLS library in the industry.
- [wolfHSM](./secure-boot-update-lib/README.en.md#wolfhsm) - A client-server framework for hardware cryptography, nonvolatile memory, and secure processing. Originally an HSM core for automotive applications, it now suits any trusted environment.
- [wolfTPM](./secure-boot-update-lib/README.en.md#wolftpm) - A portable TPM stack that provides wrapper interfaces to simplify key operations and supports bare metal, RTOS, Linux, Windows, and other platforms.
- [wolfSentry](./secure-boot-update-lib/README.en.md#wolfsentry) - A dynamic intrusion detection and prevention system (IDPS): an embedded-ready firewall engine centered on monitoring, logging, pattern matching, and notification.

### [Boot and Update](./secure-boot-update-lib/README.en.md#boot-and-update)

- [Tiny Bootloader](./secure-boot-update-lib/README.en.md#tiny-bootloader) - Simple bootloader for 8-bit and 32-bit microcontrollers that uses very few resources and supports multiple bus communication methods.
- [OpenBLT](./secure-boot-update-lib/README.en.md#openblt) - A well-known microcontroller bootloader library supporting 8-, 16-, and 32-bit microcontrollers.
- [wolfBoot](./secure-boot-update-lib/README.en.md#wolfboot) - Secure bootloader solution for 32-bit microcontrollers, supporting firmware authentication and firmware update mechanisms.
- [mOTA](./secure-boot-update-lib/README.en.md#mota) - Update component designed for 32-bit MCUs, transferred through the YModem-1K protocol.
- [MicorBoot](./secure-boot-update-lib/README.en.md#micorboot) - Bootloader module optimized for embedded microcontroller-device updates, providing power-failure protection, resumable transfers, and more.
- [MCUboot](./secure-boot-update-lib/README.en.md#mcuboot) - TrustedFirmware project: a general secure bootloader for 32-bit microcontrollers that is independent of specific systems and hardware.

---

## [UI and Menu Library](./ui-menu-lib/README.en.md)

### [HMI](./ui-menu-lib/README.en.md#hmi)

- [tslib](./ui-menu-lib/README.en.md#tslib) - Linux-based resistive touchscreen calibration algorithm library, widely used.
- [tslib_for_mcu](./ui-menu-lib/README.en.md#tslib_for_mcu) - A resistive touchscreen calibration library trimmed down from tslib, for microcontrollers.

### [Monochrome](./ui-menu-lib/README.en.md#monochrome)

- [ECBM_GUI](./ui-menu-lib/README.en.md#ecbm_gui) - A very basic monochrome GUI library that implements GUI functionality solely by storing screen content in an internal buffer. It suits small hobby projects.
- [SimpleGUI](./ui-menu-lib/README.en.md#simplegui) - GUI library designed for monochrome displays that provides simple drawing capabilities. It suits low-pixel monochrome dot-matrix screens.
- [oledlib](./ui-menu-lib/README.en.md#oledlib) - An open-source OLED graphics library with some graphics suitable for screen savers.
- [U8g2](./ui-menu-lib/README.en.md#u8g2) - Monochrome display library that provides support for various controllers and basic graphics drawing.
- [MonoGUI](./ui-menu-lib/README.en.md#monogui) - Specialized GUI system for small electronic devices with monochrome screens, offering comprehensive features and an input method. It suits devices such as electronic dictionaries and label printers.
- [WouoUI](./ui-menu-lib/README.en.md#wououi) - Inspired by Zhihui Jun's not-yet-open-source MonoUI, it implements a smooth UltraLink-like interface, uses an encoder as the controller, and has a particularly smooth and attractive upgraded version.
- [astra UI](./ui-menu-lib/README.en.md#astra-ui) - C++-based multi-level OLED menu UI with smooth transition animations.
- [GLCD](./ui-menu-lib/README.en.md#glcd) - Graphical LCD library for microcontroller-based embedded systems, including hardware drivers, text, and basic graphics drawing.

### [Color](./ui-menu-lib/README.en.md#color)

- [GuiLite](./ui-menu-lib/README.en.md#guilite) - An ultra-lightweight GUI library that supports multiple platforms and third-party libraries.
- [Olive.c](./ui-menu-lib/README.en.md#olivec) - Simple 2D graphics library for C that draws only with canvas features.
- [microui](./ui-menu-lib/README.en.md#microui) - A tiny, portable UI library that uses very little memory and is suitable for any rendering system that can draw rectangles and text.
- [LingLongGUI](./ui-menu-lib/README.en.md#linglonggui) - Efficient GUI generation library with a graphical interface editor for conveniently generating code.
- [LingDongGUI](./ui-menu-lib/README.en.md#lingdonggui) - GUI library that further encapsulates Arm-2D, aiming to improve ease of use while also supporting native APIs.
- [AAGUI](./ui-menu-lib/README.en.md#aagui) - Cross-platform, general-purpose GUI that aims to enable Android-like advanced UI development in embedded systems. It supports semi-declarative (JSON) programming and is suitable for projects similar to mobile applications.
- [GT-HMI](./ui-menu-lib/README.en.md#gt-hmi) - UI library from Shanghai Genitop intended for Chinese users, with multiple languages and font libraries, a simulator, and PC-side tools. It can be used with both RTOS and bare metal, making it suitable for practical product-level projects.
- [LVGL](./ui-menu-lib/README.en.md#lvgl) - A lightweight general-purpose graphics library that is open source, free, and has almost everything needed for a GUI. It suits project-level devices.
- [AWTK](./ui-menu-lib/README.en.md#awtk) - ZLG's GUI graphics library, open source and free.
- [TouchGFX](./ui-menu-lib/README.en.md#touchgfx) - STM32's GUI graphics library with powerful features and graphical editing software, generally suitable only for STM32 development.
- [GUIX](./ui-menu-lib/README.en.md#guix) - GUI graphics library provided by Azure RTOS; it is mature, convenient to develop with, open source, and free.
- [emWin](./ui-menu-lib/README.en.md#emwin) - Also known as uCGUI, it is a GUI graphics library from Segger that can be licensed for use with chips from many well-known manufacturers.
- [Embedded Wizard GUI](./ui-menu-lib/README.en.md#embedded-wizard-gui) - A very powerful GUI graphics library, but it is paid. It comes with a graphical editor.
- [Qt for MCU](./ui-menu-lib/README.en.md#qt-for-mcu) - GUI graphics library from QT, suitable for developers with QT experience, and requires payment.
- [μGFX](./ui-menu-lib/README.en.md#μgfx) - Lightweight UI library for touchscreens that focuses on performance and is free for non-commercial use.
- [MiniGUI](./ui-menu-lib/README.en.md#minigui) - Multi-platform, highly customizable UI library that can be used with chips of different performance levels; it is suitable for mobile devices and industrial fields, and is free for non-commercial use.
- [μGUI](./ui-menu-lib/README.en.md#μgui) - An open-source minimalist graphics library that is platform-independent and consists of only one source file.
- [Aeropoint GUI](./ui-menu-lib/README.en.md#aeropoint-gui) - Creates GUIs using a PPT-based approach, requires payment, and has no trial version.
- [Clay](./ui-menu-lib/README.en.md#clay) - High-performance 2D UI layout library that provides responsive layout capabilities and is not tied to any specific renderer.
- [Nuklear](./ui-menu-lib/README.en.md#nuklear) - Dependency-free graphical user interface toolkit that builds graphics through input states and drawing commands, suitable for responsive applications.
- [LinaVG](./ui-menu-lib/README.en.md#linavg) - Rendering library for 2D vector graphics.
- [BlurHash](./ui-menu-lib/README.en.md#blurhash) - Open-source image placeholder algorithm and implementation that can display a wireframe and thumbnail before images are loaded; it may be useful in embedded applications.
- [Rawdraw](./ui-menu-lib/README.en.md#rawdraw) - Cross-platform, dependency-free UI drawing system with multiple backends to choose from, such as OpenGL and software rasterization.
- [TinyGL](./ui-menu-lib/README.en.md#tinygl) - A small implementation of OpenGL for embedded systems. It simplifies complex interfaces into forms that are easier to understand and use.
- [foolrenderer](./ui-menu-lib/README.en.md#foolrenderer) - Software renderer implemented in C that does not depend on graphics libraries. In only a few thousand lines of code, it implements a set of OpenGL-like basic graphics features and real-time rendering techniques for game development, such as shadows, tangent-space normal mapping, and physically based material systems.
- [EmberGL](./ui-menu-lib/README.en.md#embergl) - OpenGL-like real-time 2D / 3D raster rendering library for MCU.
- [Cairo](./ui-menu-lib/README.en.md#cairo) - A 2D graphics library that supports multiple outputs and provides PostScript- and PDF-like drawing methods. It is primarily intended for PCs but can also be ported to embedded chips.
- [SGL](./ui-menu-lib/README.en.md#sgl) - Cross-platform all-in-one UI library for low-resource devices, with rendering capabilities such as partial screen refresh, multiple color depths, and prebuilt widgets, plus physical event management, font tools, file system integration, and more. Features can be trimmed through configuration options, making it a modern library that can be as small or as large as you need. I really like this kind of architecture.

### [Acceleration](./ui-menu-lib/README.en.md#acceleration)

- [Arm-2D](./ui-menu-lib/README.en.md#arm-2d) - 2D graphics acceleration library optimized for Cortex-M processors, positioned between GUI libraries and the driver layer.
- [GUIslice](./ui-menu-lib/README.en.md#guislice) - A simple, easy-to-use open-source GUI framework with a hacker style, no dynamic memory allocation, and a layout PC-side tool.

### [Graphics](./ui-menu-lib/README.en.md#graphics)

- [qrencode](./ui-menu-lib/README.en.md#qrencode) - QR code generation library suitable for microcontrollers.
- [QR Code generator library](./ui-menu-lib/README.en.md#qr-code-generator-library) - General-purpose QR code generation library containing versions for multiple languages, intended to achieve better performance with less code.
- [QRCode](./ui-menu-lib/README.en.md#qrcode) - QR code generation library based on QR Code generator library, optimized for systems with constrained processors and memory, and supporting all specifications from Version 1 through Version 40.

### [Glyphs](./ui-menu-lib/README.en.md#glyphs)

- [MCUFont](./ui-menu-lib/README.en.md#mcufont) - Library dedicated to fonts, implementing font compression, decompression, and text rendering (adjustment).
- [Unicorn](./ui-menu-lib/README.en.md#unicorn) - C99-based Unicode encoding and decoding library that provides basic algorithms and functionality for this encoding.
- [PixelFonts](./ui-menu-lib/README.en.md#pixelfonts) - Condensed bitmap font library for small screens, covering sizes from 5×5 to 21×11 pixels, available in both AdafruitGFX and u8g2 formats plus BDF files.

### [Menu Frameworks](./ui-menu-lib/README.en.md#menu-frameworks)

- [zBitsView](./ui-menu-lib/README.en.md#zbitsview) - A virtual multi-level menu that exists only in the logic layer and is unrelated to whether a screen is present.
- [emenu](./ui-menu-lib/README.en.md#emenu) - An unusual menu framework whose menu structure is reflected directly in the code.
- [Menu](./ui-menu-lib/README.en.md#menu) - A simple and practical menu implementation. Its architecture is not very well decoupled, but it suits students who want to learn while using it in projects.
- [cotMenu](./ui-menu-lib/README.en.md#cotmenu) - Implements multi-level deep menus with linked lists, equivalent to the display logic layer and completely decoupled from keys and displays.
- [MiaoUI](./ui-menu-lib/README.en.md#miaoui) - OLED menu UI framework based on U8g2, supporting list and icon menus, nonlinear animations, task pop-ups, and other features.
- [MultMenu](./ui-menu-lib/README.en.md#multmenu) - Combination of multi-level menus and a monochrome OLED nonlinear animation library; it is simple and convenient to port and suitable for maker projects with similar requirements.
- [SMF](./ui-menu-lib/README.en.md#smf) - C++-based menu framework providing multi-level menus and menu objects, suitable for product-level projects.
- [PageManager](./ui-menu-lib/README.en.md#pagemanager) - C++-based page lifecycle management library providing complete page scheduling capabilities, suitable for product-level projects.

---

## [Kernel and Foundation Framework Library](./kernel-framework-lib/README.en.md)

### [Events](./kernel-framework-lib/README.en.md#events)

- [cpost](./kernel-framework-lib/README.en.md#cpost) - An ultra-lightweight context-switching and task-decoupling library that uses event dispatching and is suitable for bare-metal systems.
- [LwEVT](./kernel-framework-lib/README.en.md#lwevt) - Professional event-module library with optional custom data types and attached specified functions; it can be understood as a combination of events and messages, handling event dispatching and callbacks.

### [Messages](./kernel-framework-lib/README.en.md#messages)

- [YAMI4](./kernel-framework-lib/README.en.md#yami4) - Messaging library designed for distributed systems, with particular attention to control and monitoring systems.
- [ZeroMQ](./kernel-framework-lib/README.en.md#zeromq) - A high-performance asynchronous messaging library intended for distributed or concurrent applications.
- [CDIPC](./kernel-framework-lib/README.en.md#cdipc) - An inter-process communication (IPC) mechanism and library suitable for coordinating perception, control drivers, and algorithms in real-time systems.
- [embedmq](./kernel-framework-lib/README.en.md#embedmq) - Inter-thread message dispatch library for Linux, RTOS, and bare metal, used to handle thread-level message delivery.

### [Pipes](./kernel-framework-lib/README.en.md#pipes)

- [readerwriterqueue](./kernel-framework-lib/README.en.md#readerwriterqueue) - C++ single-producer, single-consumer lock-free queue. It serves the same purpose as a pipe framework, is fast and easy to use, and emphasizes thread safety without locks.

### [Mailboxes](./kernel-framework-lib/README.en.md#mailboxes)

- [DataCenter](./kernel-framework-lib/README.en.md#datacenter) - C++ message publish-subscribe framework that provides complete mailbox services and is suitable for project-level engineering.

### [Thread Management](./kernel-framework-lib/README.en.md#thread-management)

- [C Thread Pool](./kernel-framework-lib/README.en.md#c-thread-pool) - Lightweight thread-pool library built on pthread for managing thread creation and lifecycles, solving the overhead caused by frequent thread creation and destruction.

### [Driver Frameworks](./kernel-framework-lib/README.en.md#driver-frameworks)

- [initcall](./kernel-framework-lib/README.en.md#initcall) - Extracts the RT-Thread initialization framework so initialization functions get registered right at link time.
- [platform_dev](./kernel-framework-lib/README.en.md#platform_dev) - Simplified driver framework modeled on Linux. Its design does not use dynamic memory allocation, making it suitable for chips with limited resources.
- [c-periphery](./kernel-framework-lib/README.en.md#c-periphery) - Linux-based hardware peripheral abstraction-layer template.

### [Module Frameworks](./kernel-framework-lib/README.en.md#module-frameworks)

- [RIL](./kernel-framework-lib/README.en.md#ril) - Wireless communication module (GSM/GPRS/CatM1/NB-Iot) management software developed specifically for embedded platforms.

### [State Machines](./kernel-framework-lib/README.en.md#state-machines)

- [EFSMC](./kernel-framework-lib/README.en.md#efsmc) - An event-driven finite state machine that avoids naming conflicts through careful design. It is simple, convenient, and standardized to use.
- [signals_slots](./kernel-framework-lib/README.en.md#signals_slots) - A lightweight signal-and-slot framework that simplifies event-driven programming.
- [UML State Machine in C](./kernel-framework-lib/README.en.md#uml-state-machine-in-c) - Multi-platform, lightweight state-machine framework supporting finite state machines and hierarchical state machines, with logging functionality.
- [TinyFSM](./kernel-framework-lib/README.en.md#tinyfsm) - Modern C++ finite state machine framework, contained in a single header file with no dependencies.

### [Dynamic Loading](./kernel-framework-lib/README.en.md#dynamic-loading)

- [dynamic_loader](./kernel-framework-lib/README.en.md#dynamic_loader) - Dynamic-loading function library trimmed from the libdl source code of RT-Thread. It is not coupled to the original OS and can be used on bare metal.

---

## [Exception Snapshot and Testing Libraries](./exception-test-lib/README.en.md)

### [Coredump](./exception-test-lib/README.en.md#coredump)

- [CmBacktrace](./exception-test-lib/README.en.md#cmbacktrace) - A renowned error-tracing library for ARM Cortex-M series MCUs; pretty much any project that's even a little complex adds this library.
- [RTEdbg](./exception-test-lib/README.en.md#rtedbg) - A real-time firmware analysis, testing, and debugging toolkit that can trace and analyze a program without interrupting execution.

### [Exception Handling](./exception-test-lib/README.en.md#exception-handling)

- [try](./exception-test-lib/README.en.md#try) - C-style implementation of try-catch exception handling.
- [CException](./exception-test-lib/README.en.md#cexception) - Simple exception handling for C, faster than the standard library and portable to any platform supporting setjmp/longjmp.
- [MLA](./exception-test-lib/README.en.md#mla) - Small, easy-to-use memory leak analysis library that records allocation counts.

### [Testing](./exception-test-lib/README.en.md#testing)

- [MinUnit](./exception-test-lib/README.en.md#minunit) - Minimalist unit testing framework in a single header file, with no memory allocation.
- [CuTest](./exception-test-lib/README.en.md#cutest) - Unit testing framework that uses dynamic memory allocation.
- [cmockery](./exception-test-lib/README.en.md#cmockery) - Lightweight C unit testing framework based on the standard C library, with support for function stubbing and preset return values.
- [EEMBC](./exception-test-lib/README.en.md#eembc) - Provides many testing libraries for the embedded field, mainly for chip performance testing; an industry standard suitable for enterprise-level project deployment.
- [Unity](./exception-test-lib/README.en.md#unity) - Unit testing framework written in C and focused on embedded toolchains.
- [greatest](./exception-test-lib/README.en.md#greatest) - A compact C testing system that uses instrumentation/coverage testing, and can run with other programs.
- [Catch2](./exception-test-lib/README.en.md#catch2) - A popular C++ unit testing framework, designed to be lightweight, easy to use, and dependency-free.
- [FFF](./exception-test-lib/README.en.md#fff) - Testing framework for creating fake C functions, taking over the original functions to customize test implementations and capture test results.

---

## [Algorithms and AI Libraries](./algo-ai-lib/README.en.md)

### [Arithmetic](./algo-ai-lib/README.en.md#arithmetic)

- [LibBF](./algo-ai-lib/README.en.md#libbf) - High-precision floating-point arithmetic library that provides values with greater precision than standard floating-point types such as *float* and *double*, with flexible control over precision and rounding modes.

### [Fundamental Algorithms](./algo-ai-lib/README.en.md#fundamental-algorithms)

- [FXT](./algo-ai-lib/README.en.md#fxt) - A collection of C++ algorithms focused on bit manipulation, combinatorics, fast transforms, and more.
- [xxHash](./algo-ai-lib/README.en.md#xxhash) - An extremely fast non-cryptographic hash algorithm that works under RAM and speed constraints and suits more demanding use cases.
- [Terathon Math Library](./algo-ai-lib/README.en.md#terathon-math-library) - A C++ mathematics library containing classes for vectors, matrices, quaternions, and projective geometric algebra elements. It can be used in graphics, AI, games, and related fields.

### [AI Frameworks](./algo-ai-lib/README.en.md#ai-frameworks)

- [TinyMaix](./algo-ai-lib/README.en.md#tinymaix) - AI neural-network inference framework designed for resource-constrained microcontrollers.
- [tinymnist](./algo-ai-lib/README.en.md#tinymnist) - A two-layer miniature neural network implemented in C, suitable for learning and basic embedded applications.
- [Genann](./algo-ai-lib/README.en.md#genann) - A minimal, thoroughly tested neural-network library for training and using feedforward artificial neural networks (ANNs) in C.
- [uTensor](./algo-ai-lib/README.en.md#utensor) - An extremely lightweight machine-learning inference framework built on TensorFlow that imports trained models as C++ files.
- [NNoM](./algo-ai-lib/README.en.md#nnom) - Framework for running neural networks on MCUs. It is similar to TinyMaix but offers more features.
- [Paddle Lite](./algo-ai-lib/README.en.md#paddle-lite) - High-performance, lightweight, flexible, and extensible deep-learning inference framework targeting mobile, embedded, edge, and other hardware platforms.
- [TVM](./algo-ai-lib/README.en.md#tvm) - Built-in deep-learning compiler for CPU, GPU, ARM, and many other hardware architectures, offering a one-stop service.
- [ncnn](./algo-ai-lib/README.en.md#ncnn) - A high-performance neural-network forward-computation framework highly optimized for mobile platforms. It supports most common CNN networks and can be deployed on some embedded chips.
- [MNN](./algo-ai-lib/README.en.md#mnn) - Lightweight deep neural-network engine that supports deep-learning inference and training on embedded devices with POSIX interfaces.
- [TensorFlow Lite](./algo-ai-lib/README.en.md#tensorflow-lite) - A well-known machine-learning library for deploying models to mobile devices, microcontrollers, and other edge devices for on-device machine learning.
- [Mediapipe](./algo-ai-lib/README.en.md#mediapipe) - Google's open-source cross-platform machine-learning framework. It provides tools that can be deployed to mobile, web, PC, and IoT devices, including models for object detection, image classification, face recognition, gesture recognition, text classification, language detection, and audio classification.
- [Edge Impulse](./algo-ai-lib/README.en.md#edge-impulse) - A popular embedded machine-learning development platform for data processing and analysis, model training, and model deployment.
- [YMCV](./algo-ai-lib/README.en.md#ymcv) - Miniature computer-vision library written purely in C, with no dependencies, cross-platform support, and easy feature trimming.
- [NeuralNetwork](./algo-ai-lib/README.en.md#neuralnetwork) - Neural-network library for MCUs that runs RNN, GRU, and LSTM architectures with very few resources and supports bare metal and some operating systems.

### [AI Models and Algorithms](./algo-ai-lib/README.en.md#ai-models-and-algorithms)

- [Knn](./algo-ai-lib/README.en.md#knn) - A KNN algorithm written in C with no optimizations and a bundled training set, good for learning purposes.
- [NanoDet-Plus](./algo-ai-lib/README.en.md#nanodet-plus) - Super-fast, high-precision, lightweight anchor-free object-detection model implemented on a mobile AI framework.
- [pico](./algo-ai-lib/README.en.md#pico) - Lightweight face-recognition algorithm based on pixel-intensity comparisons for object detection, suitable for single-purpose, low-traffic scenarios.

---

## [System and Thread Library](./sys-thread-lib/README.en.md)

### [Time-Slice Scheduling Systems](./sys-thread-lib/README.en.md#time-slice-scheduling-systems)

- [ztask](./sys-thread-lib/README.en.md#ztask) - The most basic time-slice scheduler, with only five APIs; the kind of framework you could write on the fly.
- [ETP](./sys-thread-lib/README.en.md#etp) - Time-slice polling framework intended to decouple tasks with different time slices in the main polling loop; it is the most basic polling framework.
- [cotTask](./sys-thread-lib/README.en.md#cottask) - Polling framework built on time slices that handles initialization, startup, and task-scheduling management, with the ability to set task priorities.
- [CodeBrick](./sys-thread-lib/README.en.md#codebrick) - Time-slice polling framework that includes many practical modules, has no driver layer, and is simple and easy to use. It fits modern project development philosophy and is a bare-metal framework I really like.
- [vkern](./sys-thread-lib/README.en.md#vkern) - Task scheduling kernel written by imitating the RTOS architecture; its principle is still to use timers to create a foreground-background system.
- [cola_os](./sys-thread-lib/README.en.md#cola_os) - Foreground-background system suitable for bare metal that has power-consumption requirements, limited CPU performance, and somewhat complex functionality.
- [JxOS](./sys-thread-lib/README.en.md#jxos) - Foreground-background system with no complex registration or function-pointer structures, providing system kernel functions: tasks, events, messages, bulletin boards, mailboxes, pipes, registration, memory allocation, and more.
- [EventOS](./sys-thread-lib/README.en.md#eventos) - Event-driven embedded system that provides kernel functions and more.
- [BabyOS](./sys-thread-lib/README.en.md#babyos) - Registration-service framework for bare-metal MCU projects. It manages functional modules and peripheral drivers, has very clear code layering and standards, RTT-like "MenuConfig" terminal configuration, and PC simulation.

### [Quasi-Real-Time Systems](./sys-thread-lib/README.en.md#quasi-real-time-systems)

- [cotOs](./sys-thread-lib/README.en.md#cotos) - Simple query-based cooperative multitasking system that does not require timers for task switching; it creates tasks just like an RTOS does, but provides no other functions. I really like it, and it feels absolutely cool.
- [BasicOS](./sys-thread-lib/README.en.md#basicos) - An extremely simple cooperative system in which all tasks share one task stack, including simple kernel functional components and more.
- [TaskScheduler](./sys-thread-lib/README.en.md#taskscheduler) - Cooperative multitasking framework with preemptive programming, but without concerns about concurrent-processing safety. It supports various configurations of task execution parameters.
- [QuarkTS](./sys-thread-lib/README.en.md#quarkts) - Event-driven multitasking scheduling system that avoids concurrency pitfalls (resource sharing, race conditions, deadlocks, and so on) and provides complete kernel functions, complies with multiple industry standards, and is suitable for basic enterprise projects.
- [VSF](./sys-thread-lib/README.en.md#vsf) - An event-driven preemptive multitasking framework that includes a kernel and commonly used components, suitable for enterprise-level projects.

### [RTOS](./sys-thread-lib/README.en.md#rtos)

- [KLite](./sys-thread-lib/README.en.md#klite) - A very concise and easy-to-use RTOS with the most basic practical kernel functions. It is suitable for simple RTOS projects that need rapid deployment.
- [FreeRTOS](./sys-thread-lib/README.en.md#freertos) - The real-time system of choice for many vendors, with comprehensive online resources; its strengths are stability and a large developer community.
- [uC/OS](./sys-thread-lib/README.en.md#ucos) - Relatively popular OS in the early days. Its features are similar to FreeRTOS, but it has somewhat stronger functionality.
- [RT-Thread](./sys-thread-lib/README.en.md#rt-thread) - A shining star among domestic products, an excellent and practical RTOS with multiple components and extra functions. Its detailed documentation makes it very suitable for an OS project starting from scratch.
- [RTX](./sys-thread-lib/README.en.md#rtx) - ARM's RTOS, with strong compatibility with Keil.
- [NuttX](./sys-thread-lib/README.en.md#nuttx) - Operating system emphasizing standard compatibility and compact packaging that follows the POSIX standard and ANSI standards.
- [embOS](./sys-thread-lib/README.en.md#embos) - SEGGER's RTOS, free for non-commercial use.
- [Azure RTOS](./sys-thread-lib/README.en.md#azure-rtos) - Microsoft's RTOS, with a rich set of components.
- [Zephyr](./sys-thread-lib/README.en.md#zephyr) - A modern RTOS maintained by the Linux Foundation and currently the most popular embedded system, incorporating many of Linux's development ideas.
- [At-RTOS](./sys-thread-lib/README.en.md#at-rtos) - A user-friendly real-time operating system for embedded controllers, providing only basic kernel functions.
- [Embox](./sys-thread-lib/README.en.md#embox) - Multitasking operating system characterized by supporting Linux open-source components without using Linux itself. This open-source system aims to make Linux software usable everywhere.
- [YiYiYa OS](./sys-thread-lib/README.en.md#yiyiya-os) - Full-featured OS with an architecture designed in layers from top to bottom. It can almost be regarded as a simplified Android system, suitable for phone-like products.
- [LK](./sys-thread-lib/README.en.md#lk) - Short for Little Kernel, a tiny embedded system whose BootLoader is particularly well known and used in native Android systems.
- [SKRTOS_sparrow](./sys-thread-lib/README.en.md#skrtos_sparrow) - Ultra-small system of only a few hundred lines that implements basic scheduling and IPC mechanisms; some call it a children's version of FreeRTOS.
- [CosyOS](./sys-thread-lib/README.en.md#cosyos) - Operating system with zero interrupt latency that can maintain real-time performance without globally disabling interrupts, including many innovative and practical kernel functions.
- [scmRTOS](./sys-thread-lib/README.en.md#scmrtos) - Lightweight RTOS written in C++, providing only the most basic kernel functions such as scheduling and messages.
- [MuditaOS](./sys-thread-lib/README.en.md#muditaos) - Mobile operating system built on FreeRTOS, optimized specifically for E-Ink displays.
- [egos-2000](./sys-thread-lib/README.en.md#egos-2000) - A minimalist OS implemented in just 2000 lines of code, covering core functions such as thread control, memory management, a file system, and bus IO, with detailed tutorials aimed at helping students understand how systems work.
- [seL4](./sys-thread-lib/README.en.md#sel4) - System kernel built for high-security, high-reliability domains, providing fine-grained access control, virtualization, and fast IPC.
- [AkiraOS](./sys-thread-lib/README.en.md#akiraos) - Embedded platform built on Zephyr with modularity and security at its core, supporting C, Rust, or Python. It provides a WebAssembly (WASM) runtime and container technology, giving MCUs a phone-style app ecosystem.

### [IoT-RTOS](./sys-thread-lib/README.en.md#iot-rtos)

- [Contiki-NG](./sys-thread-lib/README.en.md#contiki-ng) - A multitasking IoT operating system maintained by the authors of uIP and LwIP. It focuses on reliable, secure low-power communication and standard Internet protocols.
- [Mbed OS](./sys-thread-lib/README.en.md#mbed-os) - Easy-to-use IoT operating system from Arm.
- [Huawei LiteOS](./sys-thread-lib/README.en.md#huawei-liteos) - Lightweight IoT operating system from Huawei for the IoT domain.
- [Xiaomi Vela](./sys-thread-lib/README.en.md#xiaomi-vela) - IoT operating system from Xiaomi, built on the NuttX kernel at its foundation.
- [AliOS Things](./sys-thread-lib/README.en.md#alios-things) - Highly scalable IoT operating system from Alibaba for the IoT domain.
- [TencentOS Tiny](./sys-thread-lib/README.en.md#tencentos-tiny) - A real-time operating system developed by Tencent for the IoT domain.
- [OneOS](./sys-thread-lib/README.en.md#oneos) - Lightweight operating system introduced by China Mobile for the IoT domain, featuring configurability, cross-platform support, low power consumption, and high security. It supports mainstream chip architectures such as ARM Cortex-M/A, MIPS, and RISC-V; is compatible with standard interfaces such as POSIX and CMSIS; and supports JavaScript and MicroPython development.
- [LuatOS](./sys-thread-lib/README.en.md#luatos) - A Lua script runtime framework for embedded systems, with the functional scope of an operating system.
- [Lua-RTOS-ESP32](./sys-thread-lib/README.en.md#lua-rtos-esp32) - A real-time operating system supporting a Lua interpreter, providing all Lua-required resources, basic modules, and middleware, and portable to other 32-bit platforms.
- [Apache Mynewt OS](./sys-thread-lib/README.en.md#apache-mynewt-os) - Apache OS designed for low-power wireless devices, with built-in Bluetooth and IEEE protocol stacks, ready to use out of the box.
- [Mongoose OS](./sys-thread-lib/README.en.md#mongoose-os) - IoT firmware development framework supporting C/JavaScript development, with good support for remote management and upgrades. The open-source edition has limited functionality.
- [MicroPythonOS](./sys-thread-lib/README.en.md#micropythonos) - Lightweight, multifunctional operating system built with MicroPython, designed for microcontrollers such as ESP32 and desktop systems. It provides a modern Android-like touch interface, an app store, OTA, and more.
- [RIOT](./sys-thread-lib/README.en.md#riot) - Security-focused IoT system supporting 8/16/32-bit MCUs. Its design principles are low power consumption, low resource usage, and modularity, and it also provides a wide range of peripheral drivers and a full network protocol stack.

### [ROS](./sys-thread-lib/README.en.md#ros)

- [ROS](./sys-thread-lib/README.en.md#ros-1) - A well-known open-source robot operating system in the industry that implements a complete set of software libraries and tools.
- [AimRT](./sys-thread-lib/README.en.md#aimrt) - A runtime development framework built with Modern C++ for modern robotics. It provides comprehensive plugin development interfaces, is highly extensible, and compatible with other ROS ecosystems.
- [Link-U OS](./sys-thread-lib/README.en.md#link-u-os) - Embodied intelligence operating system built by AgiBot, designed for modern robots, with simulation verification, motion-control training, and more.

### [Unix](./sys-thread-lib/README.en.md#unix)

- [NetBSD/evbarm](./sys-thread-lib/README.en.md#netbsdevbarm) - A not-so-famous minimalist Unix system that is nonetheless fast, secure, stable, and highly portable, with clean code and tidy design.

---

## [Module Collection Packages](./module-pack/README.en.md)

- [ToolKit](./module-pack/README.en.md#toolkit) - A small embedded toolkit providing a circular queue, software timer, and event set, with very clear documentation.
- [lwUTIL](./module-pack/README.en.md#lwutil) - Practical toolkit containing value operations, endian storage, bit operations, ASCII conversion, and more.
- [sc](./module-pack/README.en.md#sc) - A standalone, high-performance toolkit with a small memory footprint, mainly providing data-structure functionality.
- [cotUtils](./module-pack/README.en.md#cotutils) - General C extension library, including multiple containers (queues, stacks, doubly-linked lists, dynamic arrays), serializable/deserializable structures, the PP library (multifunction macros), and more.
- [mr-library](./module-pack/README.en.md#mr-library) - Lightweight embedded framework providing standardized driver interfaces and simple kernel-function components; a top choice for ordinary vendor-level projects.
- [Zorb Framework](./module-pack/README.en.md#zorb-framework) - A lightweight embedded framework with basic kernel functions, all independently integrated for convenient trimming.
- [Gear-Lib](./module-pack/README.en.md#gear-lib) - A set of general C foundational libraries implemented entirely in POSIX C for cross-platform compatibility with Linux, Windows, Android, and iOS, including data structures, async operations, I/O, state machines, and dynamic loading.
- [c-algorithms](./module-pack/README.en.md#c-algorithms) - Provides a collection of common algorithms and data structures to make up for missing standard-library facilities, and compiles much smaller than the C standard library.
- [klib](./module-pack/README.en.md#klib) - An independent, lightweight C library offering a variety of foundational algorithms, data structures, parsers, and more.
- [AMetal](./module-pack/README.en.md#ametal) - A software package from ZLG that covers various types of peripherals and provides a unified abstraction-layer interface. The code is somewhat redundant, but its coverage of types is comprehensive.
- [eLab](./module-pack/README.en.md#elab) - Integrated development platform containing most packages needed for embedded systems, with particular emphasis on cross-platform development and PC simulation; it is especially suited to projects with standardized development processes.
- [TheAlgorithms](./module-pack/README.en.md#thealgorithms) - The open-source organization TheAlgorithms maintains a rich collection of foundational algorithms, data structures, machine-learning libraries, and versions in popular languages.
- [simpostOS](./module-pack/README.en.md#simpostos) - A design methodology and a collection of software components and services. It modularizes all functions and greatly improves reuse. Written in modern C++, it is not suitable for beginners.
- [PetiteDrv](./module-pack/README.en.md#petitedrv) - General SDK library based on layered abstraction to decouple functions without complex code; suitable for small-company, small-project development.
- [varch](./module-pack/README.en.md#varch) - An embedded C module library with commonly used algorithms, data structures (containers), parsers, a standalone C std library, and utilities. Each library can be used independently and is simple and efficient.
- [ctool](./module-pack/README.en.md#ctool) - Common tools usually absent from ordinary libraries, including variadic arguments, dates, and memory testing.
- [Generic_MCU_Software_Infrastructure](./module-pack/README.en.md#generic_mcu_software_infrastructure) - Provides the necessary software infrastructure, services, and macros for high-level abstract concepts and paradigms.
- [appkit](./module-pack/README.en.md#appkit) - C++ library for Linux application development, including common modules such as thread management, timers, file I/O, and serial communication.
- [GLib](./module-pack/README.en.md#glib) - The core GTK library, offering many functions including data structures, type conversion, string utilities, file operations, and main-loop abstraction.
- [Pigweed](./module-pack/README.en.md#pigweed) - A modular platform for embedded development that offers something like a vendor SDK package, but smooths out the differences between vendors and comes with a well-layered architecture already built in; it supports C++, Rust, and Python and suits enterprise-level projects.

---

## [Chip and Toolchain Adaptation Libraries](./chip-toolchain-lib/README.en.md)

### [51](./chip-toolchain-lib/README.en.md#51)

- [8051-ELL](./chip-toolchain-lib/README.en.md#8051-ell) - ELL (efficient low-layer) library that combines the programming concepts of HAL and LL libraries, primarily targeting the STC8 series.
- [ECBM](./chip-toolchain-lib/README.en.md#ecbm) - 51-chip peripheral function library; take whichever module you need.

### [AVR](./chip-toolchain-lib/README.en.md#avr)

### [ST](./chip-toolchain-lib/README.en.md#st)

- [STM32F4 Discovery](./chip-toolchain-lib/README.en.md#stm32f4-discovery) - A collection of driver libraries for STM32F4-series microcontrollers, including implementation tutorials and examples for multiple peripherals and interfaces.

### [ESP](./chip-toolchain-lib/README.en.md#esp)

- [LwESP](./chip-toolchain-lib/README.en.md#lwesp) - Professional AT parser library intended for communicating with ESP devices from other devices through AT commands.
- [ESPUI](./chip-toolchain-lib/README.en.md#espui) - A simple web user interface library for ESP32 and ESP8266 devices. It lets users create and manage device web interfaces easily without HTML, CSS, or JavaScript frontend-development knowledge.
- [FluidNC](./chip-toolchain-lib/README.en.md#fluidnc) - CNC firmware library optimized for ESP32 controllers.
- [Rabbit GRBL](./chip-toolchain-lib/README.en.md#rabbit-grbl) - CNC firmware library running on ESP32 processors, highly optimized to maintain stable, jitter-free control pulses up to 120 kHz.

### [SIMCom](./chip-toolchain-lib/README.en.md#simcom)

- [LwCELL](./chip-toolchain-lib/README.en.md#lwcell) - Professional AT parser library intended for communicating with SIMCom devices from other devices through AT commands.

### [MDK](./chip-toolchain-lib/README.en.md#mdk)

- [flash_blob](./chip-toolchain-lib/README.en.md#flash_blob) - Quickly generates generic flash drivers using MDK FLM files.

### [Driver](./chip-toolchain-lib/README.en.md#driver)

- [LibDriver](./chip-toolchain-lib/README.en.md#libdriver) - An open-source driver-development organization containing driver libraries for all common peripheral modules (140+).
- [no-OS](./chip-toolchain-lib/README.en.md#no-os) - Provides a general-purpose peripheral driver framework for embedded devices without an OS, plus project examples for many peripheral modules, making it easy to quickly set up and evaluate projects.

---

## [Engine (Simulation) Libraries](./engine-sim-lib/README.en.md)

### [SoftFP](./engine-sim-lib/README.en.md#softfp)

- [SoftFP](./engine-sim-lib/README.en.md#softfp-1) - Software floating-point implementation for systems without a hardware floating-point unit (FPU).

### [C++](./engine-sim-lib/README.en.md#c)

- [sds](./engine-sim-lib/README.en.md#sds) - A simple dynamic-string library that uses heap memory and imitates the C++ `string` type in C.
- [STR](./engine-sim-lib/README.en.md#str) - String-processing library with string splitting, trimming, searching, and error-checking functions.
- [etl](./engine-sim-lib/README.en.md#etl) - C++ template library (STL) for embedded systems, designed to define fixed sizes for containers at compile time.
- [OpenMPTL](./engine-sim-lib/README.en.md#openmptl) - C++ template library for accessing registers and peripherals, similar to a hardware abstraction layer, with simulation support.
- [LW_OOPC](./engine-sim-lib/README.en.md#lw_oopc) - Object-oriented programming extension for embedded systems. It has been updated and optimized across multiple versions based on the original source and is simple to use.
- [PLOOC](./engine-sim-lib/README.en.md#plooc) - Provides object-oriented programming extensions in C, including private members, inheritance, overloading, and more.
- [vlib](./engine-sim-lib/README.en.md#vlib) - C-language template library providing functionality similar to C++ STL, including common containers and support for arbitrary data types.

### [Lua](./engine-sim-lib/README.en.md#lua)

- [MicroLua](./engine-sim-lib/README.en.md#microlua) - LUA development package for Raspberry Pi Pico. With porting changes, it should also work on other microcontroller devices.
- [eLua](./engine-sim-lib/README.en.md#elua) - Lua engine for embedded systems that lets Lua scripts run on embedded platforms.

### [Python](./engine-sim-lib/README.en.md#python)

- [PikaPython](./engine-sim-lib/README.en.md#pikapython) - An ultra-lightweight Python engine with zero dependencies and zero configuration that uses Python instead of C for development. It has extensive Chinese documentation and video materials.

### [Rust](./engine-sim-lib/README.en.md#rust)

- [Rust Embedded](./engine-sim-lib/README.en.md#rust-embedded) - Focuses on improving the end-to-end experience of using Rust in resource-constrained environments and on nontraditional platforms.
- [Ariel OS](./engine-sim-lib/README.en.md#ariel-os) - An IoT system that provides a Rust runtime, bringing together many other embedded Rust projects.

### [JavaScript](./engine-sim-lib/README.en.md#javascript)

- [mJS](./engine-sim-lib/README.en.md#mjs) - JavaScript engine specifically for microcontrollers, with a small footprint (RAM: 1k, ROM: 50k) and based on the ES6 standard.
- [MicroQuickJS](./engine-sim-lib/README.en.md#microquickjs) - The legendary Fabrice Bellard's JS engine library for embedded systems, using 10K RAM and 100K ROM and supporting something close to the ES5 standard.

### [Arduino](./engine-sim-lib/README.en.md#arduino)

- [ArduinoCore-API](./engine-sim-lib/README.en.md#arduinocore-api) - The hardware-independent layer of the Arduino core. Include the corresponding API files when using Arduino-related libraries.

### [Virtual Machines (Sandboxes)](./engine-sim-lib/README.en.md#virtual-machines-sandboxes)

- [EVM](./engine-sim-lib/README.en.md#evm) - An ultra-lightweight IoT virtual machine composed of a syntax-parsing frontend framework and a bytecode-execution backend. It runs on resource-constrained microcontrollers and supports running self-developed apps on this virtual-machine engine.
- [uvm32](./engine-sim-lib/README.en.md#uvm32) - A minimalist, dependency-free virtual-machine (RISC-V) sandbox designed for microcontrollers and other resource-constrained devices. It is a single C file with no dynamic memory allocation and an asynchronous architecture. It can replace script engines such as LUA and MicroPython.

### [Multimedia](./engine-sim-lib/README.en.md#multimedia)

- [FFmpeg](./engine-sim-lib/README.en.md#ffmpeg) - A highly renowned cross-platform audio/video processing framework that provides a suite of audio/video codec development tools.

### [Game Frameworks](./engine-sim-lib/README.en.md#game-frameworks)

- [Arduboy](./engine-sim-lib/README.en.md#arduboy) - Provides the programming interfaces required to make games, allowing players to create C/C++ games easily, run them on the platform, and share them through the community.
- [raylib](./engine-sim-lib/README.en.md#raylib) - Game library written entirely in C that provides simple video and game-programming capabilities.

---

## ✨ Additional Resources

### Library Classification Details

Open-source libraries are diverse. Similar functions may have different names in different contexts, while a single library may contain multiple subfunctions that could each form a separate category. This makes classification difficult.  
For this reason, the collection is divided into three types: single-purpose, integrated-purpose, and other.

- [Single-purpose](#single-purpose) - Open-source libraries for a single function or domain, organized as `domain-function`;
- [Integrated-purpose](#integrated-purpose) - Packages or frameworks integrating multiple functions, organized by `domain`;
- [Other](#other) - Libraries adapted only to specific chip types or engines;

### Other Related Open-Source Library Collections

- [zhengnianli/EmbedSummary: A curated collection of quality embedded resources](https://github.com/zhengnianli/EmbedSummary) (not updated for a long time)
- [nhivp/Awesome-Embedded: A curated list of awesome embedded programming.](https://github.com/nhivp/Awesome-Embedded)
- [Arm Keil | CMSIS Packs](https://www.keil.arm.com/packs/) (CMSIS-Pack distribution packages)
- [ESP Component Registry](https://components.espressif.com) (ESP32 component library)
- [Arduino Library List - Arduino Libraries](https://www.arduinolibraries.info) (other vendors' chips need a ported [Arduino core](./engine-sim-lib/README.en.md#arduinocore-api))
- [mim — MicroPython Package Manager & Directory](https://checkmim.com) (based on MicroPython)
- [fffaraz/awesome-cpp: A curated list of awesome C++ (or C) frameworks, libraries, resources, and shiny things. Inspired by awesome-... stuff.](https://github.com/fffaraz/awesome-cpp) (general-purpose C/C++, not optimized for embedded)
- [colibri / colibri · GitLab](https://gitlab.com/colibri-cern/colibri) (VHDL libraries for FPGAs)

---

## 🤝 Contributing

Contributions are welcome. See the [contribution guide](./CONTRIBUTING.md) for details.

<p align="right"><a href="#-contents">⬆TOP</a></p>

<!--lint enable awesome-list-item double-link-->
