`SoManyMultiOp` is a helper object that generates a `ManyMultiOp` tree for the case that there's too many sub-operations for one `ManyMultiOp` to handle. It looks like:

``` scala
object SoManyMultiOp {
  def apply(
    op_group_size_max: Int,
    eles_in: List[SimpleOp],
    on_kick: () => Unit = () => (),
    on_done: () => Unit = () => ()
  ): MultiOp {
    // ...
  }
}
```

Different from the constructor of `MultiOp` or `ManyMultiOp`, an additional paramter as the first parameter `op_group_size_max` is the maximum number of sub-operations that a single `ManyMultiOp` will hold in the generated tree structure where the passed sub-operations are leaves where the nodes are `ManyMultiOp`'s. As there're so many sub-operations, a trade-off lies here that  we only make use of `ManyMultiOp` here to improve performance in frequency. Smaller `op_group_size_max` may help your performance at a cost of more clock cycles per kick-done (don't set it to one C-: ).

After construction, just treat the returned value as a `ManyMultiOp`.