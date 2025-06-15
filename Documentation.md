Progress/Documentation of ECE510 Coursework!
_________________________________________________________________________________________________________________________________________________________

Challenge 1: Beyond CMOS 2023 

Objective: Read/Skim the research paper and get an idea on the latest trends and options being explored in the Semiconductor industries. 

Learning Outcomes :

1. Current Challenges in Semi-conductor Industry. 
2. Charge-Based Devices- Ferro-electric FETs (FeFETs), Negative Capacitance FETs (NCFETs), Tunnel FETs (TFETs). 
3. Spintronic-Magnetic Devices - Spin-Transfer Torque (STT) and Spin-Orbit Torque (SOT) MRAM, All-Spin Logic (ASL), SKyrmion-based Devices. 
4. Neuromorphic & Brain-Inspired Computing - Memristors (RRAM, PCM, CBRAM), Ferroelectric Synaptic Transistors.
5. Quantum & Cryogenic Devices - Superconducting Electronics (SFQ, RSFQ), Topological Qubits (Majorana Fermions).
6. 2D Materials & Nanoscale Devices - Transition Metal Dichalcogenides (TMDs), Carbon Nanotube FETs (CNFETs), Graphene Nanoribbon Transistors.
7. Optical & Plasmonic Computing - Silicon Photonics, Plasmonic Logic.
8. Molecular & Chemical Computing - Molecular Electronics, DNA & Biochemical Computing.

Key Points: 1. Areas being explored - Logic, Memory, Architecture, Neuromorphic and Quantum application. 
            2. No single replacement for CMOS yet. 
_________________________________________________________________________________________________________________________________________________________

Challenge 2 

Objective: Read the "Introduction to Focus Issue: Intrinsic and Designed Computation: Information Processing in Dynamical Systems—Beyond the Digital Hegemony" paper 

Learning Outcomes: 
_________________________________________________________________________________________________________________________________________________________

Challenge 3

Objective: Identify a physical system that solves differential equations inherently, through its physical properties, without executing instructions as a traditional processor does. 

Tools used : 

LLM (DeepSeek and ChatGpt)

Simulator : (LTSpice)

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/19699004/Prompts.txt)

Graphs : [Graphs.pdf](https://github.com/user-attachments/files/19699009/Graphs.pdf)

Problems I encountered : I did not have any trouble with the challenge.

Learning Outcomes : 

1. Analog Computing
2. Electrical Analog Computers (RC/RLC circuits)
3. Mechanical Systems (Mass-Spring Damper)
4. LTSPice
_________________________________________________________________________________________________________________________________________________________

Challenge 4

Objective: Reproduce the Johns Hopkins paper’s workflow using an LLM (using DeepSeek).

Tools used :

LLM (DeepSeek).

Verilog simulator (EDA playground).

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/19593461/Prompts.txt)

Problems I encountered : 1. The main issue was that, even though I was able to compile the codes and test them, I did not have enough knowledge to understand what the output was supposed to be and as such I could only depend on the "expected output" from DeepSeek. 

Learning Outcomes : I am not sure I learnt much in this challenge.
_________________________________________________________________________________________________________________________________________________________

Challenge 5

Objective: Pick 3 different Python programs/workloads and compile the code into Python Bytecode.

Tools used:

LLM (DeepSeek).

IDE (VSCode).

Prompts given: [Prompts.txt](https://github.com/user-attachments/files/19618008/Prompts.txt)

Problems I encountered : 1. I had issues with the python file path in VS code and DeepSeek was not really useful in resolving that issue for me. I had to use google and Reddit to solve the file path issue. Though, I was previously able to run python programs, When I created new folder and new files for this challenge, I was unable to compile them. I, overcame this issue by removing the alias file names for python, that is usually downloaded from microsoft store, in the apps and features in settings and reinstall python from python.org.

Learning Outcomes: 
1. Learnt how to read and understand Bytecode 
2. Stack based Virtual machine 
3. Recognize where bottlenecks arise. 
4. Data parallelism. 
5. Python Scripting. 
_________________________________________________________________________________________________________________________________________________________

Challenge 6

Objective : To implement a simple perceptron with two inputs and train it to perform NAND and XOR operations.

Tools used : 

LLM (DeepSeek).

IDE (VSCode). 

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/19785111/Prompts.txt)

Problems I encountered : 1. I did not have any problems with this challenge. 

Learning Outcomes : 
1. Sigmoid Function
2. Perceptron Basics including Perceptron Learning Rule
3. Hidden Layers
4. Propagation 

Challenge 9

Objective: Multimodal Sensor Fusion with Temporal Reasoning - Trying to gather information from multiple sensors and make sense of the information over time to understand the environment, infer hidden variables or make decisions. 

