# KernelCam

KernelCam is a Linux CCTV recorder I am designing in C. It will record video continuously while multiple users search for, watch and download older footage.

**Current status** — Design stage. I plan to start with a virtual camera implemented as a Linux character device driver.

## Can I download yesterday's footage without missing anything the camera records today?

Suppose a customer calls a grocery store to enquire about a wallet they lost yesterday around 4 PM. The store owner starts downloading the footage from 3 PM to 5 PM. A few minutes into the download, the internet connection on the owner's laptop slows down.

I would expect the download to take longer. But why should that affect what the camera is recording in the store?

If the same thread reads frames from the camera, writes them to disk and sends old footage to the laptop, it can get stuck waiting for the laptop to receive more data. In the meantime, the camera continues generating frames. Once the camera's buffer fills up, the recorder can start missing frames even if the disk is fast enough to save them.

## Motivation

A while ago, I took an Operating Systems course at NYU where I studied process management, multithreading, interprocess communication (IPC), CPU scheduling, virtual memory and file systems. I also learned how to use synchronization mechanisms such as mutexes and semaphores to protect critical sections and prevent race conditions, and how to avoid deadlocks.

I wanted to apply what I had learned to a practical project that would demonstrate my proficiency in Linux systems programming and kernel module development. KernelCam gives me a chance to bring together several concepts I had worked on separately in my assignments.

### Why did I choose this project?

In a course assignment, I wrote a character device driver as a loadable Linux kernel module. I could open `/dev/lab7` from a C program and read the parent process ID and the time that had elapsed since I opened the device.

In another assignment, I used shared memory to exchange values between 2 processes. If the buffer was full, the process generating the values could simply wait.

What interested me about a camera is that **if I ask it to wait for 5 seconds, I can't go back and record what happened during those 5 seconds.** So, how much time does a buffer actually buy me? And if I lose a frame, how do I find out where I lost it?

Existing CCTV systems already support simultaneous recording and playback. In KernelCam, I want to be able to deliberately slow down the writer, pause a download or stop the playback server and trace the effect of each change down to an individual frame. If the footage jumps from frame 417 to 420, I want to know what happened to frames 418 and 419.

## What am I building?

We are building the underlying recording software of a CCTV system, commonly called a **Network Video Recorder (NVR)**.

```text
             CCTV Camera
                  │
                  ▼
          Linux Device Driver
                  │
                  ▼
           Recording Engine
                  │
                  ▼
              Hard Disk
                  │
                  ▼
           Playback Server
                  │
                  ▼
         User's Laptop / Phone
```

In the initial version of KernelCam, the Linux driver will simulate the camera. The network connection will carry footage from the playback server to the viewing client.

- **A virtual camera** that generates moving grayscale images at 30 frames per second (FPS). Each image will have a visible frame number so that I can spot gaps during playback.
- **A recorder** that saves footage in 60-second files and maintains an index of when and where each frame was saved.
- **A playback server and client** that allow users to select a date and time, preview the footage and download a particular interval while recording continues.
- **Automatic storage cleanup** that removes the oldest expired recordings when disk space runs low.
- **A live status display** that shows how many frames the camera generated, how many are waiting to be written, how many were saved and how many were dropped.

## How does KernelCam differ from a typical CCTV application project?

The proposed project's distinction lies in how we engineer the underlying system.

| Feature              | Typical CCTV application project | Our proposed project                                        |
| -------------------- | -------------------------------- | ----------------------------------------------------------- |
| Camera interface     | Existing camera APIs             | Custom Linux character device driver for a simulated camera |
| Frame buffering      | Existing library                 | Custom shared-memory circular buffer                        |
| Concurrency          | Framework-managed                | POSIX threads and processes                                 |
| Synchronization      | Library-managed                  | Mutexes and semaphores                                      |
| Resource scheduling  | Default behavior                 | Custom application-level scheduling policies                |
| Memory management    | Default caching                  | Custom LRU cache                                            |
| Performance analysis | Basic functional testing         | Bottleneck analysis, stress testing and benchmarking        |

## How will KernelCam work?

