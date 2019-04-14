We think it's convenient if we make an abstraction for single-input-single-output modules' chain, so here comes this.

Refer to [FilterFunction](./FilterFunction) to see the minimal unit that can be translated into modules using this abstraction.

Now we have these backends for the generated modules:

* [Combinational Filter](./CombFilter)
* [Decoupled Filter](./DecoupledFilter)