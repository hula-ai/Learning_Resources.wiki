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
2. Open a new terminal and download Anaconda3 installer from [anaconda distribution] 
   (https://www.anaconda.com/distribution/)
3. Run `scp ~/Download/Anaconda3-2019.07-Linux-x86_64.sh <cougar_alias>@<server_host_name>:/` <br />
   It will copy anaconda3 installer to your home depository on the server.
4. In the previous terminal (logged in to the server), run `chmod 777 Anaconda3-2019.07-Linux-x86_64.sh && ./Anaconda3-2019.07-Linux-x86_64.sh` to run the installer.
5. Add conda to the path by run `echo 'export PATH="~/anaconda3/bin:$PATH"' > .bashrc $$ source .bashrc`
6. Use `conda create ...` & `conda activate ...` commands to create a new conda environment, and use `conda install ...` or `pip install ...` to install any packages you need. For more details, please refer [Manage conda env](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)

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

