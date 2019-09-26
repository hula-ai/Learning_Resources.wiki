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
### Configurations
1. Login to the server by `ssh <cougar_alias>@<server_host_name>` <br />
   (e.g. login moana using account pyuan2: `ssh pyuan2@moana.ee.e.uh.edu` )
2.

### Common commands
1. `ssh <cougar_alias>@<server_host_name>` <br />
   Run this command from local host. It will login to the remote server.
2. `scp <file.txt> <cougar_alias>@<server_host_name>:</remote/directory/>` <br />
   Run this command from local host. It will copy `file.txt` from local host to `/remote/directory/` on the 
   remote server.


### Special for maui
* #### Interaction mode:
`srun -N 1 --ntasks-per-node=1 --gres=gpu:2 -t 120:00:00 --mem-per-cpu=2048 --pty bash -l`

## Notes
1. Speed comparison: Tesla V100 > Nvidia Quadro RTX 8000 > Titan V.  <br />
(According to the benchmark test [GPU rankings](https://gpu.userbenchmark.com/) & [Titan V benchmarks with Tensorflow](https://lambdalabs.com/blog/titan-v-deep-learning-benchmarks/))
2. moana is easier to use compared with maui.

