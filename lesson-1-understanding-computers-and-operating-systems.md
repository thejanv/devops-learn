# Lesson 1: Understanding How a Computer Works and Why an Operating System Exists

**Course:** DevOps Foundations\
**Module:** Operating Systems and Linux\
**Level:** Beginner-friendly, with technical depth

## Lesson overview infographic

Use this visual as a quick map of the lesson. The sections below explain each idea in more detail, including the technical internals and practical DevOps connections.

![Lesson 1 infographic: computers, hardware, operating systems, boot process and Linux kernel](a_clean_colorful_infographic_poster_study_guide.png)

## Learning objectives

By the end of this lesson, you should be able to:

-   Explain the basic functions of a computer.
-   Describe the roles of the CPU, RAM, storage and motherboard.
-   Explain what an operating system does and why applications need one.
-   Distinguish between an operating system, a kernel and a Linux
    distribution.
-   Describe the main stages of a typical Linux boot process.
-   Connect operating-system concepts to real DevOps and Kubernetes
    scenarios.

------------------------------------------------------------------------

## 1. What is a computer?

A computer is an electronic machine that receives data, processes it,
stores it and produces an output.

This is often described as the **Input--Process--Output (IPO) model**.

For example, when you enter `10 + 20` into a calculator:

1.  **Input:** You enter the numbers and operation.
2.  **Processing:** The computer performs the addition.
3.  **Output:** The screen displays `30`.

Several hardware components and software instructions work together to
make this happen.

## 2. The four fundamental hardware components

### 2.1 CPU --- Central Processing Unit

The CPU executes program instructions. It performs calculations,
compares values and controls instruction execution.

Think of it as the component that carries out the instructions.

Important CPU components include:

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  ALU (Arithmetic Logic Unit)         Performs arithmetic and logical
                                      operations.

  Control Unit                        Coordinates instruction execution.

  Registers                           Very small, very fast storage
                                      locations inside the CPU.

  Cache                               Keeps frequently needed data close
                                      to the CPU.

  Cores                               Independent instruction-execution
                                      units.
  -----------------------------------------------------------------------

#### What is a CPU core?

A CPU core can execute its own instruction stream. A processor with
multiple cores can execute work concurrently across those cores.

For example, an eight-core CPU has eight cores available to execute
work. This does **not** mean that only eight programs can run. The
operating system schedules many processes and threads across the
available CPU resources.

We will study processes, threads and CPU scheduling in a later lesson.

### 2.2 RAM --- Random Access Memory

RAM temporarily holds data and instructions that programs are actively
using.

Imagine opening a browser, VS Code, Docker and a Linux virtual machine.
Each application needs memory for its active code and data.

The operating system manages how memory is allocated and used.

Important distinction:

-   **RAM is volatile:** its contents are generally lost when power is
    removed.
-   **SSD storage is non-volatile:** its contents remain after shutdown.

#### Why does this matter in DevOps?

Imagine an application running inside a Kubernetes pod. The application
needs 500 MB of memory, but its container has a memory limit of 256 MiB.

The container may be terminated after exceeding that limit. Kubernetes
may report a reason such as `OOMKilled`.

This is directly connected to operating-system memory management.

### 2.3 Storage --- SSD or HDD

Storage keeps data even when the computer is switched off.

It may contain:

-   The operating system.
-   Applications and executable files.
-   System libraries.
-   Configuration files.
-   User documents.
-   Application data.

When an application starts, its executable code and required data are
read from storage and made available in memory. The CPU then executes
instructions using resources managed by the operating system.

The CPU generally does not execute an application directly from an SSD.
The required instructions and data are brought into memory.

### 2.4 Motherboard

The motherboard connects the CPU, RAM, storage and other hardware
components so that they can communicate.

It provides the physical and electrical connections between components.

------------------------------------------------------------------------

## 3. How do these components work together?

Consider opening Google Chrome:

1.  Chrome's application files are stored on the SSD.
2.  You request that Chrome open.
3.  The operating system loads the required executable code and data
    into memory.
4.  The operating system creates a process for Chrome.
5.  The CPU executes Chrome's instructions.
6.  Chrome requests additional resources as needed.
7.  The operating system manages access to CPU, RAM, storage and other
    devices.
8.  Chrome displays its interface.

The CPU does not independently decide which application should access
memory or how files should be opened. The operating system coordinates
these resources.

------------------------------------------------------------------------

## 4. What is an operating system?

An **Operating System (OS)** is system software that manages computer
hardware and provides services that applications use.

Examples include:

-   Microsoft Windows
-   macOS
-   Linux-based operating systems such as Ubuntu and Red Hat Enterprise
    Linux
-   Android

Without an operating system, applications would need to handle many
hardware operations themselves.

