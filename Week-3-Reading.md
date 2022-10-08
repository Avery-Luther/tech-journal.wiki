Memory Management
* Partitioning is splitting up memory into slices called partitions. The operating system can use these to facilitate multitasking.
* Fixed partitioning is when the physical memory is divided into either equal or variable-sized partitions.
* Variable partitioning solved the problem of programs using multiple partitions across memory to operate. Instead, the partitions change size to fit the program itself.
* Virtual memory is when you run out of RAM and the operating system overflows it into a file on disk.
* Paging is when an operating system splits up a program into equal-sized pages with correspondingly equal page frames in memory.
* When there is a fault in the paging process, the operating system will find the location of the data in storage, get an empty page in RAM for the data, load that data into the page frame, Update the page table, and return the control to the program.
* Requirements for memory management are relocation, protection, sharing, contiguous organization, and non-contiguous organization.
* ??? Memory segmentation is when the memory is split up into segments for added security. 

Process management
* A process is an executing program.
* The operating system does the following things with processes: It creates and deletes user and system processes, suspension, and resumption, and it provides mechanisms for both process synchronization and deadlock handling.
* There are 5 process states that one process might be in at any given time, those being, execution, waiting, suspended, and ready.
* The following information is stored in the process control block: process state, process number, program counter, CPU register, memory management info, I/O status info, Processor scheduling info, and a list of open files
* A thread is a scheduled part of a single program.
* Using threads can make a program more efficient
* Process scheduling is extremely important and is used to maximize efficiency and performance

### Chapter 6
* There are basic types of memory: RAM and ROM
* Ram stands for random access memory and read-only memory 
* RAM has two types: Dynamic and static
* DRAM is slower and is what we find on DIMMs
* SRAM is what cache is made out of and is a lot faster
* Some of the modules that are still somewhat relevant today are synchronous DRAM, double data rate (DDR) ram, DDR2, DDR3, and DDR4. 
* Although most DIMMs look alike, they are all very different from each other.
* Some features that are on modern DIMMs are parity, error correcting code (ECC), and registered DIMMs.
* Parity is when the computer adds a 9th bit and when the number of 1s in a byte is odd it changes to a one and when it is even it changes to a 0. This can help catch errors
* ECC is when the memory actively is correcting found errors before the data is sent back to the CPU. 
* Buffered memory waits for an extra cycle before it sends the data back to the CPU. this allows more time to correct errors.
* Virtual memory is used when the system runs out of physical RAM and starts using a paging file or swap space in disk space instead. This can allow for more programs to run but is a lot slower.
* On my desktop, I probably don’t have a huge swap file because I have a decent amount of ram. 
* On Windows, you can monitor ram usage over time and your ram speed in the task manager
* Flash memory is solid-state memory that is nonvolatile, meaning that when there is no power supplied it retains data. It is found in USB flash drives, SSDs, and smartphones
* I use flash storage every day. USB sticks, SSDs, and my phone all have flash memory.
