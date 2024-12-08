# Kernel
## What is a Kernel?

The kernel is a computer program at the core of a computer's operating system and generally has complete control over everything in the system. The kernel is also responsible for preventing and mitigating conflicts between different processes. The kernel manages system resources, such as the CPU, memory, and devices, ensuring everything works together smoothly and efficiently. It handles tasks like running programs, accessing files, and connecting to devices like printers and keyboards.

![Kernel](https://github.com/user-attachments/assets/7e68c594-2163-4ced-9287-e94549e62089)

# System Calls
A system call is a mechanism used by programs to request services from the operating system (OS). In simpler terms, it is a way for a program to interact with the underlying system, such as accessing hardware resources or performing privileged operations.
A system call is initiated by the program executing a specific instruction, which triggers a switch to kernel mode, allowing the program to request a service from the OS. The OS then handles the request, performs the necessary operations, and returns the result back to the program.

## How does the system call work?
* Users need special resources.
* The program makes a system call request.
* The operating system sees the system call.
* The operating system performs the operations.
* The operating system gives control back to the program.

## Why are system calls needed?
* If a file system requires the creation or deletion of files. Reading and writing from files also require a system call.
* Creation and management of new processes.
* Network connections also require system calls. This includes sending and receiving packets.
* Access to hardware devices such as a printer, scanner, etc. requires a system call.

# User Mode vs. Kernel Mode
## User Mode
User mode is a restricted operating state in a computer where applications run with limited privileges to ensure system stability and security. Programs in user mode cannot access hardware or critical system resources directly. Instead, they must communicate with the operating system through system calls. This separation prevents applications from accidentally or maliciously disrupting the system.

Advantages:
* Stability: Prevents individual application crashes from affecting the entire system.
* Easier Debugging: Isolated memory space makes errors easier to identify.

Disadvantages:
* Performance Overhead: Communication with the kernel for resource access introduces delays.
* Limited Access: Restricted direct hardware interaction.

##Kernel Mode
Kernel mode is an unrestricted operating state where the operating system has full control over the hardware and system resources. It allows direct hardware access and performs critical tasks such as memory management, process scheduling, and hardware control. The CPU operates in kernel mode during these tasks to execute privileged instructions.

Advantages:
* Direct Hardware Access: Faster and more efficient system operations.
* Complete Control: Enables the OS to manage resources and processes seamlessly.

Disadvantages:
* Increased Risk: Bugs or errors can cause system-wide crashes.
* Complex Debugging: Shared memory makes it harder to isolate issues.


![User Mode and Kernel Mode](https://www.tutorialspoint.com/assets/questions/media/11194/User%20Mode%20vs%20Kernel%20Mode.PNG)

## User Mode vs. Kernel Mode
| **Criteria**              | **User Mode**                                                                 | **Kernel Mode**                                                             |
|---------------------------|------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| **Access to Resources**    | Indirect access via system calls.                                            | Direct and unrestricted access to all system resources.                    |
| **Interruptions**          | A single process failure does not affect the system.                         | A failure can crash the entire system.                                     |
| **Privileges**             | Applications have limited privileges.                                        | Full privileges for operating system tasks.                                |
| **Memory References**      | Can only reference user-allocated memory.                                    | Can reference all memory areas, including user and kernel spaces.          |
| **Virtual Address Space**  | Each process gets its own isolated address space.                            | All processes share a single address space.                                |
| **Restrictions**           | Cannot directly access hardware or kernel programs.                         | No restrictions; can access hardware and all system functions.             |
| **Mode Bit Value**         | 1 (indicates restricted mode).                                               | 0 (indicates privileged mode).                                             |
| **Functionality**          | Requires APIs to interact with system resources or execute instructions.     | Can execute instructions and directly control hardware.                    |
| **System Stability**       | Stable; failures are recoverable by restarting processes.                    | Unstable if an error occurs; may require a system reboot.                  |
| **Debugging Complexity**   | Easier due to isolated memory and limited privileges.                        | More complex because all memory is accessible and issues affect the system.|
| **Alternative Names**      | Unprivileged Mode, Restricted Mode, Slave Mode.                              | Privileged Mode, Master Mode, System Mode.                                 |
| **Use Case**               | Runs standard applications (e.g., web browsers, text editors).               | Executes core operating system functions (e.g., device drivers, schedulers).|


# Bootstraping/Boot Process
The boot process, often referred to as bootstrapping, is the sequence of steps the computer performs when powered on or restarted to load the operating system (OS) into the memory and prepare the system for use. It ensures the transition from hardware initialization to a fully operational system.

The bootstrapping process does not require any outside input to start. Any software can be loaded as required by the operating system rather than automatically loading all the software.

The bootstrapping process is performed as a chain i.e. at each stage, it is the responsibility of the simpler and smaller program to load and execute the much more complicated and larger program. This means that the computer system improves in increments by itself.

## Steps in the Boot Process
1. Power On and Initialization:
When the computer is powered on, the BIOS/UEFI (Basic Input/Output System or Unified Extensible Firmware Interface) initializes.
It performs the Power-On Self-Test (POST) to check hardware components like RAM, CPU, and storage devices.

2. Boot Loader Execution:
After POST, the BIOS/UEFI searches for a bootable device (e.g., hard disk, SSD, USB, network) based on the configured boot priority.
The Master Boot Record (MBR) or GUID Partition Table (GPT) is located, which contains the bootloader.

3. Loading the Bootloader:
The bootloader (e.g., GRUB for Linux, Bootmgr for Windows) is loaded into memory.
The bootloader's role is to load the kernel of the operating system.

4. Kernel Loading:
The operating system kernel is loaded into the main memory (RAM).
The kernel initializes essential system components, such as memory management, device drivers, and system processes.

5. System Initialization:
The kernel transfers control to the init system (e.g., init, systemd, or launchd), which starts user-level processes and services.
The operating system prepares the user environment, mounts file systems, and sets up necessary daemons and background services.

6. User Login:
Finally, the system displays a login prompt (CLI or GUI), enabling the user to interact with the operating system.

![Bootstrap Process](https://www.tutorialspoint.com/assets/questions/media/11714/Bootstrap%20Program.PNG)


# Operating Systems
## Batch Systems
Batch systems process jobs in groups (batches) without any user interaction during execution. The user submits jobs (programs and data) to a central place, and the system processes them sequentially. These systems are designed for repetitive, high-volume tasks where input and output requirements are predefined.

* Example:
> * Payroll Processing: Companies process employee salaries by running a batch of data at the end of a pay period.
> * Banking Transactions: Interest calculations for thousands of accounts are processed in a batch overnight.

* Key Point:
> * There is no user involvement once jobs are submitted.
> * It is efficient for tasks that don’t require real-time processing, such as large-scale data entry, reporting, or file conversions.

* Advantages:
> * Efficient handling of large volumes of repetitive tasks.
> * Can run jobs without needing user intervention, saving time.

* Disadvantages:
> * Slow turnaround as jobs must wait for their turn in the queue.
> * Debugging errors is harder because there’s no interaction during execution.

## Time-Sharing Systems
Time-sharing systems allow multiple users to share the computing resources simultaneously. The operating system switches between tasks so quickly that each user feels like they have exclusive access to the system. These systems are designed for interactive use, enabling real-time communication between users and the system.

* Example:
> * Servers hosting multiple users on a shared platform, such as a university mainframe where students run programs.
> * Online booking systems where multiple users make reservations simultaneously.

* Key Point:
> * Efficiently allocates CPU time to multiple users by quickly switching between processes.
> * Users get an interactive experience, ideal for multitasking environments.

* Advantages:
> * Enables multiple users to work on the system concurrently.
> * Improves resource utilization by allocating unused resources dynamically.

* Disadvantages:
> * Can be slower if too many users demand resources at the same time.
> * Security risks if resource sharing is not properly managed.

## Real-Time Operating Systems (RTOS)
Real-time operating systems are designed to process tasks within a strict time limit, making them essential for applications where timing is critical. These systems prioritize tasks to meet deadlines consistently, ensuring reliability.

* Example:
> * Airbag systems in vehicles that must deploy instantly during a collision.
> * Medical devices like pacemakers or heart monitors that require real-time data processing.

* Key Point:
> * Delivers predictable responses for time-sensitive tasks.
> * Used in environments where delays could lead to failures or harm.

* Advantages:
> * Highly reliable with consistent performance under time constraints.
> * Ensures real-time execution for critical applications.

* Disadvantages:
> * Limited multitasking capabilities due to prioritization.
> * Expensive to develop and maintain due to the need for precision.

## Distributed Operating Systems
Distributed operating systems manage a group of independent computers connected by a network, making them appear as a single system to users. Tasks are distributed among multiple machines to maximize efficiency and resource utilization.

* Example:
> * Cloud storage services like Google Drive or Dropbox.
> * Distributed databases like Apache Cassandra or Hadoop.

* Key Point:
> * Enables resource sharing and parallel task execution across multiple systems.
> * Designed for scalability and fault tolerance in networked environments.

* Advantages:
> * Increases reliability as tasks are distributed; if one machine fails, others take over.
> * Improves performance by leveraging the power of multiple systems.

* Disadvantages:
> * Complex to design and maintain due to synchronization and communication between systems.
> * Network dependency can lead to bottlenecks if connectivity is disrupted.

## Embedded Systems
Embedded systems are specialized operating systems designed to perform specific tasks within a device. These systems are optimized for limited hardware resources and are typically built into devices for seamless operation.

* Example:
> * Washing machines that use embedded systems for controlling wash cycles.
> * ATMs that use an OS for transaction processing and hardware control.

* Key Point:
> * Tailored for specific hardware and functionality.
> * Operates autonomously, often with minimal user intervention.

* Advantages:
> * Highly efficient and optimized for the device it controls.
> * Reliable for single-purpose tasks with minimal errors.

* Disadvantages:
> * Difficult to update or reprogram once deployed.
> * Limited flexibility as they are designed for specific tasks.