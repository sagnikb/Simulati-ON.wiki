OpenACC (short for Open Accelerators) is a pragma based programming language that can be used to accelerate loops in existing C, C++, or Fortran code using multi core CPUs and graphics cards. With just a few lines of additional code, impressive performance benefits can be achieved.
Some pragmas that may be used are:

    `#pragma acc parallel
    
    #pragma acc kernel

    #pragma acc loop
`
We initially planned to use CUDA for the project, but ran into severe problems during execution. With OpenACC it became mostly a trivial matter to accelerate the C code we had written.