For example, each application would need to understand how to:

-   Communicate with a particular storage device.
-   Access RAM safely.
-   Use the network adapter.
-   Interact with input devices.
-   Display information on the screen.
-   Share CPU time with other applications.

That would make application development extremely complicated.

The operating system provides a common environment and controlled access
to hardware.

## 5. The operating system's major responsibilities

### 5.1 Process management

The OS manages running programs and their execution.

It is responsible for creating and managing processes, scheduling CPU
time, and handling process termination.

**DevOps example:** A Linux service unexpectedly stops. You investigate
its process, logs, exit status and resource usage.

### 5.2 Memory management

The OS manages memory allocation and protects processes from improperly
accessing one another's memory.

**DevOps example:** A container exceeds its memory limit and is
terminated.

### 5.3 File and storage management

The OS provides filesystems and manages access to files, directories and
storage devices.

**DevOps example:** A server runs out of disk space or inodes,
preventing an application from writing logs.

### 5.4 Device and network management

The OS coordinates hardware devices and provides networking
functionality.

**DevOps example:** A server cannot reach another service because of a
routing, interface, firewall or network configuration problem.

### 5.5 Security and access control

The OS provides mechanisms such as users, groups, permissions and other
security controls.

**DevOps example:** An application receives `Permission denied` when
trying to read a configuration file.

These are not merely theoretical responsibilities. They are everyday
infrastructure engineering concerns.

------------------------------------------------------------------------

## 6. How does the operating system sit between applications and hardware?

A useful mental model is to think in three broad layers.

### Layer 1: Applications

Examples:

-   Chrome
-   VS Code
-   Docker
-   PostgreSQL

Applications request services from the operating system.

### Layer 2: Operating system

The operating system includes the kernel, system libraries and system
services.

It manages resources and provides interfaces that applications can use.

### Layer 3: Hardware

Examples:

-   CPU
-   RAM
-   SSD
-   Network adapter
-   Other devices

The operating system coordinates controlled access to these resources.

### Example: Reading a file

Imagine a Python application wants to read a file.

1.  The Python application requests that the file be opened.
2.  The operating system handles the file operation.
3.  The kernel checks permissions and coordinates access to the
    filesystem and storage.
4.  The file data is made available to the application.

The application does not need to understand how the SSD physically
stores the data.

------------------------------------------------------------------------

## 7. What is the kernel?

The **kernel** is the central component of an operating system. It
manages fundamental system resources and provides controlled access to
hardware.

In Linux, the kernel is responsible for areas such as:

-   Process scheduling.
-   Memory management.
-   Device drivers.
-   Filesystem operations.
-   Networking.
-   System calls.
-   Security mechanisms.

### Kernel vs operating system

These terms are sometimes used interchangeably, but they do not mean
exactly the same thing.

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Kernel                              Core component that manages system
                                      resources and provides essential
                                      services.

  Operating system                    The complete software environment
                                      built around the kernel.

  Linux distribution                  A packaged Linux-based operating
                                      system containing the Linux kernel
                                      and supporting software.
  -----------------------------------------------------------------------

For example:

-   Ubuntu uses the Linux kernel.
-   Red Hat Enterprise Linux uses the Linux kernel.
-   Amazon Linux uses the Linux kernel.

They use the same kernel family but include different tools, libraries,
configurations and package-management systems.

**Important:** Linux technically refers to the kernel. Ubuntu, RHEL and
Debian are Linux distributions.

### Why does the kernel matter to DevOps?

Imagine deploying an application on Amazon EKS.

The application runs inside a container, which runs on a worker node.
That worker node has a Linux kernel.

The kernel provides important functionality that makes containers
possible, including:

-   **Namespaces:** mechanisms used to isolate views of system
    resources.
-   **cgroups:** mechanisms used to account for and limit resource
    usage.
-   Networking functionality.
-   Filesystem operations.

When troubleshooting Kubernetes workloads, you may be investigating
behaviour that ultimately depends on the Linux kernel.

We will explore this in detail when we study containers.

------------------------------------------------------------------------

## 8. What happens when you switch on a Linux computer?

The operating system does not immediately start running when you press
the power button. A startup sequence takes place.

### Typical Linux boot sequence

1.  **Power on:** The computer receives power and hardware begins
    initialising.
2.  **Firmware (UEFI):** Firmware performs initial hardware setup and
    identifies a bootable device.
3.  **Bootloader:** A bootloader such as GRUB loads the Linux kernel and
    an initial RAM filesystem (initramfs).
4.  **Kernel initialisation:** The kernel initialises memory management,
    drivers and other core subsystems.
5.  **First user-space process:** Linux starts the initial user-space
    process, commonly `systemd`, as PID 1.
6.  **System services:** `systemd` starts services required by the
    system.
