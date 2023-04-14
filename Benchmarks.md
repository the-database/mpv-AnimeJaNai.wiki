# Overview

This page includes benchmarks for various hardware configurations tested against various upscaling configurations. In order to run 23.976 fps video smoothly in mpv, a benchmark fps of 30 or higher is recommended. 

# Running Benchmarks

To generate benchmarks for your hardware, simply run the `animejanai_v2_benchmark_all.bat` file in the `portable_config\shaders` directory in your mpv folder. After running benchmarks for several minutes, a `benchmark.txt` file will be saved in the same directory as the `bat` file. This contains the benchmark results in a table in markdown format which can be pasted directly to this wiki. If you have hardware which has not been benchmarked on this wiki and you would like to contribute, feel free to run a benchmark and paste your benchmark results to this wiki. Please include the GPU and CPU which were used in your benchmarks. 

# Benchmark Results

##  RTX 4090
### RTX 4090 + i9-13900K
||480x360|640x480|768x576|1280x720|1920x1080|
|-|-|-|-|-|-|
|2x (2x_Compact)|512.00 fps|269.32 fps|161.24 fps|85.75 fps|37.10 fps
|2x (2x_UltraCompact)|649.80 fps|342.30 fps|240.18 fps|112.31 fps|50.56 fps
|2x (2x_SuperUltraCompact)|617.91 fps|364.06 fps|246.07 fps|106.21 fps|50.82 fps
|4x (2x_Compact+2x_Compact)|90.38 fps|52.11 fps|38.41 fps|25.85 fps|
|4x (2x_Compact+2x_UltraCompact)|138.68 fps|72.76 fps|49.66 fps||
|4x (2x_Compact+2x_SuperUltraCompact)|141.17 fps|75.12 fps|51.03 fps||
|4x (2x_UltraCompact+2x_SuperUltraCompact)|145.30 fps|73.10 fps|50.63 fps||
|4x (2x_UltraCompact+2x_UltraCompact)|138.84 fps|69.46 fps|50.88 fps|35.67 fps|
|4x (2x_SuperUltraCompact+2x_SuperUltraCompact)|140.56 fps|73.63 fps|50.25 fps|36.13 fps|

### RTX 4090 + i9-13900K (fp16 test)
||480x360|640x480|768x576|1280x720|1920x1080|
|-|-|-|-|-|-|
|2x (2x_Compact)|514.26 fps|288.30 fps|176.22 fps|88.67 fps|40.08 fps
|2x (2x_UltraCompact)|933.72 fps|525.96 fps|321.32 fps|160.81 fps|72.99 fps
|2x (2x_SuperUltraCompact)|1442.50 fps|648.35 fps|463.23 fps|197.39 fps|85.44 fps
|4x (2x_Compact+2x_Compact)|93.55 fps|54.14 fps|40.70 fps|27.60 fps|
|4x (2x_Compact+2x_UltraCompact)|148.24 fps|85.72 fps|62.46 fps||
|4x (2x_Compact+2x_SuperUltraCompact)|236.48 fps|130.40 fps|88.12 fps||
|4x (2x_UltraCompact+2x_SuperUltraCompact)|236.86 fps|128.11 fps|89.18 fps||
|4x (2x_UltraCompact+2x_UltraCompact)|170.09 fps|85.04 fps|73.97 fps|50.37 fps|
|4x (2x_SuperUltraCompact+2x_SuperUltraCompact)|241.05 fps|130.73 fps|86.95 fps|63.64 fps|


### RTX 4090 + i7-9700K
||480x360|640x480|768x576|1280x720|1920x1080|
|-|-|-|-|-|-|
|2x (2x_Compact)|353.19 fps|209.63 fps|131.72 fps|65.83 fps|29.95 fps
|2x (2x_UltraCompact)|499.64 fps|290.56 fps|190.59 fps|93.55 fps|41.86 fps
|2x (2x_SuperUltraCompact)|666.13 fps|389.27 fps|275.12 fps|129.33 fps|56.58 fps
|4x (2x_Compact+2x_Compact)|68.33 fps|39.43 fps|30.20 fps|19.52 fps|
|4x (2x_Compact+2x_UltraCompact)|91.64 fps|52.55 fps|39.45 fps||
|4x (2x_Compact+2x_SuperUltraCompact)|126.76 fps|69.07 fps|50.86 fps||
|4x (2x_UltraCompact+2x_SuperUltraCompact)|137.49 fps|75.89 fps|55.88 fps||
|4x (2x_UltraCompact+2x_UltraCompact)|96.90 fps|56.12 fps|42.55 fps|29.05 fps|
|4x (2x_SuperUltraCompact+2x_SuperUltraCompact)|147.96 fps|80.79 fps|60.88 fps|40.53 fps|

## RTX 3080 
### RTX 3080 + i7-6700K
||480x360|640x480|768x576|1280x720|1920x1080|
|-|-|-|-|-|-|
|2x (2x_Compact)|197.20 fps|120.57 fps|86.23 fps|43.79 fps|19.81 fps
|2x (2x_UltraCompact)|366.68 fps|222.43 fps|160.95 fps|79.56 fps|35.76 fps
|2x (2x_SuperUltraCompact)|460.61 fps|261.07 fps|182.52 fps|85.01 fps|38.47 fps
|4x (2x_Compact+2x_Compact)|44.51 fps|25.91 fps|20.00 fps|13.45 fps|
|4x (2x_Compact+2x_UltraCompact)|68.57 fps|40.11 fps|30.35 fps||
|4x (2x_Compact+2x_SuperUltraCompact)|110.62 fps|60.09 fps|40.81 fps||
|4x (2x_UltraCompact+2x_SuperUltraCompact)|109.75 fps|60.37 fps|40.25 fps||
|4x (2x_UltraCompact+2x_UltraCompact)|81.34 fps|47.08 fps|36.31 fps|24.63 fps|
|4x (2x_SuperUltraCompact+2x_SuperUltraCompact)|111.30 fps|60.45 fps|40.02 fps|27.72 fps|

## RTX 3070
### RTX 3070 + AMD 5900x
||480x360|640x480|768x576|1280x720|1920x1080|
|-|-|-|-|-|-|
|2x (2x_Compact)|139.25 fps|89.38 fps|62.93 fps|29.90 fps|13.74 fps
|2x (2x_UltraCompact)|248.92 fps|156.68 fps|107.28 fps|54.16 fps|24.09 fps
|2x (2x_SuperUltraCompact)|560.32 fps|349.12 fps|244.51 fps|121.76 fps|52.65 fps
|4x (2x_Compact+2x_Compact)|31.54 fps|18.13 fps|14.02 fps|9.28 fps|
|4x (2x_Compact+2x_UltraCompact)|46.54 fps|27.36 fps|20.80 fps||
|4x (2x_Compact+2x_SuperUltraCompact)|77.45 fps|45.35 fps|33.96 fps||
|4x (2x_UltraCompact+2x_SuperUltraCompact)|98.19 fps|56.60 fps|44.58 fps||
|4x (2x_UltraCompact+2x_UltraCompact)|55.85 fps|32.18 fps|23.96 fps|16.28 fps|
|4x (2x_SuperUltraCompact+2x_SuperUltraCompact)|120.56 fps|73.30 fps|54.45 fps|37.07 fps|
