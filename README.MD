# PUDA: Pico Unified Device Architecture

## Overview

This project aims to implement multicore and multi board parallelization for matrix operations. Users can publish a target matrix and run matrix multiplication across parallel devices and cores. Currently, the current implementation uses Multiply - Accumelate (MAC) operations, which forms the basis of matrix multiplication.

The project was divided by between us with the aim of isolating subsystems. Connor worked on the SPI interface to talk to an SD card reader. Aaditya worked on writing the multicore operations. Joseph worked on the master scheduler and inter-board communications prototols.

### File Structure
```c
├── CMakeLists.txt                  // cmake compiler, linker, and project definitions
├── CMakePresets.json               // cmake cli presets
├── pico.env                        // target environment variables
├── pico_sdk_import.cmake           // locate Pico SDK
└── src
    ├── common
    │   ├── bus_config.h            // pin configs and bus transfer constants
    │   ├── core1.c                 // utility functions to send and receive jobs across cores
    │   ├── core1.h                 // global func defs for core1
    │   ├── mac_block.h             // struct that holds multiply-accumulate blocks
    │   ├── nibble_bus.c            // nibble packing/unpacking for blocks and results
    │   ├── nibble_bus.h            // global func defs for nibble_bus
    │   ├── nibble_bus.pio          // PIO assembly for master-worker 4-bit bus comms
    │   └── worker_job.h            // struct that holds a job sent to worker picos
    ├── master
    │   ├── CMakeLists.txt          // master build config file
    │   ├── main.c                  // initializes SD/scheduler, runs matmul, verifies results
    │   ├── master_bus.c            // PIO/DMA logic to send and receive data from worker picos
    │   ├── master_bus.h            // global func defs for master_bus
    │   ├── scheduler.c             // coordinates sending jobs to workers as they become available
    │   ├── scheduler.h             // global func defs for scheduler
    │   ├── worker_comm.c           // wrapper for master_bus
    │   ├── worker_comm.h           // global func defs for worker_comm
    │   └── drivers
    │       ├── sd_card.c           // PIO SPI setup, SD init (CMD0-58), blocking block read/write
    │       ├── sd_card.h           // SD pinout, baud rates, block size, and public API
    │       └── sd_card.pio         // 2-instruction PIO SPI Mode 0 byte shifter
    └── worker
        ├── CMakeLists.txt          // worker build config file
        ├── compute.c               // splits MAC block across Core 0 and Core 1
        ├── compute.h               // global func defs for compute
        ├── mac_dsp.s               // ARM Cortex-M33 DSP assembly (SMLALD) MAC loop
        ├── main.c                  // receives jobs, computes dot product, sends result back
        ├── worker_bus.c            // PIO/DMA logic to communicate with the master pico
        └── worker_bus.h            // global func defs for worker_bus
```
## Setup

### Hardware Requirements

- 1 Master Raspberry Pi Pico 2
- 1–3 Worker Raspberry Pi Pico 2 boards (same as master)
- 1 MicroSD card module and SD card
- Jumper wires
- Regulated 3.3V power supply capable of powering all connected boards

### Hardware Connections

#### Power

Connect all Pico boards to a shared power supply:

- Pin `3V3` to 3.3V supply
- Pin `GND` to Common ground

#### SD Card

Connect the SD card module to the master Pico using GPIO pins 6–9:
- `GPIO6` → `SCK`
- `GPIO7` → `MOSI` / `DI`
- `GPIO8` → `MISO` / `DO`
- `GPIO9` → `CS`
The SD card is connected only to the master, which handles reading input matrices and writing computation results.

#### Master-Worker Communication

Each worker communicates with the master through six GPIO connections:

- Four data lines (4-bit parallel data bus)
- One clock signal
- One READY signal

Connect 1-3 worker Picos to the following pins (as defined in src/common/bus_config.h)
Note that the data wires consist of the base and the 3 PIN values above it, such that each worker pico takes up 6 consecutive pins on the master pico .
The same pins on each worker are used to communicate with the master

``` c
//master-side connectiosn
#define WORKER1_DATA_BASE 10
#define WORKER1_CLOCK 14
#define WORKER1_READY 15

#define WORKER2_DATA_BASE 16
#define WORKER2_CLOCK 20
#define WORKER2_READY 21

#define WORKER3_DATA_BASE 0
#define WORKER3_CLOCK 4
#define WORKER3_READY 5

//worker-side conenctions - same for all workers
#define WORKER_DATA_BASE 10
#define WORKER_CLOCK 14
#define WORKER_READY 15
```

### Software Dependencies

The following software is required to build and flash the project.

| Dependency | Version / Purpose |
|:---|:---|
| Raspberry Pi Pico SDK | 2.3.0 |
| CMake | Build system |
| Ninja | Build system generator |
| ARM GNU Toolchain | RP2350 compilation |
| picotool | 2.3.0, firmware flashing |
| picocom | Serial monitoring |

### Flashing

Use the following commands in the puda home directory to build and flash this project. Connect each pico to the laptop and use the correct picotool command depending on wehther it is a master or worker

