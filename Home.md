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
6. Use `conda create ...` & `conda activate ...` commands to create a new conda environment, and use `conda install ...` or `pip install ...` to install any packages you need. For more details, please refer [Manage conda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)

### Common commands
1. `ssh <cougar_alias>@<server_host_name>` <br />
   Run this command from local host. It will login to the remote server.
2. `scp <file.txt> <cougar_alias>@<server_host_name>:</remote/directory/>` <br />
   Run this command from local host. It will copy `file.txt` from local host to `/remote/directory/` on the 
   remote server. If you want to copy directory between two hosts, simply add `-r` after `scp`.
3. `scp <cougar_alias>@<server_host_name>:<file.txt> </local/directory/>`  <br />
   Run this command from local host. Copy results or other files from the remote server to the local directory.
4. `exit` <br />
   Exit and go back to the local server.


### Special for maui
This cluster maui uses **Slurm** for the resource management. There are two type of nodes: **login nodes** and **compute nodes**. Login nodes can not detect GPU which means we are not supposed to run applications from login nodes. The login node is shown as **[<cougar_alias>@maui ]** while the compute node is shown as **[<cougar_alias>@compute-0-8 ]** in the terminal.

1. #### Pre-installed apps:
* `module spider` will give as all modules currently available to the user. Then run `module load <app name>` to load it. Run `module list` to show all the loaded modules. And use `module unload <app name>` to unload it. <br /> 
  (e.g. `module load matlab/r2019a` will load matlab, then you can use it by directly run `matlab` in the terminal)

2. #### Interaction mode:
* `srun -N 1 --ntasks-per-node=1 --gres=gpu:2 -t 120:00:00 --mem-per-cpu=2048 --pty bash -l` will request specified amount of resources and bring us from login node to compute node. Run `exit` to get back to login node.

3. #### Python-related modules:
* I do not recommend load python-related modules such as **pytorch** or **tensorflow** unless you do not need any other dependencies. Because **pytorch** module is installed with `_/share/apps/anaconda3-2019.03/bin/python_` and all other python-related modules including **tensorflow** are installed with `_/share/apps/anaconda3-2019.03-tf/bin/python_`. Because those two python interpreters are not under your home directory, you don't have the permission to install any other libraries. My suggestion is for those python-related modules, simply follow the steps in the **Configuration** section to install your own **anaconda3** and **python** interpreter under your own directory for the easy management.

## Notes
1. Speed comparison: Tesla V100 > Nvidia Quadro RTX 8000 > Titan V.  <br />
(According to the benchmark test [GPU rankings](https://gpu.userbenchmark.com/) & [Titan V benchmarks with Tensorflow](https://lambdalabs.com/blog/titan-v-deep-learning-benchmarks/))
2. moana is easier to use compared with maui.

