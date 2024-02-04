### Dependencies

To install and use this software, the following software is required:

* ucesb, specifically: https://git.chalmers.se/expsubphys/ucesb.git
* FairSoft: https://github.com/FairRootGroup/FairSoft
* FairRoot: https://github.com/FairRootGroup/FairRoot
* cmake v13.3+

The latest prod version of both FairSoft and FairRoot can be found on the lx-pool GSI computers.


### Installing

First, define some necessary path variables (it is recommended to do this in your `.bashrc`):

```
> export SIMPATH=/path/to/fairsoft
> export FAIRROOTPATH=/path/to/fairroot
> export UCESB_DIR=/path/to/ucesb
```

Next, download c4Root:

```
> git clone https://github.com/cej25/c4Root.git
> mkdir build
> cd build
> cmake ../c4Root
> . ./config.sh
> make -j
```


### Running

The final dependency for running this software is an Unpacker. These are located in `/unpack/exps` and use UCESB. Unpacking functions for many different modules can be found in `/unpack/common`.

The unpacker used for your experiment should be made before running your Steering macro:

```
> cd ../c4Root/unpack/exps/
> make s452 -j 10
> cd ../../macros/despec/
> root -l run_online.C
```