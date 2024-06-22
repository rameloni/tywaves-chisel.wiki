# Table of Contents
<!-- no toc -->
- [Changes in Chisel: generating the tywaves annotation for FIRRTL](#changes-in-chisel-generating-the-tywaves-annotation-for-firrtl)
  - [From Chisel to Firrtl](#from-chisel-to-firrtl)
  - [PhaseManager and Phases executed](#phasemanager-and-phases-executed)
  - [Updated phases to include source language type information](#updated-phases-to-include-source-language-type-information)
  - [Tywaves Annotation: types and constructor parameters](#tywaves-annotation-types-and-constructor-parameters)

# Changes in Chisel: generating the tywaves annotation for FIRRTL

As shown in the
[Chisel simulation pipeline](https://github.com/rameloni/tywaves-chisel-demo/wiki/Tywaves-internals#chisel-simulation-pipeline) 
section, a circuit needs be compiled to Verilog in order to be simulated. This compilation process consists of **two main steps**:

- Chisel elaboration: the Chisel code is executed and elaborated to an equivalent firrtl circuit (flexible intermediate representation).
- Firrtl compilation: the firrtl circuit is lowered to Verilog by firtool.

Thus, the missing debug information must be first generated during the first step, emitted together with firrtl and 
propagated further through `firtool`.

This section focuses on the **Chisel elaboration step**. First, a short analysis of the process to 
[get firrtl from chisel](#from-chisel-to-firrtl) is presented. Secondly, the 
[phases and phase manager](#phasemanager-and-phases-executed), core engine for the transformation, are explained. 
Finally, an [updated phase pipeline](#updated-phases-to-include-source-language-type-information) is proposed for the 
emission of the Chisel type information [encoded in firrtl in the form of an annotation](#tywaves-annotation-types-and-constructor-parameters).

## From Chisel to Firrtl

The translation to firrtl is managed within the Chisel library by 
[`ChiselStage`](https://github.com/chipsalliance/chisel/blob/00c7a6288386b237be45fe471e67d9b9cc3192a4/src/main/scala/circt/stage/ChiselStage.scala#L14-L18), 
which acts as an entry point and bridge between Chisel and the CIRCT/MLIR compiler.
Specifically, this component is responsible for analyzing and preparing the source scala code for firrtl-verilog compilation.
Internally, before calling firtool, `ChiselStage` **executes several steps**
(or [`Phase`s](https://github.com/chipsalliance/chisel/blob/00c7a6288386b237be45fe471e67d9b9cc3192a4/firrtl/src/main/scala/firrtl/options/Phase.scala#L163-L169)) 
to elaborate Chisel source to firrtl.
These phases are handled by the 
[`PhaseManager`](https://github.com/chipsalliance/chisel/blob/00c7a6288386b237be45fe471e67d9b9cc3192a4/firrtl/src/main/scala/firrtl/options/DependencyManager.scala#L437-L448),
which is responsible for storing, executing, and checking the dependencies and order between multiple elaboration steps.

The elaboration process is driven by the **annotation-transformation mechanism**, where the annotations are scala case classes
storing generic information for the compiler within Chisel. <!-- Each phase receives a sequence of annotations and returns a new transformed sequence for the next phase.--> 
Each phase implements mathematical transformation of a sequence of annotations as shown in Fig. 1.

| ![Mathematical transform of the phase trait](https://github.com/rameloni/tywaves-chisel-demo/assets/92363051/0f97e47e-7354-43aa-b871-756689368108) |
| :------------------------------------------------------------------------------------------------------------------------------------------------- |
| Fig. 1 - Mathematical transformation implemented by the phase trait: `transform(A) -> A'`                                                          |

ChiselStage implements an `execute` method which is used to run the full compilation process from scala.
The method does 3 main operations:

1. It first collects a set of input string arguments (CLI-like) and converts them to the corresponding annotation case classes;
2. Then, it checks the validity of the sequence, if so the phases are guaranteed to succeed;
3. Finally, it executes a sequence of transformation on those annotations through the phase manager.
 
The snippet below shows an example of calling this function to generate Verilog where the argument `--target` specifies 
the target language and 
[`ChiselGeneratorAnnotation`](https://github.com/chipsalliance/chisel/blob/00c7a6288386b237be45fe471e67d9b9cc3192a4/src/main/scala/chisel3/stage/ChiselAnnotations.scala#L216-L224) 
is used to pass the circuit to the underlying compiler.

```scala
val chiselStage = new circt.stage.ChiselStage
val target = "verilog" // OPTIONS: --target {chirrtl|firrtl|hw|verilog|systemverilog}

chiselStage.execute(
    // CLI-like arguments
    args = Array("--target", target),
    // Annotations
    annotations = Seq(chisel3.stage.ChiselGeneratorAnnotation(() => new MyChiselModule()))
)
```

## PhaseManager and Phases executed

The `PhaseManager` executes is the core of the elaboration since it performs the transformations.

In the sequence of phases specified by ChiselStage there are 2 phases of particular interest for the translation to firrtl:
the [`Elaborate`](https://github.com/chipsalliance/chisel/blob/00c7a6288386b237be45fe471e67d9b9cc3192a4/src/main/scala/chisel3/stage/phases/Elaborate.scala#L23-L25) 
and [`Convert`](https://github.com/chipsalliance/chisel/blob/00c7a6288386b237be45fe471e67d9b9cc3192a4/src/main/scala/chisel3/stage/phases/Convert.scala#L13-L18) 
phases. The body of a module is executed and elaborated into a circuit hardware graph (stored in
a [`ChiselCircuitAnnotation`](https://github.com/chipsalliance/chisel/blob/00c7a6288386b237be45fe471e67d9b9cc3192a4/src/main/scala/chisel3/stage/ChiselAnnotations.scala#L267-L275))
which is subsequently converted into a firrtl hardware graph (stored in a 
[`FirrtlCircuitAnnotation`](https://github.com/chipsalliance/chisel/blob/00c7a6288386b237be45fe471e67d9b9cc3192a4/firrtl/src/main/scala/firrtl/stage/FirrtlAnnotations.scala#L73-L87)).
This output firrtl representation is finally passed to the firtool through the 
[`CIRCT`](https://github.com/chipsalliance/chisel/blob/00c7a6288386b237be45fe471e67d9b9cc3192a4/src/main/scala/circt/stage/phases/CIRCT.scala#L124-L125) 
phase.

Currently, this pipeline does not support the generation of "chisel" debug information. Indeed, during the convert phase, 
any additional non-relevant information for a firrtl representation is skipped, such as the scala type information.

| ![Phase manager and phases executed](https://github.com/rameloni/tywaves-chisel-demo/assets/92363051/484a5a44-a6e8-4645-b619-2cc49a00b86d) |
| :----------------------------------------------------------------------------------------------------------------------------------------- |
| Fig. 2 - Highlighting the phases responsible for the transformation from Chisel to firrtl in the PhaseManager                              |


## Updated phases to include source language type information

With the pipeline above, the firtool would have only the information intrisic to a firrtl representation, missing details
about the source language that generated it. [Firrtl](https://github.com/chipsalliance/chisel/tree/main/firrtl) 
is an intermediate representation (IR) used to standardize circuits produced by Chisel. 
Although firrtl is able to preserve the structure of a circuit and signal hierarchies, 
it cannot express or associate its elements with original Scala types. For instance, user defined bundles are always 
converted to anonymous bundles, making difficult their identification.
This limitation arises because firrtl is generated once the scala meta-programming is executed, and there is no support 
for reconstructing it from firrtl.
For more information about firrtl, please refer to its [specification](https://github.com/chipsalliance/firrtl-spec/releases/latest/download/spec.pdf).

Therefore, the type information needs to be passed to firrtl without changing the behaviour while keeping compatibility 
with the existing pipeline. 

In order to do so, I propose the following update to the existing phase manager of figure 2. 
A new phase, `AddTywavesAnnotation` (figure 3), is added to the pipeline between the `Elaborate` and `Convert` phases.
It parses the circuit graph emitted by the elaborate phase and annotates each component with its respective type
information stored in the form of a [FIRRTL annotation](https://circt.llvm.org/docs/Dialects/FIRRTL/FIRRTLAnnotations/).
The FIRRTL annotations are a mechanism to associate arbitrary metadata with zero or more target objects (i.e. signals,
modules etc...) of a firrtl circuit. The resulting scala annotation to encode the extra debug information is the 
[`TywavesAnnotation`](https://github.com/rameloni/chisel/blob/01492c0343a5056fcf09c2a961a6c59753922803/core/src/main/scala/chisel3/tywaves/TywavesAnnotation.scala#L38-L45) 
case class reported below. The type name and fields of constructor parameters are implemented as strings in order to 
cover any possible type. In addition the annotation is declared as private to keep its usage internal only, since it is 
something that the compiler should automatically generate and not the user.

```scala
case class ClassParam(name: String, typeName: String, value: Option[String])

private[chisel3] case class TywavesAnnotation[T <: IsMember](
  target:   T,
  typeName: String,
  // encode params as an option so if the class has no parameters, there is no field in the FIRRTL
  params: Option[Seq[ClassParam]])
    extends SingleTargetAnnotation[T] {
  def duplicate(n: T) = this.copy(n)
}
```

The annotated circuit is then passed to the `Convert` phase which will serialize the `TywavesAnnotation` to a JSON string
during the conversion to firrtl. **From here the firtool can consume it and operate specific debug transformations.**

| ![Phase manager and phases updated](https://github.com/rameloni/tywaves-chisel-demo/assets/92363051/83ca44c0-0a0e-4d43-ab76-babe3b1b8a3a) |
| :---------------------------------------------------------------------------------------------------------------------------------------- |
| Fig. 3 - The updated PhaseManager for passing type information to firtool                                                                 |

The only drawback of annotations is that they must be supported by all firrtl compilers, this means that if an 
annotation is present in a firrtl output, the firrtl compiler used must handle it or abort. So, if other compilers of 
firrtl are used, they may not work properly. However, I proposed and implemented 
[updates](https://github.com/rameloni/tywaves-chisel-demo/wiki/Changes-in-CIRCT) of `firtool` to handle that.

Finally, in the updated phase pipeline this information is generated only when a debug flag is set, indicating that the circuit 
should be elaborated in a "debug compilation mode". In fact, debug information is not always necessary, for instance, when 
the logic is compiled for synthesis. Hence, this addition will not affect the compilation time if the flag is not set.

## Tywaves Annotation: types and constructor parameters

The `TywavesAnnotation` stores the [type and constructor parameters](https://github.com/rameloni/tywaves-chisel-demo/wiki/What-is-considered-a-chisel-type-in-Tywaves%3F) 
of a Chisel component. Here an example of its serialization to JSON:

```json
{
  "class":"chisel3.tywaves.TywavesAnnotation",
  "target":"~MyModule|MyModule",
  "typeName":"MyModule"
},


{
  "class":"chisel3.tywaves.TywavesAnnotation",
  "target":"~MyModule|MyModule>inBundle",
  "typeName":"IO[MyBundle]",
  "params":[
    {
      "name":"size",
      "typeName":"Int",
      "value":"10"
    }
  ]
},


{
  "class":"chisel3.tywaves.TywavesAnnotation",
  "target":"~MyModule|MyModule>wireBundle.a",
  "typeName":"Wire[Bool]"
},


{
  "class":"chisel3.tywaves.TywavesAnnotation",
  "target":"~MyModule|MyModule>outBundle.a",
  "typeName":"IO[SInt<9>]"
},
```