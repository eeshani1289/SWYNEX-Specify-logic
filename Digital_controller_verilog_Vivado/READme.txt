1. DESIGN OVERVIEW

Based on the given practice data, the output `y` becomes HIGH (1) only when all the following conditions are satisfied:

- Reset is LOW (0).
- Enable is HIGH (1).
- Input A is HIGH (1).
- Input B is HIGH (1).

Boolean Expression:

 y = NOT reset AND enable AND input_a AND input_b

 2. PROJECT FILES

The project consists of the following four files:

- digital_controller.v: Contains the main Verilog module that implements the digital controller.
- tb_digital_controller.v: Includes the testbench required to verify the design through simulation.
- truth_table.csv: Stores the expected outputs for all 16 possible combinations of the four binary inputs.
- vivado_instructions.txt: Provides the procedure for creating and executing the project in Xilinx Vivado.

 3. CLOCK AND RESET CONFIGURATION

Since the provided CSV data does not specify any clock or reset conditions, the following assumptions are considered for implementation:

- The output `y` is stored in a register and changes at the positive edge of the clock.
- Reset is active-HIGH and operates synchronously.
- Whenever reset is 1 at a rising clock edge, the output is forced to 0.
- When reset is 0, the output is determined by the AND operation of enable, input A, and input B.
- A clock period of 10 ns is used in the testbench for simulation purposes.

 4. SIMULATION AND VERIFICATION

The testbench is designed to verify the correct operation of the digital controller through the following checks:

- Verification of synchronous reset functionality.
- Testing all 16 possible combinations of the four binary inputs.
- Checking whether the registered output remains unchanged between consecutive rising clock edges.

Expected Simulation Result:

`ALL TESTS PASSED`

This message indicates that the design has successfully passed all the testbench checks.

 5. DESIGN LIMITATIONS

The Verilog module is designed to process only binary digital inputs (0 and 1). It does not handle CSV data validation, such as detecting empty text fields or identifying invalid numerical values like 2.

Such input validation must be performed separately using software or a data-processing program.

This project is intended for educational purposes and is verified through simulation. It does not include actual hardware implementation, physical board testing, or timing closure verification.