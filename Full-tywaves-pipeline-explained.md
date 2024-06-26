# Table of Contents
<!-- no toc -->
- [Flow diagram of tywaves](#flow-diagram-of-tywaves)
  - [Sequence diagram of Chisel side](#sequence-diagram-of-chisel-side)
  - [Sequence diagram of CIRCT side](#sequence-diagram-of-circt-side)
  - [Sequence diagram of Surfer and Tywaves-rs side](#sequence-diagram-of-surfer-and-tywaves-rs-side)
  - [Class diagrams of data structures in Tywaves-rs](#class-diagrams-of-data-structures-in-tywaves-rs)

# Flow diagram of tywaves

The following section contains some UML diagrams showing some details of the internal execution and data structures in Tywaves.

- Fig. 1: Sequence diagram highlighting the steps in Chisel + when it calls to CIRCT, Verilator, Surfer
- Fig. 2: Sequence diagram highlighting the steps in CIRCT: TODO
- Fig. 3: Sequence diagram highlighting the loading and translation phase of typed waveforms given an input trace and hgldd directory
- Fig. 4: Class diagram of the hgldd module in Tywaves-rs
- Fig. 5: Class diagram of the tyvcd module in Tywaves-rs

## Sequence diagram of Chisel side

Here the portion of sequence diagram highlighting the steps in Chisel.

<!-- ![TywavesSimulator_simulate](https://github.com/rameloni/tywaves-chisel-demo/assets/92363051/c68ae8c4-9c5a-4dfd-8baf-c498dbdc0273) | -->

| ![tywaves-chisel-seq](https://github.com/rameloni/tywaves-chisel-demo/assets/92363051/b0f1e977-333f-4aa7-8681-b51a321b8966)|
| :--------------------------------------------------------------------------------------------------------------------------------- |
| Fig. 1: Sequence diagram highlighting the steps in Chisel + when it calls to CIRCT, Verilator, Surfer                              |

## Sequence diagram of CIRCT side
Here the portion of sequence diagram highlighting the steps in CIRCT.

## Sequence diagram of Surfer and Tywaves-rs side

Here the portion of sequence diagram highlighting the steps in the viewer.

| ![tywaves-rs](https://github.com/rameloni/tywaves-chisel-demo/assets/92363051/24053c63-e237-4b3e-b597-dfedf4a6ac1e)                 |
| :---------------------------------------------------------------------------------------------------------------------------------- |
| Fig. 3: Sequence diagram highlighting the loading and translation phase of typed waveforms given an input trace and hgldd directory |

## Class diagrams of data structures in Tywaves-rs

| ![tywaves-rs-hgldd](https://github.com/rameloni/tywaves-chisel-demo/assets/92363051/da89b37b-ccca-4af5-ba37-5a9fd9e56c60) |
| :------------------------------------------------------------------------------------------------------------------------ |
| Fig. 4: Class diagram of the hgldd module in Tywaves-rs                                                                   |


| ![tywaves-rs-tyvcd](https://github.com/rameloni/tywaves-chisel-demo/assets/92363051/9d997f8e-0ea6-4bad-bf3f-5c8738346892) |
| :------------------------------------------------------------------------------------------------------------------------ |
| Fig. 5: Class diagram of the tyvcd module in Tywaves-rs                                                                   |


