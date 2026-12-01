# TinyFIR tests

Both suites use [cocotb](https://docs.cocotb.org/en/stable/) and Icarus and run in the devcontainer. What each test covers is in the Verification section of [docs/design_doc.md](../docs/design_doc.md#verification).

## How to run

```sh
cd test && make clean && make     # 30 system tests, about 3 min
cd test/unit && make              # 16 unit tests, about 9 min
cd test/unit && make fir_mac      # one module
cd test && make WAVES=all         # dump the full hierarchy to tb.fst
```

`make` exits 0 even when tests fail. Look for `FAIL=0` in the summary or grep `results.xml` for `<failure`.

To run gatelevel simulation, first harden your project and copy `../runs/wokwi/results/final/verilog/gl/{your_module_name}.v` to `gate_level_netlist.v`.

Then run:

```sh
make -B GATES=yes
```

If you wish to save the waveform in VCD format instead of FST format, edit tb.v to use `$dumpfile("tb.vcd");` and then run:

```sh
make -B FST=
```

This will generate `tb.vcd` instead of `tb.fst`.

## How to view the waveform file

Using GTKWave

```sh
gtkwave tb.fst tb.gtkw
```

Using Surfer

```sh
surfer tb.fst
```