``` c
// only need to run once, regardless of whether you are flashing to master / worker
cmake -S . -B build -G Ninja
cmake --build build


// Use the command to flash to either master or pico
picotool load -f build/src/master/master.uf2 //flashes master uf2 to the connected pico
picotool load -f build/src/worker/worker.uf2 //flashes worker uf2 to the connected pico 

//Allows you to monitor telem & output,
sudo picocom -b 115200 /dev/ttyACM0 //allows for viewing of the output by monitoring the terminal 
```

## Architecture

![PUDA architecture](assets/architecture.png)

The system consists of a controller board and multiple worker boards. 

The controller (master) board manages job distribution and creation, coordinates communication with the worker baords, and collects computation results. It divides matrix multiplications into mac operations. 

The worker boards recieve assigned blocks, perform the corresponding MAC operations with their dual cores, and return their results to the controller. Each worker uses its RP2350 processor to perform computations independently of the other boards.

The architecture is designed to support parallel execution across both processing cores and multiple boards. 

## Subsystem Implementations

### Multicore Operations
The multicore subsystem uses the RP2350's second core to parallelize MAC operations. Each worker contains the main logic in core 0, and implements a queue which transfers processing jobs and fuctions to the second core. The results are sent across a second queue.

Queue implementation:
- `core1_init()` creates a job queue and a result queue and launches Core 1.
- `core1_job_fn` is defines the struct for a queue context object to Core 1. A job takes one pointer to the `core1_job_fn` and returns a 64-bit result.
- `core1_submit(function, arg)` adds a function to the Core 1 job queue.
- `core1_collect(result, timeout_ms)` waits for a job to finish. It then writes its result to the provided pointer which is defiend before. 

Computation implementation(`compute_mac_block()` ):
1. The 64-pair block is divided into 2 halves inside the core.
2. The upper block is published to the Core 1 queue.
3. cores compute in paralell.
4. Core 0 collects Core 1's partial sum and adds it to its own. The total is sent back over the bus

### DSP Assembly
The multiply accumulate is written in ARM assembly (src/worker/mac_dsp.s) and called from C as:

``` c
int64_t mac_dsp(const int16_t *a, const int16_t *b, uint32_t count);
```

The arm code uses SMLALD, which is an instruction from M33's DSP core. One SMLALD multiplies two words of signed 16-bit values and adds both products to a resultant 64-bit sum. Each pass loops through two 16 bit values in paralell so it processes two MACs per pass:

``` asm
1:  ldr     r4, [r0], #4        
    ldr     r5, [r1], #4
	smlald  r3, r12, r4, r5
	subs    r2, #2
    bne     1b
```

- a, b and count are defined by the c function in r0, r1 and r2. The result is summed across r3 (low word) and r12 (high word) as its a 64 bit word and returned in r0 and r1. r4 and r5 are allocated to handle scratch operations, are restored as previous state since arm mandates it.
- SMLALD uses elements in pairs as it processes 2 registers at a time, therefore count must be even and non-zero. `mac_range()` implements a check and calls mac_c() which is a plain C loop as a fallback.
- `mac_dsp.s` is listed in `src/worker/CMakeLists.txt.`
- The assembly loop is 5 instructions per two elements in comparison, the C loop compiles to 11 instructions per element.

### Master-Worker Communications
Each worker Pico communicates with the master through a 4-bit data bus, a shared clock signal generated by the master, and a dedicated READY signal.
The use of this custom parallel interface was intended to provide a performance advantage over conventional communication protocols such as UART, I2C, and SPI. Rather than relying on serialized data transmission and the associated protocol overhead, the 4-bit bus transfers multiple bits simultaneously on each clock cycle. The master controls the clock directly, allowing transfers to operate at a predictable, configurable rate without additional handshaking or addressing overhead. Combined with PIO and DMA, data reception and transmission can be handled largely by dedicated hardware rather than requiring continuous CPU intervention. This reduces communication overhead and allows the processors to spend more time executing computational workloads.

1. Master sends a job to the worker:
   - The worker enters its idle state and asserts its READY signal to indicate that it is available to receive data.
   - The master polls for the READY signal and transmits the job data over the 4-bit data bus, sending one nibble per clock cycle.
   - The worker's PIO state machine receives the incoming nibbles.
   - DMA transfers the received data into the worker's memory.
   - Once the complete data block has been received, the worker deasserts READY and begins computation.
   - Worker returns the result
   - After completing its computation, the worker asserts READY again to indicate that its result is available.
2. The master detects READY and initiates a read transaction.
   - The master generates clock pulses and samples the 4-bit data bus, receiving one nibble per clock cycle.
   - The received nibbles are transferred into the master's memory through DMA.
   - Once the complete result has been received, the master releases the communication interface, and the worker can accept another job.

### Scheduler
The scheduler keeps track of each worker pico in a fsm with 5 states:

