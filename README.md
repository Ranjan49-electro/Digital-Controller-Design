# VLSI Design Internship — Task 01: Specify Logic

## Deliverables
- `truth-table.csv` — complete 16-row truth table for reset, enable, input_a, and input_b.
- `working-output.csv` — supplied practice records with calculated output, validation status, and comparison against expected_output.
- `validation-results.csv` — three documented validation cases with inputs, expected/observed results, and evidence.
- `completed-validation-template.csv` — completed version of the supplied validation template.
- `assumptions.txt` — clock, reset, and input assumptions.
- `validation-evidence.txt` — concise validation record.
- `original_inputs/` — unchanged copies of the three supplied CSV inputs.
- `Task01_Report.pdf` — project report.

## Logic specification
For valid binary inputs:
- If `reset = 1`, output is 0.
- Otherwise, `output = enable AND input_a AND input_b`.

Boolean form: `Y = NOT(reset) AND enable AND input_a AND input_b`.

## Clock and reset assumptions
The supplied CSV has no clock field. For this specification, inputs are assumed to be sampled on the rising edge of `clk`, and the output is treated as registered. Reset is assumed active-high and synchronous, with priority over enable and data inputs. Clock frequency and timing constraints are not specified in the supplied documents.

## Input assumptions and limitations
The supplied practice records use binary values (0 or 1). The two additional negative validation cases use synthetic inputs: a missing input and a non-binary value. For these added cases, the documented validation policy is to reject the input and assign safe output 0. This policy is an extra assumption for validation; it is not defined by the original practice dataset.

## Workflow
1. Preserve the original supplied CSV files.
2. Read the practice data and data dictionary.
3. Specify the Boolean rule and clock/reset assumptions.
4. Generate the exhaustive truth table for the four binary inputs (2^4 = 16 combinations).
5. Compare the specified logic against all 16 supplied expected outputs.
6. Complete the validation template with a normal case, a missing-input case, and a constraint-violation case.
7. Review the report and evidence files.

## Validation summary
- V01 normal valid input: expected 1, observed 1 — PASS.
- V02 missing input_b: expected 0, observed 0 — PASS under the added safe-default validation assumption.
- V03 input_a=2: expected 0, observed 0 — PASS under the added binary-input constraint and safe-default assumption.

## Important scope note
This submission specifies and checks Boolean behavior against the supplied practice cases. It does not include a Python model, RTL/Verilog implementation, logic synthesis, gate-level simulation, or physical hardware timing verification.
