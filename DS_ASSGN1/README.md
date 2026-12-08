# Single vs Two-System Matrix Multiplication (20x20), Python sockets

Files: `common.py` (helpers), `worker.py` (System 2), `main.py` (System 1 + comparison).
Python 3.7+, no extra packages.
# Distributed Matrix Multiplication Using Python

## About the Project
This project demonstrates distributed computing using Python. It performs matrix multiplication by dividing the workload between multiple computers connected through a network.

The coordinator distributes matrix rows to worker systems, receives the calculated results, and combines them to generate the final output.

## Technologies Used
- Python
- Socket Programming (TCP)
- Multithreading
- JSON

## Project Structure
```text
Distributed-Matrix-Multiplication/
│
├── main.py
├── worker.py
├── common.py
└── README.md
```

## How to Run

### 1. Start the Worker (System 2)
```bash
python worker.py
```

### 2. Run the Coordinator (System 1)
```bash
python main.py <worker_ip>
```


## Working Process
1. Generate two matrices (A and B).
2. Perform normal matrix multiplication on the coordinator.
3. Divide Matrix A into two halves.
4. Send matrix data to remote worker systems.
5. Workers perform their assigned calculations.
6. Receive and combine the partial results.
7. Compare single-system and distributed execution times.

## Features
- Distributed matrix multiplication.
- Communication between multiple computers.
- TCP socket-based data transfer.
- Multithreaded execution.
- Single-system vs distributed performance comparison.