Steps taken till now (last updated: 23/04/25) : 
1. I can now differentiate between shapes: circle, square, triangle, plus and X. 
2. I can display the output on LEDs and 7-segment display(though not accurately, the 7-segment wiring might be reversed, I haven't figured it out yet)
3. I am using the Switches on the FPGA to switch between the different shapes though the shapes are hard coded right now. 

_________________________________________________________________________________________________________________________________________________________

Challenge 10

Objective : To Learn about the bottlenecks in the frozen lake code [ https://github.com/ronanmmurphy/Q-Learning-Algorithm ]

Tools Used : 

LLM (ChatGpt).

IDE (VSCode).

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/19946062/Prompts.txt)

Step by Step on how I approached and learnt the Problem : [Challenge10.docx](https://github.com/user-attachments/files/19946084/Challenge10.docx)

Problems I encountered : 1. The main problem was the steep learning curve in this challenge. I had to research quite a bit and watch more than a few youtube videos to get a decent enough idea on the Q-learning algorithm and how it was different from traditional algorithms and why it was being used to solve the Frozen lake problem. 2. Another problem that I cannot "solve" is the testing of the system verilog code. Though I am able to understand the solution logically, there simply is no way to implement it and as such I felt it was just theoretical and I wasn't too sure how much of difference would be achieved in the speedup. 

Learning Outcomes : 
1. Q-Learning Algorithm
2. Setting up gymnasium and pygame environment
3. Bottlenecks in computational heavy algorithms.
_________________________________________________________________________________________________________________________________________________________

Challenge 11

Objective : To optimize the Frozen Lake code from challenge 10 for a GPU and then compare the pure python code and the GPU optimized code.

Tools Used : 

LLM (ChatGpt).

IDE (VSCode).

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/19996298/Prompts.txt)

Step by Step on how I approached and learnt the Problem : [Challenge 11.docx](https://github.com/user-attachments/files/19996317/Challenge.11.docx)

Problems I encountered : The main problem was setting up the GPU environment. I couldn't install all the dependencies on VScode and I had to download the CUDA toolkit from NVIDIA website and even then it was explicitly stated that some of the dependencies would work only on Visual Studio and not on VScode. 

Learning Outcomes : 

1. CUDA environment
2. GPU vs CPU (particularly for Frozen lake problem)
_________________________________________________________________________________________________________________________________________________________

Challenge 12

Objective : 1.Benchmark your existing code. 2.Decide what part should go to hardware (HW), what stays in software (SW). 3.Do a rough estimate: Is HW acceleration worth it? 4.Pick a Python-based HW design tool (e.g., PyMTL, PyRTL, MyHDL, etc.). 5.Implement a toy co-design example, such as the Q-value update in hardware. 

Tools Used : 

LLM (ChatGpt).

IDE (VSCode).

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/20306512/Prompts.txt)

Step by Step on how I approached and learnt the Problem : [Challenge 12.docx](https://github.com/user-attachments/files/20306517/Challenge.12.docx)

Problems I encountered : I did not encounter any significant problem in this challenge.

Learning Outcomes : 

1. Hardware - Software acceleration tradeoffs
2. Timing analysis - when and why to offload software logic to hardware. 
_________________________________________________________________________________________________________________________________________________________

Challenge 13

Objective : 1.Set up a CUDA development environment 2.Modify and profile an existing SAXPY kernel 3.Visualize performance vs. problem size 4. Understand the impact of data size scaling on GPU compute

Tools Used : 

LLM (ChatGpt).

IDE (VSCode) , (Visual Studio)

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/20343472/Prompts.txt)

Step by Step on how I approached and learnt the Problem : [Challenge 13.docx](https://github.com/user-attachments/files/20348107/Challenge.13.docx)

Problems I encountered : CUDA toolkit installation and setting up the CUDA environment was too much trouble especially for VSCode. Even with Visual studio, I had to custom install and manually set the file path and download workloads that were necessary to run the program. Besides this problem, I didn't have much trouble.

Learning Outcomes : 

1. CUDA kernel performance is highly sensitive to problem size.
2. Memory transfer cost often dominates total runtime for large vectors.
3. Using CUDA events gives accurate profiling of GPU kernels.
4. Visualizing performance trends helps in identifying scaling bottlenecks.
_________________________________________________________________________________________________________________________________________________________

Challenge 14

Objective : Write a CUDA kernel that computes the Fibonacci sequence for N numbers. Compare a simple sequential implementation (c++ code) with the CUDA implementation.

Tools Used : 

LLM (ChatGpt).

IDE (VSCode) , (Visual Studio)

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/20347838/Prompts.txt)

Step by Step on how I approached and learnt the Problem : [Challenge 14.docx](https://github.com/user-attachments/files/20348243/Challenge.14.docx)

Problems I encountered : I did not have any problem with this challenge.

Learning Outcomes : 
1. GPU is not always faster -> Depends on the problem's parallelism.
2. Recurrence relations are often not data-parallel -> Each output depends on prior results.
3. CPU cache-friendly loops better here -> Especially with sequential memory access.
4. Sequential code to GPU -> Evaluate parallel structure and reuse potential.
_________________________________________________________________________________________________________________________________________________________

Challenge 15

Objective :  Implement and simulate a hardware module in Verilog that performs a core computation from previous challenges - I have chosen the Q update Logic.

Tools Used : 

LLM (ChatGpt).

IDE (VSCode) , EDA Playground (Online)

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/20375919/Prompts.txt)

Step by Step on how I approached and learnt the Problem : [Challenge 15.docx](https://github.com/user-attachments/files/20375922/Challenge.15.docx)

Learning Outcomes : 

1.HDL synthesis from PyRTL -> Exported and understood how to map Python logic to Verilog

2.Fixed-point reasoning -> Balanced precision vs. hardware simplicity

3.Simulation in EDA Playground -> Wrote a working testbench and validated output
_________________________________________________________________________________________________________________________________________________________

Challenge 16

Objective : Benchmark a  feedforward neural network (FFNN) implemented in: 1.Raw CUDA (via Numba in Python) 2.PyTorch (with CUDA backend).Then compare performance across varying input sizes.

Tools Used : 

LLM (ChatGpt).

IDE : (VSCode). 

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/20716160/Prompts.txt)

Step by Step on how I approached and learnt the Problem : [Challenge 16.docx](https://github.com/user-attachments/files/20716896/Challenge.16.docx)

Learning Outcomes : 

Accuracy & Timing Comparison

Test Case 1 : 

Raw CUDA was slightly faster for this tiny network because it has : No memory safety, no autograd, Zero allocation overhead

PyTorch introduces slight overhead due to:

Autograd tracking (even if unused), Memory management, abstraction layers.

Test Case 2 : 

PyTorch was Faster because : Larger networks (more neurons/layers), Larger batch sizes (amortizes overhead), More complex ops (benefits from fused kernels / cuBLAS/cuDNN), Mixed precision (using float16 on newer GPUs). 
_________________________________________________________________________________________________________________________________________________________

Challenge 17 

Objective : Implement and benchmark Bubble Sort on a Systolic Array, and analyze performance vs input size. 

Tools Used : 

LLM (ChatGpt).

IDE : (VSCode). 

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/20719068/Prompts.txt)

Step by Step on how I approached and learnt the Problem : [Challenge 17.docx](https://github.com/user-attachments/files/20719076/Challenge.17.docx)

Learning Outcomes : 

1. Simulating systolic sort revealed the rhythmic and pipelined nature of data flow.

2. Despite its elegance for parallel hardware, systolic sorting is inefficient on CPUs.

3. Python’s sorted() is vastly superior in both time complexity and practical performance.
_________________________________________________________________________________________________________________________________________________________

Challenge 18 

Objective : Transform a high-level HW design (from Challenge #15) into a physical FPGA design using Vivado, and estimate its throughput.

Tools Used : 

LLM (ChatGpt).

IDE : (Vivado). 

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/20720979/Prompts.txt)

Step by Step on how I approached and learnt the Problem : [Challenge 18.docx](https://github.com/user-attachments/files/20720989/Challenge.18.docx)

Learning Outcomes : 

1. Translated a high-level PyRTL hardware design into Verilog for FPGA synthesis.

2. Used Vivado to:

    a. Set up a project targeting a specific FPGA (Artix-7)

    b. Add RTL and testbench files

    c. Run behavioral simulation and verify functional correctness

    d. Analyze signal transitions in the waveform viewer

    e. Created a timing constraint (XDC file) to define a 100 MHz clock, enabling proper synthesis and timing analysis.

3. Verified design correctness numerically, confirming that the q_update module outputs the expected Q-learning result using fixed-point arithmetic.

4. Estimated the throughput of my hardware accelerator using Fmax and operations-per-cycle metrics.
_________________________________________________________________________________________________________________________________________________________

Challenge 19 

Objective : Implement a behavioral model of a binary Leaky Integrate-and-Fire (LIF) neuron in Verilog and simulate its dynamics in response to different input scenarios.

Tools Used : 

LLM (ChatGpt).

IDE : (Vivado). 

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/20722102/Prompts.txt)

Step by Step on how I approached and learnt the Problem : [Challenge 19.docx](https://github.com/user-attachments/files/20722132/Challenge.19.docx)

Learning Outcomes : 

1. Understood the structure and operation of a binary LIF neuron.

2. Modeled membrane potential with leak and threshold behavior.

3. Practiced writing behavioral Verilog code using real variables (non-synthesizable).

4. Simulated neuron behavior across different input patterns using Vivado's simulator.
_________________________________________________________________________________________________________________________________________________________

Challenge 20 

Objective : Simulate a 4×4 resistive crossbar to demonstrate analog matrix-vector multiplication using Ohm’s and Kirchhoff’s laws. Verify output currents represent dot products between a fixed resistor matrix and an input voltage vector.

Tools Used : 

LLM (ChatGpt).

IDE : (NGSpice). 

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/20730490/Prompts.txt)

Step by Step on how I approached and learnt the Problem : [Challenge 20.docx](https://github.com/user-attachments/files/20730497/Challenge.20.docx)

Learning Outcomes : 

1. Understood how resistive crossbars perform analog dot products.

2. Modeled a 4×4 resistor grid as a matrix of conductances.

3. Verified current summation behavior corresponding to matrix-vector multiplication.

4. Used Ngspice to simulate and extract accurate analog outputs from the circuit.
_________________________________________________________________________________________________________________________________________________________

Challenge 21 

Objective : To do a design iteration on the Chip Accelerator design 

Documentation : [Challenge 21.docx](https://github.com/user-attachments/files/20731336/Challenge.21.docx)
_________________________________________________________________________________________________________________________________________________________

Challenge 22 

Objective : Paper Summary on Neuromorphic Computing at Scale 

Documentation : [Challenge 22.docx](https://github.com/user-attachments/files/20732626/Challenge.22.docx)
_________________________________________________________________________________________________________________________________________________________

Challenge 25

Objective : To design, simulate, and benchmark a simple SPI interface using Verilog and Python via the cocotb co-simulation framework. The goal was to evaluate SPI functionality and analyze system-level performance metrics like latency and throughput.

Tools Used : 

LLM (ChatGpt).

IDE : (VSCode), (MYSYS MinGW 64).

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/20739347/Prompts.txt)

Step by Step on how I approached and learnt the Problem : [Challenge 25.docx](https://github.com/user-attachments/files/20739350/Challenge.25.docx)

Learning Outcomes : 

1. Designed a working SPI slave in Verilog.

2. Used cocotb to simulate signal-level communication with software.

3. Handled path and environment setup in Windows using MSYS2 and venv.

4. Measured performance metrics for a hardware communication protocol.

5. Gained experience with:

   a. iverilog, make, cocotb, GTKWave

   b. Virtual environments and pip management

   c. Debugging build tools and waveform timing
_________________________________________________________________________________________________________________________________________________________

Challenge 26 

Objective : Summary on the EETimes BrainChip Podcast.

Documentation : [Challenge 26.docx](https://github.com/user-attachments/files/20742854/Challenge.26.docx)
_________________________________________________________________________________________________________________________________________________________

Challenge 27 

Objective : The goal was to test a custom SPI slave module from Challenge 25, using Cocotb, ensure correctness through assertion-based checking, compare outputs with a software reference model, and evaluate latency and throughput performance.

Tools Used : 

LLM (ChatGpt).

IDE : (VSCode), (MYSYS MinGW 64).

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/20742982/Prompts.txt)

Step by Step on how I approached and learnt the Problem : [Challenge 27.docx](https://github.com/user-attachments/files/20742983/Challenge.27.docx)

Learning Outcomes : 

1. Understood the distinction between verification (correct implementation) and validation (correct intent).

2. Learned how to integrate Cocotb with Verilog designs in a portable environment (MSYS2 MinGW64).

3. Practiced constrained-random test generation and assertion-based checking.

4. Explored waveform debugging using GTKWave to inspect timing and signal propagation.

5. Gained experience in benchmarking hardware blocks by measuring simulation-based performance metrics.
_________________________________________________________________________________________________________________________________________________________

Challenge 28

Objective : To model a memristor based on the Biolek formulation and simulate its nonlinear I-V characteristics under sinusoidal input. A key goal is to visualize the pinched hysteresis loop that characterizes memristive behavior, especially under dynamic frequency variation.

Tools Used : 

LLM (ChatGpt).

IDE : (VSCode).

Prompts given : [Prompts.txt](https://github.com/user-attachments/files/20743699/Prompts.txt)

Step by Step on how I approached and learnt the Problem : [Challenge  28.docx](https://github.com/user-attachments/files/20743701/Challenge.28.docx)

Learning Outcomes : 

1. Gained knowledge on modeling nonlinear, state-dependent devices.

2. Understood the impact of input waveform frequency on memristive behavior.