```mermaid
flowchart TB
    subgraph Kernel["Linux kernel space"]
        Camera["Virtual camera driver · camfeed.ko"] --> Buffer["Driver's circular buffer"]
    end
    subgraph User["User space"]
        Capture["Capture process"] --> Queue["60 frame slots in shared memory"]
        Queue --> Writer["Recording process"]
        Supervisor["Supervisor process"] -.-> Capture
        Supervisor -.-> Writer
        Supervisor -.-> Playback["Playback server"]
    end
    Buffer -->|"read() from /dev/camfeed"| Capture
    Writer -->|"Saves frames and timestamps"| Disk[("Video files and time index")]
    Disk -->|"Completed files only"| Playback
    Playback <-->|TCP| Client["Viewing client"]
```

The solid arrows show how data moves through KernelCam. The supervisor starts and monitors the 3 processes connected to it by dotted arrows. This separation allows me to restart the playback server independently if it crashes during a download.

### Why write a kernel module for a virtual camera?

I could generate the same images in a regular C program. I chose to write a driver so that I can also study what happens **before the recording application receives a frame**. For example, if the application doesn't call `read()` for a while, how many frames can the driver hold? When the application catches up, how does it know when the next frame is ready?

The driver will expose the camera at `/dev/camfeed`. It will manage its own buffer and wake up the reader when data is available. Recording, indexing and serving downloads will all run in user space.

### How does a frame get recorded?

1. The kernel module generates an image, assigns it a sequence number and timestamp, and places it in the driver's buffer. If the capture process is asleep waiting for a frame, the driver wakes it up.
2. The capture process reads the frame from `/dev/camfeed` and copies it into a free slot in shared memory. It signals the recording process only after the entire frame is available.
3. The recording process writes the frame to disk and releases the slot for reuse. A separate thread records the timestamp, file name and byte offset in the index.
4. Once the video file and its index are complete, the recorder makes them available for playback. So, footage from the current minute may take up to 60 seconds to appear under normal load.

### How does a user retrieve a clip?

Suppose I want the footage from 4:03:15 PM to 4:04:15 PM. The clip is only 60 seconds long, but it spans 2 files. The index tells the server where to start reading in the 4:03 PM file and where to stop in the 4:04 PM file. This saves me from having to scan the entire day's recording.

The important part is what happens if I pause that download.

```mermaid
sequenceDiagram
    participant C as Capture
    participant R as Recorder
    participant P as Playback server
    participant L as Laptop
    L->>P: Request yesterday's clip
    P->>L: Send part of the clip
    Note over P,L: Laptop stops reading
    C->>R: Frame 417 via shared memory
    R->>R: Save frame 417 and release its slot
    C->>R: Frame 418 via shared memory
    R->>R: Save frame 418 and release its slot
    Note over P,L: Laptop resumes reading
    P->>L: Continue from the saved byte offset
```

The playback server reads completed files. It never needs to hold a slot in the live recording queue while waiting for the laptop. Recording and playback still share CPU time and disk bandwidth, so I also need to test what happens when those resources are limited.

## How much time does a buffer buy me?

Suppose the camera generates 30 FPS and the recorder temporarily manages to save only 20 FPS. With an initially empty buffer of 60 slots, 10 additional frames will be waiting at the end of every second.

| Time elapsed | Frames received | Frames saved | Frames waiting |
|---|---:|---:|---:|
| 1 second | 30 | 20 | 10 |
| 3 seconds | 90 | 60 | 30 |
| 6 seconds | 180 | 120 | 60 |

In this example, I have **6 seconds** before the buffer fills up. If the writer stops completely, the same buffer gives me only **2 seconds**.

When the queue is close to full, the supervisor will reduce the number of simultaneous downloads. If a new frame arrives and there is still no free slot, the capture process will drop the incoming frame and log its ID. This preserves the order of the frames already waiting and puts a limit on how much memory the queue can occupy.

## Technical challenges

| Problem | How I plan to handle it |
|---|---|
| How can I prevent a race condition where the writer reads a partially copied frame? | Use 2 process-shared semaphores to count free slots and complete frames. The capture process signals that a frame is ready only after it finishes copying the entire frame. |
| What if all the download workers are waiting for slow clients? | Use nonblocking TCP sockets and `poll()` so workers can serve other clients. Limit the data buffered per client and disconnect stalled clients after a timeout. |
| Should a thumbnail request wait behind a 2-hour download? | Compare FIFO, round robin and priority scheduling. Gradually increase the priority of waiting downloads so repeated preview requests don't starve them. |
| What if the recorder crashes while writing a file? | On restart, check the length of each frame in the unfinished file, discard any incomplete trailing frame and rebuild the index from the complete frames. |
| Why might deleting an old file fail to free disk space immediately? | Linux can keep the data on disk while a download still has the file open. Limit open files per client and close the descriptors when a download ends or times out. |

