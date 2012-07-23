The "basic" package is our simple neutrino Monte Carlo application. It simulates the transport of neutrinos in one dimensional, spherical coordinates. Collisions are computed in the material co-moving frame, while particles are tracked and events are tallied in the laboratory frame. 

## Configure and build
Configure and build via cabal

`cabal configure -O2`

`cabal build`

More options:

`cabal configure -fmpi -O2 -threaded -- turn on MPI, build multithreaded`

`cabal configure -O2 -threaded`

## run it!
`$ mkdir -p runs/O2`
`$ cd runs/O2`
`$ ln -s ../../dist/build/black-hole/black-hole`
`$ ./black-hole -i ../../data/p.7 -n 300000 -s 423653`

Use --help to see more options.

# MC transport in a nutshell
In certain high density, high energy applications, such as a massive star collapsing on itself, one of the main paths for energy to move around is neutrinos. (It's too dense for much of anything else to go very far compared to neutrinos). 

One method of simulating neutrino transport is with Monte Carlo. We generate a batch of particles, then for each particle, we iterate the following process:
1. decide the next event: what will happen, and where will it happen;
2. apply the event: move the particle to the event site, change its state, and record (tally) the event.
until the particle is absorbed, escapes the problem domain, or until it reaches a timeout. The tally of all the events of all the particles is the goal of the simulation. This tells us how much energy and momentum are exchanged between the material and the neutrinos, for instance. Another goal is to produce a histogram (binned by energy) of all particles escaping the star--this is what we might expect to measure here on earth.

While computationally expensive, this has some nice properties:
* Freedom in generating particles, as well as modeling and computing scattering/interaction cross sections;
* Should scale pretty easily;
* It's conceptually simple.

The particles in the Monte Carlo simulation do not interact with each other. This provides (almost) great parallelism. There are two problems: particles follow different pseudorandom, divergent call paths (breaks vectors), and particle events need to be written into a global (per-process) tally.

The interaction between particles and the surrounding material medium is modeled by discretizing the material state on a mesh. Then we track the particle's progress through that mesh, using the particle's mesh cell to index the material properties.

## Event decision
Events are decided by computing distances to events.
For some events, the distance calculation is deterministic: for a particle, the distance to the boundary of its current cell is just a matter of working out the geometry.
Other events are stochastic: we select a random distance to interaction (the distance accounts for the likelihood of interaction.)

## Event application
We need to update the state of the particle, and tally what happened in the event.
The tally of all the events is the goal of the simulation.