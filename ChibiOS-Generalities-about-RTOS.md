- This wiki page is used in the TP3

# RTOS
- A `Real Time Operating System (RTOS)` is a specialized operating system for real-time applications
- Key characteristics of a RTOS:
    - predictable response time
    - deterministic behavior
- A RTOS is usually deployed in a system that needs to meet a deadline deterministically, such as in robotic and automation applications
- It is also more flexible than conventional code because we can easily run multiple threads to act as a multitask system, the RTOS switching at the right moment between the threads
- 💡 more about RTOS's general concepts at [http://www.chibios.org/dokuwiki/doku.php?id=chibios:documentation:books:rt:concepts](http://www.chibios.org/dokuwiki/doku.php?id=chibios:documentation:books:rt:concepts)

# Scheduling
- Usually there are multiple tasks running concurrently.
- `Thread`: the ensemble of code, data and execution state of a task
- The order of the thread execution is defined through a scheduling strategy with two main concepts:
    - `Event-driven/Preemptive`: The RTOS switches tasks when a higher priority task needs to run to react on an event
    - `Time-sharing`: Tasks are run periodically for a given time slice creating the illusion of simultaneous execution
- `Round Robin`: Strategy of running one thread after the other
- On many systems, threads priority is represented by an integer value
    - -> The scheduler keeps a run-queue of threads sorted after priority
    - Only the threads with the highest priority are run until they terminate or block for an event
    - Threads with the same priority are run following round-robin scheduling
    - The advantage of this scheduling algorithm is that it is deterministic and easy to implement

- ⚠ A key parameter is the thread context switch latency, which corresponds to the reaction time of a higher priority task to an event
    - In the case of ChibiOS on STM32F4 microcontroller running at 168MHz, a context switch is in the order of 0.4 microsecond