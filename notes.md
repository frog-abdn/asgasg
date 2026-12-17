# Week 6 - Memory 
## Memory Management
 - Main Memory: Primary block of memory to store data and programs (RAM)
 - Secondary Memory: Non-Volatile memory used to store data long term
<!-- -->
 - Frame: Fixed Length, continuos block of main memory
 - Page: Fixed length, continuos block of virtual memory
 - Segment: Variable-Length block of data
<!-- -->
 - Physical Address: An actual location in memory
 - Logical Address: Reference to a memory location, independant of the current assignment - Physical Address = Base Address + Logical Address

## Memory Partitioning

### Fixed Partitioning
*only covered for sake of completeness*
Main memory is divided up into static partitions

**Problem:**
Internal Fragmentation: Process doesn't use all of memory allocated, so lots of wasted memory

### Dynamic Partitioning
Memory is dynamically allocated to the needs of each process

**Placement Algorithm**
 - Best-fit: Places new process in smallest chunk of memory possible
 - First-fit: Scans memory from beggining and assigns first suitable location
 - Next-fit: Finds suitable location from location of last placement

**Problem:**
External Fragmentation: Frequent allocation and deallocation results in lots of small unused gaps in memory

### Buddy System
Combines Fixed and Dynamic and fixes problems

Partitions must be 2^n

**Know buddy system example**

## Hardware and Control Structures
### Paging
The main memory is split up into *frames* with process chunks, *pages*
OS maintains a page table for each process which shows the frame location for each process
 - Pages can be split over multiple frames

 TBC!!!

# Week 7 - Uniprocessor Scheduling
## Processor Scheduling
 - Long Term: Determines when processes can be added to execution pool
 - Medium Term: Determines when processes can be added partially or fully to main memory
 - Short Term: Determines when processes can be executed
## Scheduling Criteria
kinda just yap
## Non-Priority Scheduling
### First Come First Served
Strict FIFO (First in First Out), runs processes in order of arrival 
### Round Robin
Pre-Emptive, cycles between processes based on a clock/timer
## Prioirity Scheduling
### Shortest Process Next
Non pre-emptive, picks whichever process has the lowest predicted execution time
### Shortest Remaining Time
Pre-emptive version of SPN, if a new shorter process comes switch to it
**Disadvantage:** Risk of starvation
### Highest Response Ratio Next
Non pre-emptive, Uses a ratio to calculate what process to run next

**R = (w + s) ÷ s** 		**w** = Waited Time, **s** = Process length
