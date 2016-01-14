# Introduction

This Matlab demo is meant to walk you through calculating the distribution of 
rain from an input data set of daily rainfall accumulation, as described
in: 

>[Pendergrass, A.G. and D.L. Hartmann, 2014: Two modes of change of the distribution of rain. Journal of Climate, 27, 8357-8371.   doi:10.1175/JCLI-D-14-00182.1.](http://www.atmos.washington.edu/~angie/pendergrasshartmann2014modeswSI.pdf)

and the shift and increase modes of response of the rainfall distribution
to warming, occurring across ENSO events or global warming simulations. 
The response to warming is described in: 

>[Pendergrass, A.G. and D.L. Hartmann, 2014: Changes in the distribution 
  of rain frequency and intensity in response to global warming. 
  Journal of Climate, 27, 8372-8383. doi:10.1175/JCLI-D-14-00183.1.](http://www.atmos.washington.edu/~angie/pendergrasshartmann2014changeswSI.pdf)

These are the papers to cite about what's in these scripts.  Please cite one or both of them if you manage to publish something using them.  You can also cite them if you don't use the scripts but find the science interesting or useful! 

# Getting started
## 1. Download  
Go [here](https://github.com/apendergrass/shift-plus-increase-modes-demo) to download the code and the sample data.  You'll need access to Matlab to use it (if you're interested in porting the code to another language, that would be welcome; a port to [NCL](http://www.ncl.ucar.edu/) might be in the works). 

## 2. Choose your source for input precipitation data 
The first step is to use the function `makeraindist.m` to calculate distributions of daily rainfall data.  

### a. If you have access to yellowstone
If you have access to the NCAR supercomputer, 
[yellowstone](https://www2.cisl.ucar.edu/resources/yellowstone), the script `raindistdemo_yellowstone.m` will get you going quickly with [CESM large ensemble](https://www2.cesm.ucar.edu/models/experiments/LENS) data. 

### b. Otherwise
If you don't have access to yellowstone, that's ok, any gridded precipitation dataset will do. Just follow the instructions in `raindistdemo.m` for including your dataset of choice. 

You could use daily rainfall data from a CMIP5 simulation 
(GFDL-ESM2G is shown below, for the 1pctCO2 scenario)
which you might be able to download from [PCMDI](https://pcmdi.llnl.gov/projects/cmip5/). You could also use data from an observational-ish dataset like [GPCP 1dd](http://precip.gsfc.nasa.gov/gpcp_daily_comb.html) ([which you can read about on the Climate Data Guide](https://climatedataguide.ucar.edu/climate-data/gpcp-daily-global-precipitation-climatology-project)) or [TRMM 3B42](http://disc2.nascom.nasa.gov/opendap/TRMM_L3/TRMM_3B42_daily/contents.html) ([also discussed on the Climate Data Guide](https://climatedataguide.ucar.edu/climate-data/trmm-tropical-rainfall-measuring-mission))
though looking at changes in those is different, and you'll have to get corresponding temperature data somewhere, if you're into that. Those links are to NCAR's Climate Data Guide rather than to the datasets themselves.

Either way, you can check your answers by comparing them to `raindistdemodata.mat`. 

## 3. Fit the shift and increase modes of change 
Once you have two distributions of rain, you can fit the shift+increase modes to them using `makeshiftincplots.m`. This function also displays the change in the distribution and the fits.  

In case you haven't managed to find any rain data or get `makeraindist.m` to work, you can use the distributions saved in `raindistdemodata.mat`. 

# Adapting the code for your purposes
Within the two main functions `makeraindist.m` and `makeshiftincplots.m`, I did my best to document the code and structure it so that you might be able to see what's going on.  Hopefully this will help you adapt it for your purposes.  

The first things you might want to adapt are the bins (make sure they are high and low enough, and that you have enough of them to get accurate shift+mode fits).

Have fun! 