Welcome to the McPhD wiki!

MCPHD is a Monte Carlo neutrino transport code written in Haskell. MCPHD has been undertaken as part of the [Parallel GHC Project](http://www.haskell.org/haskellwiki/Parallel_GHC_Project). On our part, we want to know what it's like to write a physics simulation in Haskell. (Short answer: we like it!).

The package consists of two fairly orthogonal efforts: a framework (written by Mike Buksas) that aims for generality and wide applicability; and a [basic implementation](https://github.com/losalamos/McPhD/wiki/McPhD-basic) of MC transport for neutrinos in low neutrino density situations, with 1D spherical geometry and simple cross sections (written by Tim Kelley). 

Since ~September, 2011, most of the action has been in basic. We're implementing a reasonably capable 1D neutrino MC code. We use both SMP parallelism and MPI distributed parallelism. Performance ain't bad--on any given day, we're not far from the performance of NuT, a C++ code with very similar functionality.

Since November-December, 2011, most of the development action has been on the 'philox' branch. This branch represents a switch to 'Philox', one of the counter-based pseudorandom number generators detailed in Salmon et al. (SC 11). This was originally done outside the default branch as the latter uses a State monad for the RNG; we wanted to explore Philox without the added complication of the Rnd monad. Merging back is on the TO-DO list.

The framework is currently on hiatus--it will be resumed when Mike gets back to it.