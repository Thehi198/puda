# Setup

## Hardware Requirements

- 1 Master Raspberry Pi Pico 2
- 1–3 Worker Raspberry Pi Pico 2 boards (same as master)
- 1 MicroSD card module and SD card
- Jumper wires
- Regulated 3.3V power supply capable of powering all connected boards

## Hardware Connections

### Power

Connect all Pico boards to a shared power supply:

- Pin `3V3` → 3.3V supply
- Pin `GND` → Common ground

**Note:** Do not connect multiple independently powered 3.3V outputs together. Ensure the supply can provide sufficient current for all boards.

### SD Card

Connect the SD card module to the master Pico using GPIO pins 6–9, as defined in the SD card configuration.

The SD card is connected only to the master, which handles reading input matrices and writing computation results.

### Master-Worker Communication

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

## Software Dependencies

The following software is required to build and flash the project.

| Dependency | Version / Purpose |
|:---|:---|
| Raspberry Pi Pico SDK | 2.3.0 |
| CMake | Build system |
| Ninja | Build system generator |
| ARM GNU Toolchain | RP2350 compilation |
| picotool | 2.3.0, firmware flashing |
| picocom | Serial monitoring |

## Flashing

Use the following commands in the puda home directory to build and flash this project. Connect each pico to the laptop and use the correct picotool command for master/worker configuration.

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

# Reliability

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
