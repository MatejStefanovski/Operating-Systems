# Operating Systems — Thread Synchronization & Asynchronous Programming

Solutions to laboratory exercises, midterm problems, and exam tasks for the **Operating Systems (Оперативни системи)** course at the **Faculty of Computer Science and Engineering (FINKI / ФИНКИ)**, Ss. Cyril and Methodius University in Skopje.

---

## Overview

This repository focuses on concurrent programming, thread lifecycle management, asynchronous execution, and synchronization mechanisms in Java. The implementations resolve classic concurrency hazards—such as race conditions, deadlocks, starvation, and mutual exclusion violations—using standard Java concurrency primitives alongside FINKI's state-validation testing framework.

## Core Concepts Covered

* **Thread Lifecycle & Execution:** Extending `Thread`, implementing `Runnable` and `Callable`, managing `Future` results, and handling thread interruption.
* **Mutual Exclusion & Locking:** `synchronized` blocks/methods, `ReentrantLock`, and `ReadWriteLock`.
* **Signaling & Coordination:** `Semaphore` (binary and counting), `CountDownLatch`, `CyclicBarrier`, and monitor methods (`wait()`, `notify()`, `notifyAll()`).
* **Thread-Safe Data Structures:** Blocking queues (`ArrayBlockingQueue`, `LinkedBlockingQueue`), `ConcurrentHashMap`, and atomic variables (`AtomicInteger`, `AtomicBoolean`).
* **Classic Concurrency Problems:**
  * Producer–Consumer & Bounded Buffer
  * Readers–Writers
  * Molecule Synthesis (e.g., $\text{H}_2\text{O}$, Vinegar, Calcium Carbonate)
  * Resource Allocation & Batch Processing (e.g., Criminal Transport, Sushi Bar, Bus Stop)
