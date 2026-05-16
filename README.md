================================================================
CS11335 Operating Systems — Course Project
Princess Sumaya University for Technology
King Hussein School of Computing Sciences

Project Title : Performance Evaluation of CPU Scheduling Algorithms
Language      : Python 3
Algorithms    : FCFS, SJF (Non-Preemptive), Round Robin
================================================================

FILES INCLUDED
--------------
  OS_fcfs.py   — First-Come First-Served (Non-Preemptive)
  OS_sjf.py    — Shortest-Job-First (Non-Preemptive)
  OS_rr.py     — Round Robin (Preemptive, quantum = 3)
  README.txt   — This file

================================================================
REQUIREMENTS
================================================================
- Python 3.x (no external libraries needed)
- To check your Python version, open a terminal and run:
      python --version
  or
      python3 --version

================================================================
HOW TO RUN EACH ALGORITHM
================================================================

1. FCFS — First-Come First-Served
   --------------------------------
   Command:
       python OS_fcfs.py

   What it does:
       Sorts processes by arrival time and runs each one to
       completion in order. Prints a table with:
         - Waiting Time and Turnaround Time per process
         - Average Waiting Time and Average Turnaround Time

2. SJF — Shortest-Job-First (Non-Preemptive)
   --------------------------------------------
   Command:
       python OS_sjf.py

   What it does:
       At each scheduling decision, picks the process with the
       shortest burst time among all arrived processes. Runs it
       to full completion before picking again. Prints:
         - Waiting Time, Turnaround Time, Response Time per process
         - Average Waiting Time, Turnaround Time, Response Time

3. RR — Round Robin (Preemptive)
   --------------------------------
   Command:
       python OS_rr.py

   What it does:
       Each process gets a fixed time slice (quantum = 3 units).
       If it doesn't finish in that slice it goes back to the
       end of the ready queue. Prints:
         - Waiting Time, Turnaround Time, Response Time per process
         - Average Waiting Time, Turnaround Time, Response Time

   To change the time quantum, open OS_rr.py and edit the last
   line inside the if __name__ == "__main__" block:
       round_robin(tasks, 3)   <- change 3 to any value

================================================================
SHARED PROCESS SET (used by all three scripts)
================================================================
All three algorithms run on the same set of processes so that
the comparison of Avg TAT and Avg WT is fair:

  Task/Process  Arrival Time  Burst Time
  ------------  ------------  ----------
  P1 / Task 1        0             8
  P2 / Task 2        1             4
  P3 / Task 3        2             9
  P4 / Task 4        3             5

To change the process set, open each .py file and edit the
list inside the if __name__ == "__main__" block.

================================================================
METRICS EXPLAINED
================================================================
  Metric              Formula
  ──────────────────  ─────────────────────────────────────────
  Completion Time     Time the process finishes execution
  Turnaround Time     Completion Time − Arrival Time
  Waiting Time        Turnaround Time − Burst Time
  Response Time       Time first got CPU − Arrival Time
                      (equals Waiting Time for non-preemptive)

  Average TAT and Average WT are the two key metrics used in
  the group report to compare algorithm performance.

================================================================
ALGORITHM SUMMARIES
================================================================

FCFS:
  Processes are served strictly in arrival order.
  Simple but can cause long waits if a large job arrives first
  (convoy effect).

SJF (Non-Preemptive):
  Always runs the shortest available job next.
  Minimises average waiting time but requires knowing burst
  times in advance. No interruption once a process starts.

Round Robin (Preemptive, quantum = 3):
  Every process gets equal CPU slices in rotation.
  Fair and responsive; best for time-sharing systems.
  Average waiting time depends on the quantum size.

================================================================
