# Pintos Project 2 - Threads

**CSC 4100 - Operating Systems**

**Author:** Meshal Alotaibi

---

## About This Project

This is my implementation of Project 2 for Pintos operating system. I implemented the alarm clock, priority scheduling with donation, and the advanced MLFQS scheduler.

## Test Results

**All 28 tests passed - 100% Score**

![Test Results](test-results.png)

---

## What I Implemented

### 1. Alarm Clock (No Busy Waiting)
Changed `timer_sleep()` so threads actually sleep instead of spinning in a loop. Threads get added to a sorted sleeping list and the timer interrupt wakes them up when it's time.

### 2. Priority Scheduling
The scheduler now picks the highest priority thread to run first. When a new thread with higher priority is created or unblocked, it preempts the current thread.

### 3. Priority Donation
Solves priority inversion problem. If a high priority thread is waiting for a lock held by a low priority thread, the low priority thread gets boosted temporarily. I implemented nested donation up to 8 levels.

### 4. MLFQS (Advanced Scheduler)
Multi-level feedback queue scheduler that automatically adjusts thread priorities based on how much CPU time they've used. Uses fixed-point math for the calculations.

---

## Files I Modified

| File | What I Changed |
|------|----------------|
| `src/threads/thread.h` | Added wake_time, base_priority, donations list, nice, recent_cpu to thread struct |
| `src/threads/thread.c` | Added sleeping_threads list, thread_sleep(), thread_check_sleeping(), MLFQS calculations |
| `src/threads/synch.c` | Added priority donation in lock_acquire/release, sorted semaphore waiters |
| `src/devices/timer.c` | Changed timer_sleep() to call thread_sleep(), added thread_check_sleeping() to interrupt |
| `src/tests/threads/tests.c` | Test registration |
| `src/tests/threads/tests.h` | Test declarations |

---

## How to Build and Test

### Build the project:
```bash
cd src/threads
make
```

### Run all tests and see grade:
```bash
make grade
```

### Run a specific test:
```bash
cd build
pintos -- run alarm-single
pintos -- run priority-donate-one
pintos -v -k -T 480 -m 20 -- -q -mlfqs run mlfqs-load-1
```

### Clean and rebuild:
```bash
make clean
make
```

---

## How It Works

### Alarm Clock
1. `timer_sleep()` calculates wake time and calls `thread_sleep()`
2. Thread gets added to `sleeping_threads` list (sorted by wake time)
3. Thread blocks itself
4. Every timer tick, `thread_check_sleeping()` checks if any threads should wake up
5. Threads at the front of the list that have passed their wake time get unblocked

### Priority Donation
1. Thread A tries to acquire a lock held by Thread B
2. If A has higher priority, A donates its priority to B
3. If B is waiting on another lock, donation chains up to 8 levels
4. When B releases the lock, it recalculates its priority from remaining donations
5. A acquires the lock and continues

### MLFQS
- Priority calculated every 4 ticks: `priority = PRI_MAX - (recent_cpu / 4) - (nice * 2)`
- recent_cpu updated every tick for running thread
- Once per second: recalculate load_avg and all threads' recent_cpu
- Uses 17.14 fixed-point format for precision

---

## Course Info

- **Course:** CSC 4100 - Operating Systems
- **Semester:** Fall 2025
