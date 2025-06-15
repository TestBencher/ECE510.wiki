Challenge 4!

Recreate the Silicon Brain Research paper.

[Challenge 4 Source Codes.txt](https://github.com/user-attachments/files/19576577/Challenge.4.Source.Codes.txt)


The above text file contains the source codes that were created and tested in EDA playground.

Challenge 5!

Pick 3 different Python programs/workloads and compile the code into Python Bytecode.

[cnn_bytecode.txt](https://github.com/user-attachments/files/19593399/cnn_bytecode.txt)
[matrix_mult_bytecode.txt](https://github.com/user-attachments/files/19593401/matrix_mult_bytecode.txt)
[tsp_bytecode.txt](https://github.com/user-attachments/files/19593414/tsp_bytecode.txt)

The programs chosen were Matrix Multiplication, Travelling salesman Problem and Convolutional Neural Network and above are the byte codes in .txt format. 

Challenge 6!

Implement a simple perceptron with two inputs and train it to perform NAND and XOR operations. 

NAND gate : [Perceptron_NAND.txt](https://github.com/user-attachments/files/19746108/Perceptron_NAND.txt)

XOR gate :  [Perceptron_XOR.txt](https://github.com/user-attachments/files/19746131/Perceptron_XOR.txt)

Challenge 7!

Plot the above results as a graph. 

NAND gate : 
![nand_mlp_decision_boundary](https://github.com/user-attachments/assets/1742f667-e726-4e5b-babd-8fc8f5afc289)

XOR gate : 
![xor_mlp_decision_boundary](https://github.com/user-attachments/assets/4dd1d5d9-12c3-4de0-8e76-9233fc93d343)

Challenge 8!

1. Implement a multi-layer feed-forward perceptron network. The network should have two input neurons, two hidden neurons, and one output neuron.
2. Implement the backpropagation algorithm to train your network to solve the XOR logical function.

MLP : ![mlp_5gates](https://github.com/user-attachments/assets/521b0a40-5afa-4238-98da-15e682155ea5)

Challenge 9!


Challenge 10!

To learn about the “computational bottlenecks” in the frozen laze code. 

[SV Code.txt](https://github.com/user-attachments/files/19996188/SV.Code.txt)

Challenge 11!

To optimize the Frozen Lake code from challenege 10 for a GPU and then compare the pure python code and the GPU optimized code.

[Frozen Lake (CPU).txt](https://github.com/user-attachments/files/19996194/Frozen.Lake.CPU.txt)

[Frozen Lake (GPU).txt](https://github.com/user-attachments/files/19996200/Frozen.Lake.GPU.txt)

Challenge 12!

Implement a toy co-design example, such as the Q-value update in hardware.

[Toy Example.txt](https://github.com/user-attachments/files/20306900/Toy.Example.txt)

Challenge 13!

[SAXPY CUDA code.txt](https://github.com/user-attachments/files/20343882/SAXPY.CUDA.code.txt)

[Graph Plot.txt](https://github.com/user-attachments/files/20343921/Graph.Plot.txt)

1. Set up a CUDA development environment
2. Modify and profile an existing SAXPY kernel
3. Visualize performance vs. problem size
4. Understand the impact of data size scaling on GPU compute

![saxpy_benchmark_plot](https://github.com/user-attachments/assets/2e6a1b35-8d75-4413-9b31-ad1a571993ea)
![saxpy_detailed_plot](https://github.com/user-attachments/assets/e777db79-6ac2-43b0-b71f-5d4c71ef9aeb)

Challenge 14!

Write a CUDA kernel that computes the Fibonacci sequence for N numbers (e.g., N = 220 )
Compare a simple sequential implementation with your CUDA implementation.

[Fibonacci (GPU).txt](https://github.com/user-attachments/files/20348315/Fibonacci.GPU.txt)

[Fibonacci (CPU).txt](https://github.com/user-attachments/files/20348323/Fibonacci.CPU.txt)

Challenge 15!

Implement and simulate a hardware module in Verilog that performs a core computation from previous challenges - I have chosen the Q update Logic.

[PyRTL code.txt](https://github.com/user-attachments/files/20376038/PyRTL.code.txt)

The above code is for generating a verilog module that can be used for testing and simulation. 

[Verilog Module.txt](https://github.com/user-attachments/files/20376146/Verilog.Module.txt)

The above code is the generated verilog module. 

[Testbench.txt](https://github.com/user-attachments/files/20376152/Testbench.txt)

The above code is the testbench for the 

Challenge 16!

Benchmark a  feedforward neural network (FFNN) implemented in: 1.Raw CUDA (via Numba in Python) 2.PyTorch (with CUDA backend). Then compare performance across varying input sizes.

Test 1 : Simpler Kernels and Less Batch size codes : 

[Pytorch benchmark code.txt](https://github.com/user-attachments/files/20716406/Pytorch.benchmark.code.txt)

[Cuda benchmark code.txt](https://github.com/user-attachments/files/20716432/Cuda.benchmark.code.txt)

The above codes uses : Input: 4 features, Hidden layer: 5 neurons (ReLU activation), Output layer: 1 neuron. The batch size is [10, 100, 1000, 5000, 10000]

Graph : 

![Smaller Kernels](https://github.com/user-attachments/assets/171ed6b1-8b04-4bc7-9976-32d1e8896848)

Test 2 : Larger batch sizes and deeper network : 

[Pytorch Larger  kernel.txt](https://github.com/user-attachments/files/20716808/Pytorch.Larger.kernel.txt)

[CUDA Larger  kernel.txt](https://github.com/user-attachments/files/20716814/CUDA.Larger.kernel.txt)

The above codes uses : Input: 4 features, Hidden layer: 5 neurons (ReLU activation), Output layer: 1 neuron. The batch size however is [10000, 50000, 100000, 200000]

Graph : 

![Larger Batch Size and Deeper Network](https://github.com/user-attachments/assets/553a35ce-f865-469d-a968-d5ce1bb85566)

Challenge 17! 

Implement and benchmark Bubble Sort on a Systolic Array, and analyze performance vs input size. 

[Systolic bubble sort.txt](https://github.com/user-attachments/files/20719120/Systolic.bubble.sort.txt)

The above code implements a systolic bubble sort.  

![Graph](https://github.com/user-attachments/assets/7fa3f770-0fed-44a3-9f8a-2b655e3e7e93)

Challenge 18!  

Transform a high-level HW design (from Challenge #15) into a physical FPGA design using Vivado, and estimate its throughput.

[Challenge 18.txt](https://github.com/user-attachments/files/20721103/Challenge.18.txt)

The above code is the design module. 

[Testbench code.txt](https://github.com/user-attachments/files/20721113/Testbench.code.txt)

The above code is the testbench code used for behavioral simulation.

![Timing Summary](https://github.com/user-attachments/assets/da355b96-0d02-40e1-a73e-94cba4c709fc)

The above image is the timing summary after running behavioral simulation. The Qnew value is around 600 (truncated and rounded down) on the console log. 
From the waveform viewer we can calculate the Qnew value as Qnew = 0.5+0.1×(1+0.9×0.6−0.5)≈0.5+0.1×(1.04)=0.604⇒604(After scaling). This implies that the values are roughly equal. 

Challenge 19! 

Implement a behavioral model of a binary Leaky Integrate-and-Fire (LIF) neuron in Verilog and simulate its dynamics in response to different input scenarios.

[LIF.txt](https://github.com/user-attachments/files/20722210/LIF.txt)

The above code implements a binary Leaky Integrate and Fire neuron in Verilog.

[tb_LIF.txt](https://github.com/user-attachments/files/20722231/tb_LIF.txt)

The above code is the testbench for the binary leaky integrate and fire neuron implementation with 4 test cases. 

![LIF ](https://github.com/user-attachments/assets/bd504883-d27d-4f0b-bacc-667d026f8878)

The console log outputs the values for these 4 test cases from the testbench 

1. Constant sub-threshold input
2. Gradual accumulation to threshold
3. Leakage with no input
4. Strong input causing immediate spike

Challenge 20!

Simulate a 4×4 resistive crossbar to demonstrate analog matrix-vector multiplication using Ohm’s and Kirchhoff’s laws. Verify output currents represent dot products between a fixed resistor matrix and an input voltage vector.

[Crossbar.txt](https://github.com/user-attachments/files/20730527/Crossbar.txt)

The above code is SPICE code that implements a 4 x 4 resistive crossbar 

![NgSpice Output](https://github.com/user-attachments/assets/26cf9e57-34fb-45d3-b6cb-cbe55911cbf3)

The above is the generated output using NGSpice 

Challenge 21!

The documentation can be found in the documentation page.

Challenge 22!

The documentation can be found in the documentation page.

Challenge 25!

To design, simulate, and benchmark a simple SPI interface using Verilog and Python via the cocotb co-simulation framework. The goal was to evaluate SPI functionality and analyze system-level performance metrics like latency and throughput.

[Spi_test.txt](https://github.com/user-attachments/files/20739294/Spi_test.txt)

The above code is the python code for the coctb + verilog co simulation.

[Spi_test.txt](https://github.com/user-attachments/files/20739306/Spi_test.txt)

The above code is the verilog module. 

![Cocotb+Verilog ](https://github.com/user-attachments/assets/1a04cdc8-c81d-4045-9b0c-a44d332f80cf)

The output on MYSYS2 console showing the the received data as 0x3C.

![Spi throughput and Latency](https://github.com/user-attachments/assets/a35e9282-403c-4336-b5f7-6ab9e8758f60)

This console log screenshot shows the output along with the throughput and latency calculated.

Challenge 26!

Summary on the EETimes BrainChip Podcast

The documentation is on the documentation page.

Challenge 27!

The goal was to test a custom SPI slave module from Challenge 25, using Cocotb, ensure correctness through assertion-based checking, compare outputs with a software reference model, and evaluate latency and throughput performance.

[Spi_test.txt](https://github.com/user-attachments/files/20742986/Spi_test.txt)

The above code is the python code for SPI functionality test using cocotb.

[Spi_test.txt](https://github.com/user-attachments/files/20742989/Spi_test.txt)

The above code is the verilog code where SPI acts as a slave.

![Challenge27](https://github.com/user-attachments/assets/2bd73dff-280e-4d24-90a1-b935fe5a6bc9)

The output of the 20 test cases on the console log.

![Challenge 27](https://github.com/user-attachments/assets/b28ce193-0267-4dc5-a80d-2c86de22eb7c)

The output on the waveform viewer using gtkwave.

Challenge 28!

To model a memristor based on the Biolek formulation and simulate its nonlinear I-V characteristics under sinusoidal input. A key goal is to visualize the pinched hysteresis loop that characterizes memristive behavior, especially under dynamic frequency variation.

[Memristor.txt](https://github.com/user-attachments/files/20743729/Memristor.txt)

The above code plots the memristor IV hysteresis curve.

![Memristor Hysteresis](https://github.com/user-attachments/assets/06e44084-aece-4d20-8a73-74873a3bb0e5)

This is the plot of the graph at dynamic frequency ranges.



