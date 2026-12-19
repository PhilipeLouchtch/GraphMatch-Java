This is a port & Object Oriented rewrite of https://github.com/pH14/graphmatch

The performance is horrible, the intent of this work was three-fold:
- understand the underlying algorithm
- expose an easier to follow api to better understand the algorithm that I was re-implementing
- have an identical re-reimplementation of the underlying algorithm for comparison's sake

You're much better off using Google OR-tools's max-flow algorithm: https://developers.google.com/optimization
