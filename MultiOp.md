`MultiOp` has the following form:

``` scala
class MultiOp(
  eles_in: List[SimpleOp],
  val on_kick: () => Unit = () => (),
  val on_done: () => Unit = () => ()
) extends SimpleOp {
  // ...
}
```

Notice that `MultiOp` is itself a `SimpleOp` that can be managed with it.

For example, if you're going to initialize your module with external parameters:
``` scala
val recv_a: DecoupledRX[T1] = // ...
val recv_b: DecoupledRX[T2] = // ...
val recv_c: DecoupledRX[T3] = // ...
val recv_params = new MultiOp(
  recv_a :: recv_b :: recv_c :: Nil,
  on_done = () => {
    state := // ...
  }
)
```

If your want do state transferring or somewhat, maybe you want to use `on_done` in the `MultiOp` instead of that of  the sub-operations. ~~`MultiOp` won't have any effect on the sub-operations passed to it, you may re-use them as you like. Be careful that the `on_done` of the sub-ops should not refer to themselves or other managed sub-ops, this will lead to unpredictable consequences.~~ **Bugs have been met that unrelated assignment to unused managed operations with sub-ops coming with `on_done` leads to unpredictable behaviour!**

There's one thing you should know when using `MultiOp`: For a small number of sub-operations, it's not a must to use many registers for the done check so we use a combinational block here. If you find your design's working frequency is bad, consider [ManyMultiOp](./ManyMultiOp).