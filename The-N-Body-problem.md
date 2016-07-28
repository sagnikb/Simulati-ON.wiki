# The N-Body problem

In Physics, the N-Body problem is one in which usually there are some bodies with some well defined properties, and there is also a force defined between the particles (usually the gravitational force). The problem is to study the evolution of such a system with time. For multiple bodies (>2) the solution cannot be obtained analytically and therefore numerical methods must be used.
The most efficient way to attempt such a simulation is by parallel programming and it can achieve impressive speed-ups in execution. Several standard algorithms also exist for the purpose, but this project does not currently use any of them. 

We have concentrated mainly on accelerating C code using OpenACC directives, and on ways of visualising the results using GnuPlot.