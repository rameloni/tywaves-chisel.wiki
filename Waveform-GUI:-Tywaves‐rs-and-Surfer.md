# Table of Contents
<!-- no toc -->
- [Waveform GUI](#waveform-gui)
  - [Tywaves-rs](#tywaves-rs)
    - [Tyvcd and Tyvcd builder](#tyvcd-and-tyvcd-builder)
    - [Hgldd documentation](#hgldd-documentation)
    - [Vcd rewrite](#vcd-rewrite)
  - [Reasons for a separate library](#reasons-for-a-separate-library)
- [Changes in Surfer](#changes-in-surfer)

# Waveform GUI

The waveform visualization covers a significant role in the project since it represents the part of interaction with the
user. There exist several open-source waveform viewers on the market, as explained in the 
[software architecture](https://github.com/rameloni/tywaves-chisel-demo/wiki/Tywaves-internals#tywaves-software-architecture) 
section, [Surfer](https://gitlab.com/surfer-project/surfer) was chosen as visualizer for the project since, unlike GTKWave,
it is built with a focus on extensibility, providing a more straightforward way to add new features.

In the following sections, I present a library for tywaves which Surfer can use to read and manipulate the debug
information emitted by the Chisel compiltion, and the changes in Surfer to support typed visualizations.

## Tywaves-rs
<!-- What tywaves rs is -->
Surfer is written in Rust, so I implemented [Tywaves-rs](https://github.com/rameloni/tywaves-rs), a Rust library to support
the tywaves project. The library implements internally 3 submodules: 

- `hgldd`: an api to parse multiple HGLDD files and convert them into a well-defined data structure in Rust using 
  [serde](https://serde.rs/). As an additional contribution, I tried to document HGLDD more clearly with rust doc.
- `tyvcd`: an internal IR to represent a full hierchical circuit with typed signals linked with the values from a trace 
  file, with a more efficient, more generic and more stable representation than HGLDD. It also contains a trait for
  creating TyVcd from other data structures ([`tyvcd::builder::GenericBuilder`](https://github.com/rameloni/tywaves-rs/blob/main/src/tyvcd/builder.rs)).
- `vcd_rewrite`: implements a VCD re-writer basing on the original hierarchical representation of the circtui. It converts 
  a VCD file with flattened signals into a new file with their values concatenated in a single signal following the
  hierarchy of the original circuit stored in TyVcd.

### Tyvcd and Tyvcd builder
<!-- Explain why tyvcd -->
The HGLDD format is neither under my direct control nor under the control of the surfer development team nor a stable 
standard (yet). Therefore, if surfer uses that representation directly, a change on it may break the viewer entirely, 
likely requiring significant changes. Having a more efficient, multithreaded intermediate representation is a better 
choice. Doing so allows decoupling Surfer from HGLDD, such that a change in HGLDD will not require significant changes
in Surfer nor Tyvcd but only in the parser and builder of tywaves-rs. 

<!-- the builder for a common trait to build tyvcd for compatibility to potentially other files than hgldd -->
The builder system offers a common trait (`GenericBuilder`) and a struct with generics (`TyVcdBuilder<T>`) to build tyvcd 
from multiple data structures. This supports the extension to future new input formats, not only HGLDD, while keeping 
the Surfer side unchanged.

```rust
/// Trait for a generic TyVcd builder.
pub trait GenericBuilder {
  fn build(&mut self) -> Result<()>;
  fn get_ref(&self) -> Option<&TyVcd>;
  fn get_copy(&self) -> Option<TyVcd>;
}

/// A concrete builder for the TyVcd object.
pub struct TyVcdBuilder<T> {
  // The input list of objects from which the TyVcd object will be built
  origin_list: Vec<T>,
  // The target TyVcd object
  tyvcd: Option<TyVcd>,
}

impl GenericBuilder for TyVcdBuilder<Hgldd> {
  // ... 
}
```

### Hgldd documentation

The HGLDD file format [does not have a formal specification](https://discourse.llvm.org/t/hgldd-format-description/77653/2?u=rameloni)
yet rather than the comments in the source code. Thus, this library tried to extract the information from the code and 
document it more clearly with rust doc. The documentation is available through documenting the [`Hgldd`](https://github.com/rameloni/tywaves-rs/blob/main/src/hgldd/spec.rs) 
struct itself. Here, an example of it:

![hgldd-doc](https://github.com/rameloni/tywaves-chisel-demo/assets/92363051/c1a6b4c8-30f2-4f42-bb0e-2f1a84628a90)

> It is not published in crates.io yet, but it can be compiled locally:
> ```bash
> git clone https://github.com/rameloni/tywaves-rs.git
> cd tywaves-rs
> cargo doc --open
> ```

### Vcd rewrite

The 3rd submodule in the library implements a VCD re-writer which concatenates all the flattened fields
of an aggregate signal from the source VCD into a single value.

For example, given the following aggregate in hgldd the resulting VCD file will be rewritten as follows:
```json 
{
  "var_name": "io",
  "value": {
    "opcode": "'{",
    "operands": [
      {"sig_name":"io_a"},
      {"sig_name":"io_b"},
      {"sig_name":"io_c"}
    ]
  },
}
```
| Original VCD                                                                                                                                | Rewritten VCD                                                       |
| :------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------ |
| <pre> $var wire 4 # io_a $end<br> $var wire 4 ! io_b $end<br> $var wire 1 & io_c $end<br> <br> #0<br> b0010 #<br> b1100 !<br> 1&<br> </pre> | <pre> $var wire 9 # io $end<br> <br> #0<br> b001011001 #<br> </pre> |
<!-- 
Original VCD:
```vcd

$var wire 4 # io_a $end
$var wire 4 ! io_b $end
$var wire 1 & io_c $end

#0
b0010 #
b1100 !
1&
```

Rewritten VCD:

```vcd
$var wire 9 # io $end

#0
b001011001 #
``` 
-->
<!-- This is because the internal workings of Surfer -->

## Reasons for a separate library
<!--
There are 3 reasons for creating a separate library and not implementing it directly in Surfer:
1. Decoupling: Surfer is a waveform viewer, and it should not be tied to a specific input format. By creating a separate
2. Stability: hgldd is not under my control, so a change in it may break the viewer entirely, leading to significant changes
-->
# Changes in [Surfer](https://gitlab.com/surfer-project/surfer)

Thanks to `tywaves-rs` the changes in Surfer are minimal. They imply only:
- The creation of a new translator [`TywavesTranslator`](https://gitlab.com/rameloni/surfer-tywaves-demo/-/blob/main/src/translation/tywaves_translator.rs?ref_type=heads) 
  implementing the `Translator` trait.
- The addition of a new CLI option to specify an hgldd path (both a file and a dir containing multiple hgldds).