## How will I test it?

I will start with a basic version that captures, saves and sends footage in the same loop. Then I will repeat the tests with the separate processes shown above, keeping the input, CPU allocation and total buffer capacity the same.

At 30 FPS, a 10-minute recording has **18,000 scheduled frames**. I will run the test with no downloads, repeat it with a client that stops reading, and compare the frame IDs in the saved files. My target is **0 additional frames lost due to the stalled client** when the recorder can keep up on its own.

I also want to check where a gap occurred. If frames 418 and 419 are in the saved file but don't appear on the laptop, I know to investigate delivery and playback. If they are missing from the file, I can check for missed camera deadlines, a full driver buffer, a full shared queue or a failed disk write.

I will also time how long each frame waits in the queue and how long the write takes. A successful `write()` can leave data in the Linux page cache, so I will measure the time spent synchronizing each completed file to disk with `fsync()` separately.

### How will the 2 recorders perform with 10 simultaneous downloads?

We can demonstrate the difference between a basic recorder and our optimized recorder under identical workloads.

For example, these are **illustrative targets, not measured results**.

| Metric                 | Basic recorder | Optimized recorder |
| ---------------------- | -------------- | ------------------ |
| Recording duration     | 10 min         | 10 min             |
| Expected frames        | 18,000         | 18,000             |
| Simultaneous downloads | 10             | 10                 |
| Dropped frames         | 1,800          | 0                  |
| Frame loss             | 10%            | 0%                 |

We would benchmark both implementations and report the actual results.

**In simple terms, we are building a high-performance CCTV recording system in C on Linux that can continue recording reliably even when multiple users are accessing previous recordings and competing for limited system resources.**

## Operating systems concepts covered

### 1. Linux kernel and device driver development

- **Loadable kernel modules and character devices.** I will register the virtual camera at `/dev/camfeed` using `miscdevice`. The Linux Virtual File System (VFS) will route calls such as `read()` and `poll()` to the driver callbacks I define in `file_operations`.
- **Kernel timers and workqueues.** A timer will schedule work to generate a frame roughly every 33.3 ms. The driver will count missed deadlines separately from frames dropped when its buffer fills up.
- **Kernel-space and user-space communication.** A spinlock will protect the driver's queue while it reserves a frame for the reader. The driver will release the lock before calling `copy_to_user()` because copying data to user space can put the calling thread to sleep.

### 2. Process management and lifecycle

- **Parent–child process tree.** The supervisor will use `fork()` and `exec()` to start the capture, recording and playback processes. Each child will close the pipe descriptors it doesn't need.
- **Process termination and zombie prevention.** When a child exits, Linux sends the supervisor a `SIGCHLD` signal. The supervisor will use `waitpid()` to collect exit statuses and release the remaining process table entries.
- **Process state transitions.** When no frame is available, the capture thread can sleep on a kernel wait queue. A new frame makes it ready to run. The Linux scheduler decides when it gets CPU time again.

### 3. Multithreading and concurrency

- **Concurrency and parallelism.** Separate threads will write frames, build the time index and clean up old files. These tasks can overlap while a thread waits for disk I/O and can run in parallel on different CPU cores.
- **Thread pools and lifecycle management.** I will use `pthread_create()` to start a fixed pool of playback workers. During shutdown, I will wake idle workers and use `pthread_join()` to wait for them to exit before freeing their shared data.
- **Atomic operations.** Workers will use atomic increments for shared statistics so that 2 downloads finishing at the same time don't cause a lost update.

### 4. Interprocess communication (IPC)

| IPC model | Mechanism | What the processes exchange |
|---|---|---|
| Shared memory | POSIX shared memory | Capture and recording share a circular buffer containing the actual frames. |
| Message passing | Ordinary pipes | The supervisor and its children exchange startup, shutdown and load information. Each pipe carries data in 1 direction. |
| Message passing | TCP sockets | The client sends a time range and the server returns the requested footage. |

### 5. Synchronization and deadlock prevention

