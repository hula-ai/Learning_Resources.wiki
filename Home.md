# GPU clusters
This page contains information about using HULA GPU clusters. 

## Basic information
### maui
* **Processors:** 16 V100 32GB GPUs, 160 CPU cores
* **Hostname:** `maui.rcdc.uh.edu`


### moana
* **Processors:** 8 RTX 8000 48GB GPUs, 32 CPU cores
* **Hostname:** `moana.ee.e.uh.edu`

## Instructions
### Common commands

### Special for maui
* #### Interaction mode:
`srun -N 1 --ntasks-per-node=1 --gres=gpu:2 -t 120:00:00 --mem-per-cpu=2048 --pty bash -l`

## Notes
1. Speed comparison: Tesla V100 > Nvidia Quadro RTX 8000 > Titan V.  <br />
(According to the benchmark test [GPU rankings](https://gpu.userbenchmark.com/) & [Titan V benchmarks with Tensorflow](https://lambdalabs.com/blog/titan-v-deep-learning-benchmarks/))
2. moana is easier to use compared with maui.