- WORKER_IDLE: Worker is available and signals READY. The scheduler can assign it a job.
- WORKER_SENDING: Master is transmitting the input data block to the worker.
- WORKER_BUSY: Worker is using its dual cores to compute its assigned job.
- WORKER_RECEIVING_RESULT: Master is receiving the worker's computed result.
- WORKER_WAITING_FOR_READY: Result has been collected; scheduler waits for the worker to return to its ready condition.

The scheduler continuously iterates over the workers and services each one's current state. Since every worker has its own state, the scheduler can dispatch a new job to an available worker while other workers are still computing or returning results. This approach avoids waiting for one worker to finish before assigning work to another. It also allows the master to keep track of job assignments, collect completed results, and update the corresponding output matrix elements. It also is responsible for breaking up the matrix into jobs for the worker picos.


### SD Card
The master Pico communicates with a MicroSD card module through a 4-pin SPI interface. The use of an SD card allows the system to load input matrices and store computed results outside of internal flash and RAM. Data is stored directly in raw 512-byte sectors (`2048–2051`) to keep the storage layer lightweight.

1. Master initializes the SD card:
  - The master configures `PIO2` at 400 kHz with an internal pull-up and input synchronizer bypass on `MISO`, then clocks 96 wake-up pulses with `CS` high.
  - The master executes the SD SPI handshake (`CMD0`, `CMD8`, `ACMD41`, and `CMD58`) to switch the card into SPI mode and read the OCR CCS bit, determining whether to use SDHC block addressing or SDSC byte addressing.
  - Once initialization succeeds, the master switches the PIO clock divider to 25 MHz for data transfers.
2. Master verifies or seeds the raw block layout:
  - The master reads raw sector `2048` into a staging buffer to check for a valid `"PUDA"` header matching the configured matrix dimensions (`ROWS`, `INNER`, `COLS`).
3. Master loads input matrices before computation:
  - The master issues `CMD17` reads for sectors `2049` and `2050`, waiting for the `0xFE` data-start token before clocking in each 512-byte block
  - The master discards the two trailing CRC bytes.
4. Master writes and verifies the computed result:
  - After all workers finish computing matrix `C`, the master copies `C` into a zero-padded 512-byte staging buffer and initiates a `CMD24` write to sector `2051`.
  - The master sends the `0xFE` start token, clocks out the 512-byte block, checks for the card's data-accepted token (`0x05`), and polls `0xFF` until the card finishes internal NAND flash programming.


## Reliability

Because computation is distributed across multiple boards, system reliability is important. 
A failure in one worker should not necessarily interrupt the entire computation, and communication errors should not result in corrupted data or stalled transfers. 
We incorporate several mechanisms to improve reliability and allow the system to continue operating when individual components encounter problems.

- CRC validation for SD card operations: Cyclic Redundancy Checks (CRC) are used when reading and writing data to the SD card to detect accidental data corruption.
This helps ensure that matrix data and computational results remain consistent throughout processing.

- Dedicated READY signals: Each worker has a dedicated READY signal that indicates whether it is available to receive a new job.
The master only initiates a transfer when the corresponding worker is prepared, preventing transfers from being initiated while a worker is still processing or configuring its communication interface.

- Independent worker states: Each worker maintains an independent state that the scheduler uses to track its availability and job status.
This allows the master to distribute work across multiple workers concurrently without requiring them to operate in lockstep. If a worker is unavailable, the scheduler will just assign work to the remaining workers.
The system can therefore operate with a single worker Pico, rather than requiring every compute node to be functional.

- Hardware-assisted communication: PIO and DMA handle much of the communication independently of the CPU. This reduces processor overhead during data transfers and minimizes the amount of software that must execute continuously to maintain communication.

We chose not to implement a watchdog because our system has a different failure model from a typical standalone embedded application.
A watchdog is particularly useful when a single controller must continuously execute a main loop and recover automatically if that loop becomes unresponsive. 
Our architecture, however, distributes computation across independent Pico boards, with the master coordinating work and each worker executing its own assigned jobs.
Resetting an entire board is rather complex on our system however when one operation becomes unresponsive could actually introduce additional problems. 
For example, a worker might be in the middle of receiving a job, processing a matrix block, or returning a result. 
An unexpected reset could interrupt that operation and leave the master waiting for a response that will never arrive. Recovery would then require additional mechanisms for detecting interrupted jobs, reinitializing communication, and determining whether work needs to be reassigned.
Instead, we prioritize isolating failures and maintaining system operation rather than relying on board-wide resets. Independent worker states allow the scheduler to manage available workers separately, while dedicated READY signals prevent the master from assuming that a worker is available when it is not.
This approach is particularly appropriate for our distributed architecture because the loss of an individual worker does not inherently require the entire system to stop. 
The scheduler can continue distributing work among the remaining workers, potentially reducing overall performance but preserving functionality.

## AI Usage

Joseph
Researching Pico functions and best build system practices, understanding code, learning about pio, brainstorming approaches. 

Aaditya
Understanding how DSP core works. Debugging assembly. Setting up tool chain and repo structure. Learning Cmake. General random debugging errors. Searching through datasheet / documentation when cmd-f wasnt enough.

Connor
Across the board for learning concepts and code review. Used more heavily for PIO.
