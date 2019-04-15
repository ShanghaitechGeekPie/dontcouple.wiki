As we're using FPGA, it's hard to imagine just doing things in a serial manner. That is, we need something to manage many different operations in a uniformed way.

First of all, the following trait what operation can be managed with the facilities we'll mention (you may need this for your customized managed operation):

``` scala
trait SimpleOp {
  val on_kick: () => Unit
  val on_done: () => Unit
  def kick(): Unit
  def apply(): Unit
  def copy_but_on_kick(new_on_kick: () => Unit): SimpleOp
  def copy_but_on_done(new_on_done: () => Unit): SimpleOp
}
```

For the time being, we have the following stuffs to manage your `SimpleOp`'s:

1. [MultiOp](./MultiOp)
1. [ManyMultiOp](./ManyMultiOp)
1. [SoManyMultiOp](./SoManyMultiOp)