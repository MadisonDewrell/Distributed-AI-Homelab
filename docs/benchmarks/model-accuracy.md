# Local LLM Accuracy Evaluation

## 1. Objective

Evaluation of the technical reliability of locally hosted
language models for engineering and mathematical tasks.

## 2. Evaluation Categories

- FPGA architecture
- Digital logic
- Differential equations
- Verilog generation
- Computer hardware knowledge
- Instruction following

## 3. Preliminary Findings

### Qwen3 8B

- High generation throughput.
- Incorrect technical claims during hardware and
  matrix multiplication discussions.
- Unreliable interpretation of terminal commands.

### Qwen3 14B

- Improved technical explanations.
- Correct solution to the differential equation test.
- Generated Verilog with an incorrect reset
  implementation and invalid binary literals.

### Qwen3 30B-A3B

- Correct solution to the differential equation test.
- Improved Verilog implementation.
- Incorrect systolic array data flow and timing.
- Incorrect claims concerning the RX 9070 XT.
- Correct theoretical FPGA throughput calculation.

## 4. Conclusions

Model size alone does not guarantee technical accuracy.

Generated engineering explanations and source code
require independent verification before practical use.

The preliminary results motivate the development of
a verification layer within STELLA.

## 5. Proposed Verification Methods

- Mathematical computation using Python
- Verilog compilation and simulation
- Automated testbenches
- Technical documentation retrieval
- External information retrieval
- Model routing based on task requirements

## 6. Limitations

There was no standerized rubric. 

Generated Verilog was reviewed manually and was
not compiled or simulated during these tests.

Future evaluations will incorporate reproducible
test cases and automated correctness checks.