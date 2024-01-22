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

1. 

## `pycbc_multi_inspiral` vs `lalapps_coh_PTF_inspiral`