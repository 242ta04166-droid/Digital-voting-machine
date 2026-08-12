# Digital Voting Machine Using Verilog HDL

## Overview

This project implements a Digital Voting Machine (DVM) using Verilog HDL. The system allows voting for three candidates and maintains a vote count for each candidate. Every valid vote increments the corresponding candidate's counter.

## Features

* Voting for three candidates
* Separate vote counters
* Synchronous operation using a clock
* Reset functionality
* Verilog HDL implementation
* Testbench verification

## Files

* `voting_machine.v` – Voting machine design
* `voting_machine_tb.v` – Testbench file
* `simulation_results.png` – Simulation waveform screenshot

## Inputs

* `clk` : Clock signal
* `rst` : Reset signal
* `vote_A` : Vote for Candidate A
* `vote_B` : Vote for Candidate B
* `vote_C` : Vote for Candidate C

## Outputs

* `count_A` : Total votes for Candidate A
* `count_B` : Total votes for Candidate B
* `count_C` : Total votes for Candidate C

## Working Principle

1. System starts with all vote counts at zero.
2. When a vote signal is asserted, the corresponding candidate's count increases.
3. Multiple votes are accumulated over time.
4. Reset clears all vote counts.

## Tools Used

* Verilog HDL
* ModelSim
* Icarus Verilog
* GTKWave

## Simulation Procedure

1. Compile the Verilog files.
2. Run the simulation.
3. Open the waveform viewer.
4. Verify vote counting functionality.

## Applications

* Electronic Voting Machines
* Student Elections
* Polling Systems
* FPGA-Based Embedded Systems
* Digital Counting Applications

## Results

The Digital Voting Machine correctly counts votes for each candidate and updates the results in real time during simulation.

## Author

Akula Rajini Yadav

B.Tech – Electronics and Communication Engineering (ECE)
