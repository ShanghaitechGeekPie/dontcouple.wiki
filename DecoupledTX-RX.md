`DecoupledTX/RX` is an abstraction of the send/recv operation on a single `DecoupledIO` interface.

## Construction

The constructors look like this:
``` scala
class DecoupledTX[T <: Data](
  s: DecoupledIO[T],
  on_kick: () => Unit = () => (),
  on_done: () => Unit = () => ()
)
class DecoupledRX[T <: Data](
  m: DecoupledIO[T],
  on_kick: () => Unit = () => (),
  on_recv: T  => Unit = (t: T) => (),
  on_done: () => Unit = () => ()
)
```

where the parameters are:

* m: The `DecoupledIO` master port you want to drive.
* s: The `DecoupledIO` slave port you want to drive.
* (Optional) `on_kick`: the callback function called on starting the operation.
* (Optional) `on_recv`: the callback function called on a read occurs.
* We dont't have an `on_send` here because we think it's the same as `on_done` for `DecoupledTX` (inform us if you want this to appear.) `on_recv`, however, is necessary as it handles the received values.
* (Optional) `on_done`: the callback function called on finishing the operation. You may want to do state transition here.

We recommend you to use named-parameter style when passing the callback functions as parameters.

## Typical Usage

For the present, let's see how we use it in a simplified version of `dontcouple.thunks.DecoupledFilterBrick`:

``` scala
class DecoupledFilterBrick[SRC_T <: Data, DST_T <: Data](
  f: FilterFunction[SRC_T, DST_T]
) extends TDecoupledFilter[SRC_T, DST_T] {
  val io = IO(new Bundle {
    val i = Flipped(Decoupled(f.src))
    val o = Decoupled(f.dst)
  })
  def src = () => f.get_src
  def dst = () => f.get_dst
  def iport = () => io.i
  def oport = () => io.o
  val sRecv :: sSend :: Nil = Enum(2)
  val state = RegInit(sRecv)
  val o_reg = RegInit(0.U.asTypeOf(f.dst))
  io.o.bits := o_reg

  val send_o: DecoupledTX[DST_T] = new DecoupledTX(io.o,
    on_done = () => {
      state := sRecv
      recv_i.kick()
    }
  )

  val recv_i: DecoupledRX[SRC_T] = new DecoupledRX(io.i,
    on_recv = (x: SRC_T) => {
      o_reg := f.f(x)
    },
    on_done = () => {
      state := sSend
      send_o.kick()
    }
  )
  
  when (state === sRecv) {
    recv_i()
  }.elsewhen(state === sSend) {
    send_o()
  }
}
```

We'll explain it concretely later. For the present, let's look at this figure:

![DecoupledFilterBrick_FSM](images/DecoupledFilterBrick_FSM.svg)