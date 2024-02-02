Welcome to the PyGRB matched filtering engine performance wiki!

`pycbc_multi_inspiral`(see [source code](https://github.com/gwastro/pycbc)) is a new matched filtering engine under development. It is designed to search for Gravitational wave signals coincident with Astrophysical signals detected by electromagnetic facilities like Gamma-ray bursts(GRBs) and Fast Radio Bursts(FRBs). 

Recent development of this executable has been made to eventually migrate from the former engine `lalapps_coh_PTF_inspiral`(see [source code](https://lscsoft.docs.ligo.org/lalsuite/lalapps/coh___p_t_f__inspiral_8c.html)) to a more modern one, fully compatible with the pycbc framework and drop abandonware dependencies like PyLAL. Such tool would take advantage of pycbc's optimal fast fourier transform implementation, chi-squared tests and waveform injections. 

NOTE: A performance comparison has been made between both engines. For a fixed template bank size and varying short slides see the plot in this repo's [readme](https://github.com/sebastiangomezlopez/PyGRB_performance/tree/timing).

# Useful definitions

Throughout this page, two timing measurements will be repeatedly employed: `user_time` and `wall-clock time`. Both contain insightful information about on an algorithm's implementation in two different ways: machine agnostic one and machine dependent.

`user time`(machine agnostic): It is the actual time a machine spends computing stuff. This is supposed to be the same on any machine if testing the same code.

`wall-clock time`(mahine dependent): Its it the time elapsed in the real world clock. This will change depending on the computing power available at execution time.

This quantities will most of the time be different, and one can expect two potential outcomes when measuring both on the same piece of code:

1. `user time` < `Wall-clock time` -> This usually happens with simple scripts or single-threaded applications. 

2. `user time` > `Wall-clock time` -> This shows up when a code optimally distributes tasks among several machines, processors or threads. For instance: A highly paralellized code that has 7 cores available running for 1 week, will actually have an actual execution time, i.e. the `user time` of 7 weeks.


The following page is structured as follows:
* Summary of recent findings of the `pycbc_multi_inspiral` performance investigations
* Detailed log of different tests and profiling done on the latest version of [pycbc_multi_inspiral](https://github.com/gwastro/pycbc/blob/master/bin/pycbc_multi_inspiral) branch.


# Performance measurements

## Summary: `pycbc_multi_inspiral` performance findings

1. The size of the .gwf files impacts performance since data loading and preprocessing(resampling, highpassing,...) takes longer, the bigger the file is.

    NOTE: Currently we are investigating why the preprocessing is taking minutes with 5000+ .gwf files. It should take seconds as in the case of `pycbc_inspiral`. 

    STATUS: We think this is related to the usage of `strain.from_cli_multi_ifos`.

2. There are two key parameters that can further impact the computational costs:
* The analysis window is defined by `gps_end_time`-`gps_start_time`. Using `lalapps_coh_PTF_inspiral` nomenclature, this parameter would be called `Block_duration`
* The segment size `segment-length`. This controls how many disjoint data segments the analyzable window is divided into; this is done to take advantage of multithreading when doing the matched filtering. For example a typical choice is `Block_duration`=5632s and `segment-length`=256s which yields 22 segments.

    Playing with `Block_duration` and `segment-length` is key for performance tweaking since we want to avoid the following two extremal cases:

    * Segments of similar size of `Block_duration`; e.g. `Block_duration`=5632s and two 2000+s segments. Making segments so long would make matched filtering jobs more expensive and would not take advantage of pycbc's multithreading capabilities.
    * Too many segments. This can create a huge bottleneck when combined with large templatebanks and shortslides.

    NOTE: Still to discuss how big the segment should be taken. As of the beginning of 2024, we have only considered 256s. However increasing this number will allow us to do more short slides. The all-sky all-time search is using 512s, shall we consider using such value instead? even 1024s?. This would increase the amount of background triggers.

3. The chi-squared tests seem to overtake(in terms of computational costs) all other matched filtering operations when testing realistic scenarios, i.e. 5000+s .gwf files, 256s segments, template banks with 100 templates, HLV detector network, presence of an astrophysical signal(around. GW170817). See profiling map made with gprof2dot.

4. Even though optimizing the short slide calls was initially considered, The effects of the proposed optimizations were only observed with small `Block_duration` values. See [issue](https://github.com/gwastro/pycbc/issues/4434) for details on a test done using a 4000+s .gwf file, a 2 detector network(HL), and a small `Block_duration`= 400s


# LOG

* ## The impact of short-slides 
    To test this we run around GW170817(GPS_time=):
    
    * (Realistic) - templates=100, HLV network, `Block_duration`= 5632s, segment_length=256s, frame_file_size=5648s.

      <details>
        <summary>Click here to see the plot</summary>
  
        The following plot draws a comparison between `pycbc_multi_inspiral` and `lalapps_coh_PTF_inspiral` when analyzing a long window of data, i.e. 5632s out of 5648s. Each point in all curves fixes the parameters mentioned above while varying the amount of short slides up to 190 slides. Notice how:

        1. We can see `pycbc_multi_inspiral` outperforming `lalapps_coh_PTF_inspiral`, specially in the `short-slides>30` region(see right panel).

        1. There's no clear timing trend for multi_inspiral, and it even looks independent of the short slides (see left panel).
        NOTE: This happens because the computational costs of chi_squared tests overcome the matched filtering operations.

        ![](https://github.com/sebastiangomezlopez/PyGRB_performance/blob/timing/results/mi_vs_coh.png)
      </details>



    * (Quick) - templates=1, HLV network, around GW170817(GPS_time=), `Block_duration`= 400s, segment_length=256s, frame_file_size=4096s.

      <details>
        <summary>Click here to see the plot</summary>
  
        The following, is a quick/cheap run plot draws a comparison between `pycbc_multi_inspiral` and `lalapps_coh_PTF_inspiral` when analyzing a short window of data inside the frame files, i.e. 400s out of 4096s. Each point in all curves fixes the parameters mentioned above while varying the amount of short slides up to 190 slides. Notice how:

        ![](https://github.com/sebastiangomezlopez/PyGRB_performance/blob/timing/results/mi_vs_coh.png)
      </details>

      We identified a bottleneck in `pycbc_multi_inspiral`'s [gprof2dot map](). Were we could see the code doing thousands of calls to compute the time delay from earth center.

      <details>
        <summary>Click here to see a comparison of the current version of `pycbc_multi_inspiral` and an experimental version living in Francesco Pannarale's [fork](https://github.com/pannarale/pycbc/blob/time_delay_optimization/bin/pycbc_multi_inspiral). See issue [#4434](https://github.com/gwastro/pycbc/issues/4434) </summary>
  
        The following, is a quick/cheap run plot draws a comparison between `pycbc_multi_inspiral` and `lalapps_coh_PTF_inspiral` when analyzing a short window of data inside the frame files, i.e. 400s out of 4096s. Each point in all curves fixes the parameters mentioned above while varying the amount of short slides up to 190 slides. Notice how:

        ![](https://github.com/sebastiangomezlopez/PyGRB_performance/blob/timing/results/mi_vs_coh.png)
      </details>


    NOTE: We did this as a first simple&cheap approach even though it is not realistic at all. Typical searches use `Block_duration`s that cover almost the entire frame files, and template banks have many more templates.

    In this regime(low `Block_duration` and few templates) we observed two things:

    - `lalapps_coh_PTF_inspiral` looked much faster, doing the analysis everytime in less than 100s.
    
    -  We identified a bottleneck in `pycbc_multi_inspiral`'s [gprof2dot map](). Were we could see the code doing thousands of calls to compute the time delay from earth center.

* ## Extension to larger .gwf files and template banks

    In order to crosscheck Dorrington's PhD thesis(he timed `lalapps_coh_PTF_inspiral` with 129 templates and no short-slides) and extend his results, we started running the scripts with the following changes:

        * Replaced the 4096s GWOSC files with non-publicly available 5000+s .gwf files 
        * Switched to a template bank with a 100 templates. 
        * Measured the timing up to 192 short-slides. 
    
    INSERT PLOT HERE

    - We confirmed that when doing no short-slides and increasing the template bank size to 100 `lalapps_coh_PTF_inspiral` takes around one hour to finish the GW170817 example. Moreover we saw the impacts of using up to 192 short slides.

    - In such scenario (100 templates and several short-slides) `pycbc_multi_inspiral` could finish the analysis everytime in around 1h, while `lalapps_coh_PTF_inspiral` took up to 40 hours in the most expensive case (100 templates and 192 slides).

    NOTE: `pycbc_multi_inspiral` is much faster at doing chi-squared tests and looping over the template bank.

* ## 2-dimensional tests acounting for different template bank sizes and short slides

    Given the fact that both, templates and short-slides, impact the analysis time, the script `NT_var_slides.sh` was written to loop over several combinations of templates and short slides.

    TECHNICAL NOTE: `Block_duration` in this extended analysis had to be reduced to 512s and the analyzable window was still divided in 256s segments. As it is mentioned above(and it can be read from the plot right above) keeping `Block_duration`=5632s would make the following plot unnecessarily expensive to compute. We are only interested in exploring the timing trends, therefore doing several runs in the long `Block_duration` regime is not required.

    INSERT PLOT HERE

* ## To do: rerun all tests in absence of Astrophysical signals.



