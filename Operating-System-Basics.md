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
