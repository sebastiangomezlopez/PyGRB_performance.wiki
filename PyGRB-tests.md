The following page is structured as follows:
* Summary of recent findings during the PyGRB performance investigations
* Detailed log of different tests and profiling done on the latest version of `pycbc_multi_inspiral` living in pycbc's [master](https://github.com/gwastro/pycbc/blob/master/bin/pycbc_multi_inspiral) branch.

## Performance measures
During the following investigation, two different timing quantities will show up `user_time` and `wall-clock time`. Both contain different information about a code's execution time which is particularly useful when working with jobs executing in more than one processor or thread

`user time`: It is the actual time a machine spends computing stuff.

`wall-clock time`: Its it the time elapsed in the real world clock.

This quantities will most of the time be different, and one can expect two potential outcomes when measuring both on the same piece of code:

1. `user time` < `Wall-clock time` -> This usually happens with simple scripts or single-threaded applications. 

2. `user time` > `Wall-clock time` -> This shows up when a code optimally distributes tasks among several machines, processors or threads. For instance: A highly paralellized code that has 7 cores available running for 1 week, will actually have an actual execution time, i.e. the `user time` of 7 weeks.

## Findings on `pycbc_multi_inspiral`

1. The size of the .gwf files impacts performance since data loading and preprocessing(resampling, highpassing,...) takes longer, the bigger the file is.
NOTE: Currently we are investigating why the preprocessing is taking minutes with 5000+ .gwf files. It should take seconds as in the case of `pycbc_inspiral`. 
STATUS: We think this is related to the usage of `strain.from_cli_multi_ifos`.

2. There are two key parameters that can further impact the computational costs:
* The analysis window is defined by `gps_end_time`-`gps_start_time`. Using `lalapps_coh_PTF_inspiral` nomenclature, this parameter would be called `Block_duration`
* The segment size `segment-length`. This controls how many disjoint data segments the analyzable window is divided into; this is done to take advantage of multithreading when doing the matched filtering. For example a typical choice is `Block_duration`=5632s and `segment-length`=256s which yields 22 segments.

Playing with `Block_duration` and `segment-length` is key for performance tweaking since we want to avoid the following two extremal cases:

    * Segments of similar size of `Block_duration`; e.g. `Block_duration`=5632s and two 2000+s segments. Making segments so long would make matched filtering jobs more expensive and would not take advantage of pycbc's multithreading capabilities.
    * Too many segments. This can create a huge bottleneck when combined with large templatebanks and shortslides.

## `pycbc_multi_inspiral` vs `lalapps_coh_PTF_inspiral`