7.  **Login environment:** The system provides a login prompt or
    graphical desktop.

This is a simplified sequence. Actual startup details vary by
distribution and hardware.

### Why is this important?

Imagine a Linux server does not start properly after a reboot.

A DevOps engineer needs to identify where the failure occurred:

-   Firmware or bootloader problem?
-   Kernel problem?
-   Filesystem issue?
-   `systemd` service failure?
-   Network configuration problem?

Understanding the boot sequence gives you a logical way to investigate.

------------------------------------------------------------------------

## 9. Practical lab: Inspect your computer

Use your MacBook Air M3 and open Terminal. Run these commands one at a
time.

### Command 1 --- Identify your operating system and kernel

``` bash
uname -a
```

This displays information about the kernel, system architecture and
operating system.

### Command 2 --- Identify your processor architecture

``` bash
uname -m
```

On an Apple Silicon Mac, you should normally see:

``` text
arm64
```

This identifies the architecture reported by the operating system.

### Command 3 --- View hardware information

``` bash
system_profiler SPHardwareDataType
```

This displays hardware information, including the chip and memory
details.

Note: The command `sysctl -n machdep.cpu.brand_string` is primarily
associated with Intel Macs and may not work on Apple Silicon.

### Command 4 --- Check physical memory

``` bash
sysctl hw.memsize
```

This displays physical memory in bytes.

### Command 5 --- Check storage usage

``` bash
df -h
```

This shows filesystem capacity, used space and available space.

### Command 6 --- View running processes

``` bash
top
```

Press `q` to exit.

### Lab tasks

Record the following:

  Item                                   Your observation
  -------------------------------------- ------------------
  Operating system                       
  Kernel information                     
  Processor architecture                 
  Physical memory                        
  Available storage                      
  Number of visible processes in `top`   

Do not worry if macOS output differs from Linux examples. macOS is based
on a different kernel (XNU), while our later Linux labs will use the
Linux kernel.

------------------------------------------------------------------------

## 10. Lesson summary

  -----------------------------------------------------------------------
  Concept                             What to remember
  ----------------------------------- -----------------------------------
  CPU                                 Executes instructions.

  RAM                                 Holds active data and instructions
                                      temporarily.

  SSD                                 Stores data persistently.

  Motherboard                         Connects hardware components.

  Operating system                    Manages resources and provides
                                      services to applications.

  Kernel                              Core of the operating system.

  Linux distribution                  Complete OS environment built
                                      around the Linux kernel.

  Bootloader                          Loads the kernel during startup.

  `systemd`                           Common Linux system and service
                                      manager.
  -----------------------------------------------------------------------

### The most important idea

**Applications do not independently manage all computer hardware. The
operating system provides controlled access to hardware and manages
shared resources.**

This foundation will help you understand processes, memory, containers
and Kubernetes.

------------------------------------------------------------------------

## 11. Knowledge check

Try answering these questions without looking back at the lesson. If you
are unsure, explain what you think.

### Multiple-choice questions

**1. What is the main responsibility of an operating system?**

-   A. To execute only user applications.
-   B. To manage hardware resources and provide services to
    applications.
-   C. To permanently store all computer data.
-   D. To replace the CPU.

**2. What is the difference between RAM and an SSD?**

-   A. They are essentially the same.
-   B. RAM is temporary working memory; SSD stores data persistently.
-   C. SSD executes instructions; RAM manages the operating system.
-   D. RAM stores files permanently.

**3. What is the Linux kernel?**

-   A. A graphical desktop environment.
-   B. A package manager.
-   C. The core component that manages system resources.
-   D. A programming language.

**4. Which component executes program instructions?**

-   A. CPU.
-   B. SSD.
-   C. Motherboard.
-   D. Monitor.

**5. What happens after the Linux kernel initialises during a typical
boot?**

-   A. The computer immediately switches off.
-   B. The initial user-space process starts, commonly `systemd`.
-   C. The SSD becomes the CPU.
-   D. The BIOS runs every application.

### Explain in your own words

Why do applications need an operating system instead of communicating
directly with hardware?

### Practical reflection

After running the commands in Section 9:

1.  What operating system and kernel does your Mac use?
2.  What processor architecture does it report?
3.  How much physical memory does it have?
4.  What did `df -h` show?
5.  What information did `top` provide?

------------------------------------------------------------------------

## 12. What comes next?

**Lesson 2: Kernel Space vs User Space and System Calls**

We will explore:

-   What user space and kernel space mean.
-   Why operating systems separate them.
-   What happens when an application requests a service from the kernel.
-   What system calls are.
-   How applications interact with files, processes and memory.
-   How Linux protects the kernel from ordinary applications.

The aim is to understand not just how to use Linux commands, but what
happens underneath them.
