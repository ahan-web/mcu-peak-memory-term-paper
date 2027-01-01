# Algorithms Term Paper: Peak Memory on MCUs (KNOU 2026)

**One of ten valid execution orders reduced the calculated peak from 5,216 to 4,960 bytes.** In the seven-operator graph from Liberis and Lane, finishing the shorter branch first leaves a 256-byte result live when the longer branch starts. The other nine orders all peak at 5,216 bytes.

[Read the paper in Korean (PDF)](paper.pdf) · [Download PDF](https://github.com/ahan-web/mcu-peak-memory-term-paper/raw/refs/heads/main/paper.pdf) · Tables 2–4 give the tensor sizes, live sets and all ten orders. The calculation assumes one byte per element. It does not measure an MCU’s SRAM use, execution time or energy.

## How much space is left for a tile?

Mem(X) uses dynamic programming to choose an execution order. DORY divides tensors into tiles and moves them through the memory hierarchy. The paper proposes testing how much room remains for tiles after accounting for intermediate buffers still in use. The combined approach remains untested here.

A separate [host exercise on buffer lifetimes](https://github.com/ahan-web/hardware-aware-ai-design/blob/main/06-memory-evidence/README.md) uses synthetic records to show why two views of one allocation can inflate a sum of tensor sizes. Checking the actual peak on a device would also require observing allocations and releases during execution.
