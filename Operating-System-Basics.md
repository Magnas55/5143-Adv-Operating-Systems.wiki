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