- **Bounded-buffer producer–consumer problem.** Capture produces frames and recording consumes them. The 2 process-shared counting semaphores, `free_slots` and `ready_frames`, start at 60 and 0 respectively.
- **Semaphore ordering and race condition prevention.** Capture reserves a free slot before copying a frame and signals that it is ready only after the copy is complete. The writer returns the slot after it finishes using the frame.
- **Mutual exclusion and critical sections.** A mutex will protect the playback request queue so that 2 workers can't claim the same request. Workers will release the lock before blocking disk or network I/O to minimize lock contention.
- **Busy-wait avoidance.** Idle workers will sleep on a condition variable and recheck the queue when they wake up.
- **Circular wait prevention.** If a worker needs both the request queue and thumbnail cache locks, it will always acquire the queue lock before the cache lock. This prevents a deadlock where each worker holds the lock the other needs.

### 6. Memory management

- **Virtual address space isolation.** I will create the shared buffer using `shm_open()` and `ftruncate()`, then map it into both processes using `mmap()` with `MAP_SHARED`. The same slot can have different virtual addresses in each process, so I will store slot indices instead of pointers in the queue.
- **Cache replacement.** A hash table will locate each thumbnail and a doubly linked list will track when it was last used. When the cache reaches its memory limit, the playback server will evict the least recently used (LRU) thumbnails. Linux manages the underlying memory pages.

### 7. Scheduling and resource management

- **Application-level scheduling and starvation prevention.** I will compare FIFO, round robin and priority scheduling for playback requests. Priority aging will help a long download make progress even if short preview requests keep arriving.
- **Backpressure and flow control.** As the recording queue fills up, the supervisor will reduce the number of simultaneous downloads. Each client will also have a limit on how much unsent data the server can hold in memory.

### 8. File systems and storage management

- **File descriptors and offsets.** I will use `pread()` to retrieve a frame at its indexed byte offset without changing the file position for other readers sharing the same open file description.
- **Page cache and file synchronization.** The recorder will use `fsync()` to synchronize a completed segment and its index to disk before publishing the catalog entry with an atomic rename.
- **Inodes and reference counting.** Calling `unlink()` removes a file name. Even after the last hard link is removed, an active download can keep the file's storage allocated until it closes the file.
- **File protection and access permissions.** Unix owner and group permissions will control which processes can open the camera device and read or modify recordings.

### 9. Networking and I/O management

- **Blocking and nonblocking I/O.** The capture thread can wait for a new frame. The playback server will use nonblocking TCP sockets so a slow client doesn't hold up other downloads.
- **I/O multiplexing.** The server will use `poll()` to check which sockets are ready for I/O. Capture will also use it to wait for either a camera frame or a shutdown message.
- **Partial reads and writes.** TCP delivers a byte stream. I will include the length of each message, track how many bytes have been transferred and retry interrupted calls so the client can reconstruct complete frames.

### 10. Fault tolerance and resource recovery

- **Process and fault isolation.** If playback crashes, the supervisor can restart it independently. If capture or recording crashes while holding a buffer slot, the supervisor will restart that pair with a fresh queue and log the interruption.
- **Crash recovery.** After an interrupted write, the recorder will rebuild the index from complete frames and discard any incomplete trailing frame.
- **Resource reclamation.** During a normal shutdown, I will stop capture, drain the recording queue, close file descriptors, unmap shared memory and remove its name with `shm_unlink()`. Before freeing driver buffers, I will stop the timer and drain pending work.

### 11. Performance analysis and debugging

- **System call tracing.** I will use `strace` to investigate slow reads and writes, `dmesg` to check driver events and GDB to debug user-space processes.
- **Context switching and throughput.** I will vary the number of playback workers and compare context switches, download throughput and recording latency to see when adding more threads stops helping.
- **Monotonic and wall-clock time.** I will use `CLOCK_MONOTONIC` to measure how long a frame spends at each stage and wall-clock timestamps to find footage by date and time.

## Development tools and environment

I will use GCC, Make and Linux kernel headers to build the project, `insmod` and `rmmod` to load and unload the driver, and `dmesg`, `strace` and GDB for debugging.

I plan to run KernelCam on Ubuntu ARM64 using VMware Fusion on my MacBook Pro M2. The virtual camera will let me repeat the same workload and test the driver without a physical camera. The initial tests will use synthetic footage on a private network.
