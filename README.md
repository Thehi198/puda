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

- Hardware-assisted communication: PIO and DMA handle much of the communication independently of the CPU.
- This reduces processor overhead during data transfers and minimizes the amount of software that must execute continuously to maintain communication.

We chose not to implement a watchdog because our system has a different failure model from a typical standalone embedded application.
A watchdog is particularly useful when a single controller must continuously execute a main loop and recover automatically if that loop becomes unresponsive. 
Our architecture, however, distributes computation across independent Pico boards, with the master coordinating work and each worker executing its own assigned jobs.
Resetting an entire board is rather complex on our system however when one operation becomes unresponsive could actually introduce additional problems. 
For example, a worker might be in the middle of receiving a job, processing a matrix block, or returning a result. 
An unexpected reset could interrupt that operation and leave the master waiting for a response that will never arrive. Recovery would then require additional mechanisms for detecting interrupted jobs, reinitializing communication, and determining whether work needs to be reassigned.
Instead, we prioritize isolating failures and maintaining system operation rather than relying on board-wide resets. Independent worker states allow the scheduler to manage available workers separately, while dedicated READY signals prevent the master from assuming that a worker is available when it is not.
This approach is particularly appropriate for our distributed architecture because the loss of an individual worker does not inherently require the entire system to stop. 
The scheduler can continue distributing work among the remaining workers, potentially reducing overall performance but preserving functionality.
