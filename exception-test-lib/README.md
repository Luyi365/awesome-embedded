# 异常快照与测试库
<!-- i18n:language-selector:start -->
**中文** | [English](README.en.md)
<!-- i18n:language-selector:end -->

## Coredump

> Coredump又叫做核心转储，它是进程运行时在突然崩溃的那一刻的一个内存快照。操作系统在程序发生异常而异常在进程内部又没有被捕获的情况下，会把进程此刻内存、寄存器状态、运行堆栈等信息转储保存在一个文件里。

### CmBacktrace

[![GitHub Repo stars](https://img.shields.io/github/stars/armink/CmBacktrace)](https://github.com/armink/CmBacktrace/stargazers) | [![GitHub last commit](https://img.shields.io/github/last-commit/armink/CmBacktrace)](https://github.com/armink/CmBacktrace/commits) | [![GitHub License](https://img.shields.io/github/license/armink/CmBacktrace)]()

**链接**：[armink/CmBacktrace: Advanced fault backtrace library for ARM Cortex-M series MCU | ARM Cortex-M 系列 MCU 错误追踪库](https://github.com/armink/CmBacktrace)  
**特征**：赫赫有名的错误追踪库，针对 ARM Cortex-M 系列的 MCU，基本上稍复杂一点的项目都会加上这个功能库。  

#### 要点

- GCC似乎有原生支持类型的功能：[C，你的函数过程全被我看见了！](https://mp.weixin.qq.com/s/oaYbhBmfcg7IRUhZH2kgbQ)
- 对于难以复现的 bug，可将此库生产的 log 信息保存到 Flash 当中，然后再配合 addr2line 工具进行精确定位。
- 需要为该库生成的 log 信息分配一个独立的存储空间，该空间不能被其他程序使用，避免保存的 log 出现错误。

---

### RTEdbg

[![GitHub Repo stars](https://img.shields.io/github/stars/RTEdbg/RTEdbg)](https://github.com/RTEdbg/RTEdbg/stargazers) | [![GitHub last commit](https://img.shields.io/github/last-commit/RTEdbg/RTEdbg)](https://github.com/RTEdbg/RTEdbg/commits) | [![GitHub License](https://img.shields.io/github/license/RTEdbg/RTEdbg)]()

**链接**：[RTEdbg/RTEdbg: A fast and flexible data logging/tracing toolkit for software testing, debugging, and visualization. Features minimally intrusive C/C++ code instrumentation, a host-based decoding application, and demo code. It is essentially an fprintf() function that runs on the host instead of the embedded system.](https://github.com/RTEdbg/RTEdbg)  
**特征**：一个实时固件分析、测试和调试工具包，能在不中断执行的状态下对程序进行跟踪分析。  

#### 要点

- 使用介绍：[RTEdbg —— 嵌入式实时调试的"瑞士军刀"](https://mp.weixin.qq.com/s/vjWUT5w3NjIEdrKeofz6CQ)

---

## 异常捕捉

### try

[![GitHub Repo stars](https://img.shields.io/github/stars/Luyi365/try)](https://github.com/Luyi365/try/stargazers) | [![GitHub last commit](https://img.shields.io/github/last-commit/Luyi365/try)](https://github.com/Luyi365/try/commits) | [![GitHub License](https://img.shields.io/github/license/Luyi365/try)]()

**链接**：[Luyi365/try: C 语言方式实现的 try catch 异常捕获](https://github.com/Luyi365/try)  
**特征**：用 C 语言方式实现的 try catch 异常捕获。  

#### 要点

---

### CException

[![GitHub Repo stars](https://img.shields.io/github/stars/ThrowTheSwitch/CException)](https://github.com/ThrowTheSwitch/CException/stargazers) | [![GitHub last commit](https://img.shields.io/github/last-commit/ThrowTheSwitch/CException)](https://github.com/ThrowTheSwitch/CException/commits) | [![GitHub License](https://img.shields.io/github/license/ThrowTheSwitch/CException)]()

**链接**：[CException — Throw The Switch](https://www.throwtheswitch.org/cexception)  
**特征**：适用于 C 语言的简单异常处理，比标准库的更快，可以移植到任何支持 setjmp/longjmp 的平台上。  

#### 要点

---

### MLA

[![GitHub Repo stars](https://img.shields.io/github/stars/skullboyer/MLA)](https://github.com/skullboyer/MLA/stargazers) | [![GitHub last commit](https://img.shields.io/github/last-commit/skullboyer/MLA)](https://github.com/skullboyer/MLA/commits) | [![GitHub License](https://img.shields.io/github/license/skullboyer/MLA)]()

**链接**：[skullboyer/MLA](https://github.com/skullboyer/MLA)  
**特征**：通过记录内存分配计数，来进行内存泄漏分析的库，小巧易用。  

#### 要点

- 使用介绍：[【MLA】一种内存泄漏分析方法 - 壹点灵异 - 博客园](https://www.cnblogs.com/skullboyer/p/17982038)

---

## 测试

> 嵌入式领域详细测试介绍，包括代码测试和性能测试：[mollybuild/RISCV-Measurement: This is a repo for recording and reporting RISCV platform's test and measurement continuously.](https://github.com/mollybuild/RISCV-Measurement)

### MinUnit

[![GitHub Repo stars](https://img.shields.io/github/stars/siu/minunit)](https://github.com/siu/minunit/stargazers) | [![GitHub last commit](https://img.shields.io/github/last-commit/siu/minunit)](https://github.com/siu/minunit/commits) | [![GitHub License](https://img.shields.io/github/license/siu/minunit)]()

**链接**：[siu/minunit: Minimal unit testing framework for C](https://github.com/siu/minunit)  
**特征**：极简的单元测试框架，仅包含一个头文件，不使用内存分配。  

#### 要点

- 只适用于Linux和PC端；

---

### CuTest

[![License: CuTest](https://img.shields.io/badge/License-CuTest-blue.svg)]()

**链接**：[CuTest: The Cutest C Unit Testing Framework](https://cutest.sourceforge.net/)  
**特征**：单元测试框架，使用动态内存分配。  

#### 要点

---

### cmockery

[![GitHub Repo stars](https://img.shields.io/github/stars/google/cmockery)](https://github.com/google/cmockery/stargazers) | [![GitHub last commit](https://img.shields.io/github/last-commit/google/cmockery)](https://github.com/google/cmockery/commits) | [![GitHub License](https://img.shields.io/github/license/google/cmockery)]()

**链接**：[google/cmockery: A lightweight library to simplify and generalize the process of writing unit tests for C applications.](https://github.com/google/cmockery)  
**特征**：C 单元测试的轻量级框架，基于标准 C 库，支持函数打桩和返回值预设。  

#### 要点

- 该库已停止维护，可转向更活跃的 fork：[cmocka - unit testing framework for C](https://cmocka.org/)

---

### EEMBC

**链接**：[Embedded Microprocessor Benchmark Consortium](https://www.eembc.org/)  
**特征**：EEMBC 公司提供嵌入式领域众多测试库，主要测试芯片性能，属于业内标准，适合企业级项目部署。  

#### 要点

- 提供ULPMark、CoreMark、IoTMark等测试库，具体介绍查看：[Benchmark Product List - EEMBC - Embedded Microprocessor Benchmark Consortium](https://www.eembc.org/products/)；
- CoreMark使用介绍：[手把手教你在MCU移植CoreMark跑分源码](https://mp.weixin.qq.com/s/1ylgA9fGmyW_vdDNW3AVIQ)

---

### Unity

[![GitHub Repo stars](https://img.shields.io/github/stars/ThrowTheSwitch/Unity)](https://github.com/ThrowTheSwitch/Unity/stargazers) | [![GitHub last commit](https://img.shields.io/github/last-commit/ThrowTheSwitch/Unity)](https://github.com/ThrowTheSwitch/Unity/commits) | [![GitHub License](https://img.shields.io/github/license/ThrowTheSwitch/Unity)]()

**链接**：[Unity — Throw The Switch](https://www.throwtheswitch.org/unity)  
**特征**：C 语言构建的单元测试框架，专注于使用嵌入式工具链。  

#### 要点

- 参考：[ESP32 中的单元测试 - ESP32 - — ESP-IDF 编程指南 latest 文档](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32/api-guides/unit-tests.html)

---

### greatest

[![GitHub Repo stars](https://img.shields.io/github/stars/silentbicycle/greatest)](https://github.com/silentbicycle/greatest/stargazers) | [![GitHub last commit](https://img.shields.io/github/last-commit/silentbicycle/greatest)](https://github.com/silentbicycle/greatest/commits) | [![GitHub License](https://img.shields.io/github/license/silentbicycle/greatest)]()

**链接**：[silentbicycle/greatest: A C testing library in 1 file. No dependencies, no dynamic allocation. ISC licensed.](https://github.com/silentbicycle/greatest)  
**特征**：小巧的 C 语言测试系统，使用插桩/覆盖测试，可以与其他程序一起运行。  

#### 要点

- 使用介绍：[C Testing for Embedded Applications with greatest](https://spin.atomicobject.com/greatest-c-testing-embedded/)

---

### Catch2

[![GitHub Repo stars](https://img.shields.io/github/stars/catchorg/Catch2)](https://github.com/catchorg/Catch2/stargazers) | [![GitHub last commit](https://img.shields.io/github/last-commit/catchorg/Catch2)](https://github.com/catchorg/Catch2/commits) | [![GitHub License](https://img.shields.io/github/license/catchorg/Catch2)]()

**链接**：[catchorg/Catch2: A modern, C++-native, test framework for unit-tests, TDD and BDD - using C++14, C++17 and later (C++11 support is in v2.x branch, and C++03 on the Catch1.x branch)](https://github.com/catchorg/Catch2)  
**特征**：一个流行的 C++ 单元测试框架，它的设计目标是轻量、易用且无依赖。  

#### 要点

---

### FFF

[![GitHub Repo stars](https://img.shields.io/github/stars/meekrosoft/fff)](https://github.com/meekrosoft/fff/stargazers) | [![GitHub last commit](https://img.shields.io/github/last-commit/meekrosoft/fff)](https://github.com/meekrosoft/fff/commits) | [![GitHub License](https://img.shields.io/github/license/meekrosoft/fff)]()

**链接**：[meekrosoft/fff: A testing micro framework for creating function test doubles](https://github.com/meekrosoft/fff)  
**特征**：用于创建假 C 函数的测试框架，通过接管原函数来自定义测试实现和获取测试结果。  

#### 要点

- 使用介绍：[嵌入式轻量级 C 单测假函数库！让你的AI员工用起来](https://mp.weixin.qq.com/s/8Zvo_FRsNLJhzSP7RotuRA)

---
