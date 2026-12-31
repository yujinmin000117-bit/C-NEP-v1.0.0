\# C-NEP v1.0.0



This package contains a neuroevolution potential (NEP) for carbon, files for validating the model, and example GPUMD simulations of diamond Hugoniot, melting and shock compression.



\## Directory contents



1\. `train-verify/` contains the files used to train and validate the NEP model.



2\. `melt-line/` contains scripts for calculating the melting curve of diamond.



3\. `Hugoniot/` contains scripts for calculating the shock Hugoniot of diamond and the corresponding simulation results.



4\. `Momentum-mirror-loading/` and `flyer-loading/` contain examples of shock-wave generation using the momentum-mirror and flyer-plate impact methods, respectively.



\## NEP potential files



The `nep-v2.txt` files in the simulation examples and `C-NEP-1.0.0\train-verify\out_v2\nep_best.txt` contain the same trained NEP model. They differ only in the last two entries on the third line (`cutoff`). GPUMD uses these entries to allocate GPU memory for the radial and angular neighbor lists, respectively. Users can adjust these two parameters according to the maximum target pressure to reduce GPU memory usage and enable larger-scale simulations.

