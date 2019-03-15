# Cuckaroo29s
To support Swap mining all you need to do is support the grin nicehash extension (to allow for a 32bit nonce to be declared pool side) and allow for cycle length other than 42. we chose a "round" number you can devide by 8: 32, other coins may use 40 ...
* Swap (Cuckaroo29s) uses 32 cycles
* Grin (Cuckaroo29) uses 42 cycles

> The miner I found only does 0.2 gps on a single CPU core. It's called mean29x8 to be found in [Tromps Cuckaroo Repo](https://github.com/tromp/cuckoo). It requires 4GB per instance you can run multiple instances. It's not completely optimized, on a large cache CPU 1gps seems possible. Just monitor the grin ecosystem for opensource miners, every single Grin opensource miner can be ported to Swap. We ported GGM to demonstrate the necessary changes. Closed source Grin miners can adopt to Swap by simply looking at the changes we did to GGM.

> That's the puropse of the "[Swap Reference Miner](https://github.com/swap-dev/SwapReferenceMiner)". It's not indented to be the primary Swap miner. It's a template, a reference you can test your own miner against. Maybe we should have a "grin-miners" subchannel here at Swap, because Swap miners need to monitor what's happening at Grin.

## Method one
This is one way of doing it, a more compatible way would be to "abuse" the nicehash extension, which you want to support anyway.

![](https://pbs.twimg.com/media/DzmE9HFX4AESx1h.jpg)

## Method two
Swap requires a 32 cycle, maybe have that as an optional field in the job. also important to note: the bitpacking of the cyclehash input data needs to be matched with cycle length.

![](https://pbs.twimg.com/media/DzmGWf1X0AAhj6j.jpg)

Good luck to all developers and miners. Thanks for your support.

Sources
* https://twitter.com/sebseb7/status/1097053608724570112