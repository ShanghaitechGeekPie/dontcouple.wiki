As `Chisel3` needs concrete wire configuration and `scala` needs type information, simply a function itself cannot be used to be translated into a module. Therefore, we introduce the following class:

``` scala
case class FilterFunction[SRC_T <: Data, DST_T <: Data] (
  src: SRC_T, dst: DST_T, f: SRC_T => DST_T
)
```

Normally, you just need to write tuples like this, forget all about this class and use `<>` for composition:
``` scala
object Foo extends Dontcouple_Context {}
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