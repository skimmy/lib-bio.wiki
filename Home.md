# This is the lib-bio wiki

The **lib-bio** project is a collection of utilities for bioinformatics tasks, it is written in C++ and comes with an `autoconf` `automake` configuration.

The project contains several interdependent modules
* The **core** module contains the basic definitions and constructs to work with biological data including
  * _DNA alphabet_ classes
  * _Sequences_ and _Reads_ classes  
* The **io* module contains classes and function to access biological data
  * _Fasta_ and _Fastq_ file
  * _Bam_ file
* The **algorithms** module contains several algorithms that can be applied to biological data
  * _kmer coutning_
  * _Smith Waterman_ dynamic programmin
  * _Hamming distance_ calculation
