As `Chisel3` needs concrete wire configuration and `scala` needs type information, simply a function itself cannot be used to be translated into a module. Therefore, we introduce the following class:

``` scala
case class FilterFunction[SRC_T <: Data, DST_T <: Data] (
  src: SRC_T, dst: DST_T, f: SRC_T => DST_T
)
```

Normally, you just need to write tuples like this, forget all about this class and use `<>` for composition:
``` scala
object Foo extends Dontcouple_Context {
  // ...
  val f1 = (SInt(32.W), SInt(32.W),
    (x: SInt) => {x * x - 35.S}
  )
  val f2 = (SInt(32.W), SInt(32.W),
    (x: SInt) => {x + 1.S}
  )
  val chain = f1 <> f2
  // ...
}
```

The composition result is actually not a `FilterFunction` but an ADT describing your filter chain. To get a module chain generator:

``` scala
object Foo extends Dontcouple_Context with Dontcouple_CombFilter_Context with Dontcouple_DecoupledFilter_Context {
  // ...
  val comb_gen = chain(GEN_COMB_FILTER)
  val decoupled_gen = chain(GEN_DECOUPLED_FILTER)
  // ...
}
```

... and a module:

``` scala
class Bar extends Module {
  // ...
  val comb_submodule = Module(comb_gen())
  val decoupled_submodule = Module(decoupled_gen())
  // ...
}
```