# Hamming(7,4) Codec in SystemVerilog

[Open the interactive lab](https://thinh-2149.github.io/systemverilog-hamming-7-4/)

Even parity is stored at one-based positions 1, 2 and 4. A nonzero syndrome identifies the bit to flip under the single-error assumption. This is SEC only; do not use it to classify double-bit errors.

## Reproduce

Run from this project directory. Fixtures contain 128 input and expected-output cases.

```sh
iverilog -g2012 -s test -o simulation rtl.sv test.sv
vvp simulation
yosys -p 'read_verilog -sv rtl.sv; synth -top circuit; check -assert; stat'
```

The testbench produces trace.vcd and trace.tsv. Run the simulator first, then run `node build.cjs` and open `dist/index.html` to view the lab with its recorded RTL samples. Opening `lab.html` directly enables the browser model for local use.
