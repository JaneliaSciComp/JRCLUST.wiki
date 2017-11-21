# Welcome to the JRCLUST wiki

Janelia Rocket Clust is a scalable and customizable spike sorting pipeline. The spike sorting accuracy is validated by multiple ground truth datasets. JRCLUST runs on a local workstation with GPU and written in Matlab/CUDA language.

**JRCLUST is currently undergoing rapid updates. Please use it at your own risk. I encourage you to report any issue through [GitHub issue tracker](https://github.com/jamesjun/JRCLUST/issues)**.

## See the summary of algorithm @ [[JRCLUST pipeline]]

## [JRCLUST paper on bioRxiv](https://www.biorxiv.org/content/early/2017/01/30/101030)
![](https://github.com/jamesjun/JRCLUST/blob/master/img/figure1_spikesorting.png)

## Performance benchmark and comparison with other spike sorters
Spike sorting accuracy measured using biophysically detailed simulation (708 cells in 200x200x600 um volume)  
![](https://github.com/jamesjun/JRCLUST/blob/master/img/benchmark_accuracy.png)  
FP: false positive, FN: false negative (mean, SD shown)  
Green: no drift, Magenta: simulated drift  

Speed performance for running the entire pipeline (pre-processing + spike detection + clustering + post-merging/splitting)  
![](https://github.com/jamesjun/JRCLUST/blob/master/img/benchmark_speed.png)  
System spec: Dual Xeon 3.0 GHz 8 cores, 128 GB ram, Titan X (12GB)  
Windows 7 64-bit for running JRCLUST and Kilosort, Ubuntu 16 for MountainSort and YASS

## [Video tutorials on YouTube](https://www.youtube.com/playlist?list=PLUlsbps_FUD9k_0maHT0QLj0fPJoZCq4Q)

Please maximize the resolution to 720p

1. [JRCLUST tutorial: Creating a .prm file](https://www.youtube.com/watch?v=FryRshYR2Qk&list=PLUlsbps_FUD9k_0maHT0QLj0fPJoZCq4Q)

2. [JRCLUST tutorial: Show a probe layout](https://www.youtube.com/watch?v=eeBsvRU7OGg)

3. [JRCLUST tutorial: Detect spikes](https://www.youtube.com/watch?v=yajtuHo5oCk&list=PLUlsbps_FUD9k_0maHT0QLj0fPJoZCq4Q&index=3)

4. [JRCLUST tutorial: Sort spikes](https://www.youtube.com/watch?v=miMI3VVzDF4&list=PLUlsbps_FUD9k_0maHT0QLj0fPJoZCq4Q&index=4)

5. [JRCLUST tutorial: Detect and sort spikes in one step](https://www.youtube.com/watch?v=AQ-t9U1FfjQ&list=PLUlsbps_FUD9k_0maHT0QLj0fPJoZCq4Q&index=5) 

6. [JRCLUST tutorial: Show raw traces and power spectrum](https://www.youtube.com/watch?v=n-VIi00A_vE&index=6&list=PLUlsbps_FUD9k_0maHT0QLj0fPJoZCq4Q)

7. [JRCLUST tutorial: Manual spike sorting](https://www.youtube.com/watch?v=8ocPRXt6lCg&index=7&list=PLUlsbps_FUD9k_0maHT0QLj0fPJoZCq4Q) 