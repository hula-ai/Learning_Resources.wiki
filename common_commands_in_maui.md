# This document covers some of the basic commands in Maui
## For a better understanding of this document this document is covered in a Q&A Format

### 1. How to check the status of the task currently running in the cluster?
To check the status of the task currently running in the cluster we can use the command `$ squeue`. Upon using this command we will get the status of the task running in the cluster as shown below:
```
JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
              4496     batch region_c asingh42  R    2:54:36      1 compute-0-8
```
### 2. How to check the status of currently available resources?
To check the details on currently available resources we can use the command `$ sinfo`. The command will display the available resources as shown below:
```
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
batch*       up 14-00:00:0      1    mix compute-0-8
batch*       up 14-00:00:0      9   idle compute-0-[0-7,9]
```
To get the information on available resources in a more detailed manner we can use the following command `$ sinfo -N -l -r ` and this gives us the result as shown below:
```
NODELIST     NODES PARTITION       STATE CPUS    S:C:T MEMORY TMP_DISK WEIGHT AVAIL_FE REASON
compute-0-0      1    batch*        idle 40     40:1:1 192873        0      1   (null) none
compute-0-1      1    batch*        idle 40     40:1:1 192873        0      1   (null) none
compute-0-2      1    batch*        idle 40     40:1:1 192873        0      1   (null) none
compute-0-3      1    batch*        idle 40     40:1:1 192873        0      1   (null) none
compute-0-4      1    batch*        idle 40     40:1:1 192873        0      1   (null) none
compute-0-5      1    batch*        idle 40     40:1:1 192873        0      1   (null) none
compute-0-6      1    batch*        idle 40     40:1:1 192873        0      1   (null) none
compute-0-7      1    batch*        idle 40     40:1:1 192873        0      1   (null) none
compute-0-8      1    batch*       mixed 40     40:1:1 386408        0     50   (null) none
compute-0-9      1    batch*        idle 40     40:1:1 386408        0     50   (null) none
```
### 3. How to check detailed info of each node provided by the Maui?
To check the detailed information on each node offered by Maui we can use the commands `$ scontrol show node -a`. This command will display the details of each node as follows:
```
NodeName=compute-0-0 Arch=x86_64 CoresPerSocket=1
   CPUAlloc=0 CPUTot=40 CPULoad=0.07
   AvailableFeatures=(null)
   ActiveFeatures=(null)
   Gres=(null)
   NodeAddr=compute-0-0 NodeHostName=compute-0-0 Version=20.02.3
   OS=Linux 3.10.0-1062.el7.x86_64 #1 SMP Thu Jul 18 20:25:13 UTC 2019
   RealMemory=192873 AllocMem=0 FreeMem=154576 Sockets=40 Boards=1
   State=IDLE ThreadsPerCore=1 TmpDisk=0 Weight=1 Owner=N/A MCS_label=N/A
   Partitions=batch
   BootTime=2020-07-27T13:09:41 SlurmdStartTime=2020-07-27T13:11:01
   CfgTRES=cpu=40,mem=192873M,billing=40
   AllocTRES=
   CapWatts=n/a
   CurrentWatts=0 AveWatts=0
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s


NodeName=compute-0-1 Arch=x86_64 CoresPerSocket=1
   CPUAlloc=0 CPUTot=40 CPULoad=0.01
   AvailableFeatures=(null)
   ActiveFeatures=(null)
   Gres=(null)
   NodeAddr=compute-0-1 NodeHostName=compute-0-1 Version=20.02.3
   OS=Linux 3.10.0-1062.el7.x86_64 #1 SMP Thu Jul 18 20:25:13 UTC 2019
   RealMemory=192873 AllocMem=0 FreeMem=187529 Sockets=40 Boards=1
   State=IDLE ThreadsPerCore=1 TmpDisk=0 Weight=1 Owner=N/A MCS_label=N/A
   Partitions=batch
   BootTime=2020-06-01T10:42:32 SlurmdStartTime=2020-06-01T10:43:59
   CfgTRES=cpu=40,mem=192873M,billing=40
   AllocTRES=
   CapWatts=n/a
   CurrentWatts=0 AveWatts=0
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s


NodeName=compute-0-2 Arch=x86_64 CoresPerSocket=1
   CPUAlloc=0 CPUTot=40 CPULoad=0.01
   AvailableFeatures=(null)
   ActiveFeatures=(null)
   Gres=(null)
   NodeAddr=compute-0-2 NodeHostName=compute-0-2 Version=20.02.3
   OS=Linux 3.10.0-1062.el7.x86_64 #1 SMP Thu Jul 18 20:25:13 UTC 2019
   RealMemory=192873 AllocMem=0 FreeMem=187943 Sockets=40 Boards=1
   State=IDLE ThreadsPerCore=1 TmpDisk=0 Weight=1 Owner=N/A MCS_label=N/A
   Partitions=batch
   BootTime=2020-07-22T17:17:59 SlurmdStartTime=2020-07-22T17:19:18
   CfgTRES=cpu=40,mem=192873M,billing=40
   AllocTRES=
   CapWatts=n/a
   CurrentWatts=0 AveWatts=0
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s


NodeName=compute-0-3 Arch=x86_64 CoresPerSocket=1
   CPUAlloc=0 CPUTot=40 CPULoad=0.01
   AvailableFeatures=(null)
   ActiveFeatures=(null)
   Gres=(null)
   NodeAddr=compute-0-3 NodeHostName=compute-0-3 Version=20.02.3
   OS=Linux 3.10.0-1062.el7.x86_64 #1 SMP Thu Jul 18 20:25:13 UTC 2019
   RealMemory=192873 AllocMem=0 FreeMem=185082 Sockets=40 Boards=1
   State=IDLE ThreadsPerCore=1 TmpDisk=0 Weight=1 Owner=N/A MCS_label=N/A
   Partitions=batch
   BootTime=2020-07-23T16:33:32 SlurmdStartTime=2020-07-23T16:34:52
   CfgTRES=cpu=40,mem=192873M,billing=40
   AllocTRES=
   CapWatts=n/a
   CurrentWatts=0 AveWatts=0
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s


NodeName=compute-0-4 Arch=x86_64 CoresPerSocket=1
   CPUAlloc=0 CPUTot=40 CPULoad=0.01
   AvailableFeatures=(null)
   ActiveFeatures=(null)
   Gres=(null)
   NodeAddr=compute-0-4 NodeHostName=compute-0-4 Version=20.02.3
   OS=Linux 3.10.0-1062.el7.x86_64 #1 SMP Thu Jul 18 20:25:13 UTC 2019
   RealMemory=192873 AllocMem=0 FreeMem=185069 Sockets=40 Boards=1
   State=IDLE ThreadsPerCore=1 TmpDisk=0 Weight=1 Owner=N/A MCS_label=N/A
   Partitions=batch
   BootTime=2020-07-23T17:38:42 SlurmdStartTime=2020-07-23T17:40:02
   CfgTRES=cpu=40,mem=192873M,billing=40
   AllocTRES=
   CapWatts=n/a
   CurrentWatts=0 AveWatts=0
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s


NodeName=compute-0-5 Arch=x86_64 CoresPerSocket=1
   CPUAlloc=0 CPUTot=40 CPULoad=0.01
   AvailableFeatures=(null)
   ActiveFeatures=(null)
   Gres=(null)
   NodeAddr=compute-0-5 NodeHostName=compute-0-5 Version=20.02.3
   OS=Linux 3.10.0-1062.el7.x86_64 #1 SMP Thu Jul 18 20:25:13 UTC 2019
   RealMemory=192873 AllocMem=0 FreeMem=185091 Sockets=40 Boards=1
   State=IDLE ThreadsPerCore=1 TmpDisk=0 Weight=1 Owner=N/A MCS_label=N/A
   Partitions=batch
   BootTime=2020-07-23T14:39:01 SlurmdStartTime=2020-07-23T14:40:20
   CfgTRES=cpu=40,mem=192873M,billing=40
   AllocTRES=
   CapWatts=n/a
   CurrentWatts=0 AveWatts=0
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s


NodeName=compute-0-6 Arch=x86_64 CoresPerSocket=1
   CPUAlloc=0 CPUTot=40 CPULoad=0.01
   AvailableFeatures=(null)
   ActiveFeatures=(null)
   Gres=(null)
   NodeAddr=compute-0-6 NodeHostName=compute-0-6 Version=20.02.3
   OS=Linux 3.10.0-1062.el7.x86_64 #1 SMP Thu Jul 18 20:25:13 UTC 2019
   RealMemory=192873 AllocMem=0 FreeMem=184923 Sockets=40 Boards=1
   State=IDLE ThreadsPerCore=1 TmpDisk=0 Weight=1 Owner=N/A MCS_label=N/A
   Partitions=batch
   BootTime=2020-07-07T18:21:06 SlurmdStartTime=2020-07-07T18:22:25
   CfgTRES=cpu=40,mem=192873M,billing=40
   AllocTRES=
   CapWatts=n/a
   CurrentWatts=0 AveWatts=0
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s


NodeName=compute-0-7 Arch=x86_64 CoresPerSocket=1
   CPUAlloc=0 CPUTot=40 CPULoad=0.01
   AvailableFeatures=(null)
   ActiveFeatures=(null)
   Gres=(null)
   NodeAddr=compute-0-7 NodeHostName=compute-0-7 Version=20.02.3
   OS=Linux 3.10.0-1062.el7.x86_64 #1 SMP Thu Jul 18 20:25:13 UTC 2019
   RealMemory=192873 AllocMem=0 FreeMem=186227 Sockets=40 Boards=1
   State=IDLE ThreadsPerCore=1 TmpDisk=0 Weight=1 Owner=N/A MCS_label=N/A
   Partitions=batch
   BootTime=2020-02-18T15:18:05 SlurmdStartTime=2020-05-22T13:36:55
   CfgTRES=cpu=40,mem=192873M,billing=40
   AllocTRES=
   CapWatts=n/a
   CurrentWatts=0 AveWatts=0
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s


NodeName=compute-0-8 Arch=x86_64 CoresPerSocket=1
   CPUAlloc=1 CPUTot=40 CPULoad=1.06
   AvailableFeatures=(null)
   ActiveFeatures=(null)
   Gres=gpu:volta:8
   NodeAddr=compute-0-8 NodeHostName=compute-0-8 Version=20.02.3
   OS=Linux 3.10.0-1062.el7.x86_64 #1 SMP Thu Jul 18 20:25:13 UTC 2019
   RealMemory=386408 AllocMem=153600 FreeMem=310034 Sockets=40 Boards=1
   State=MIXED ThreadsPerCore=1 TmpDisk=0 Weight=50 Owner=N/A MCS_label=N/A
   Partitions=batch
   BootTime=2020-05-22T16:20:32 SlurmdStartTime=2020-05-22T16:22:14
   CfgTRES=cpu=40,mem=386408M,billing=40,gres/gpu=8,gres/gpu:volta=8
   AllocTRES=cpu=1,mem=150G,gres/gpu=1,gres/gpu:volta=1
   CapWatts=n/a
   CurrentWatts=0 AveWatts=0
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s


NodeName=compute-0-9 Arch=x86_64 CoresPerSocket=1
   CPUAlloc=0 CPUTot=40 CPULoad=0.03
   AvailableFeatures=(null)
   ActiveFeatures=(null)
   Gres=gpu:volta:8
   NodeAddr=compute-0-9 NodeHostName=compute-0-9 Version=20.02.3
   OS=Linux 3.10.0-1062.el7.x86_64 #1 SMP Thu Jul 18 20:25:13 UTC 2019
   RealMemory=386408 AllocMem=0 FreeMem=378749 Sockets=40 Boards=1
   State=IDLE ThreadsPerCore=1 TmpDisk=0 Weight=50 Owner=N/A MCS_label=N/A
   Partitions=batch
   BootTime=2020-05-22T13:41:07 SlurmdStartTime=2020-05-22T13:42:53
   CfgTRES=cpu=40,mem=386408M,billing=40,gres/gpu=8,gres/gpu:volta=8
   AllocTRES=
   CapWatts=n/a
   CurrentWatts=0 AveWatts=0
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s
```

### 4. How to determine the parameters of the resources we need to allocate for the job?
Basically Depends on the Machine Learning or deep learning task that is needed to be carried out. One thing
that should be taken care of is resources allocated doesn't exceed the maximum resource provided by maui.
Resources available can be checked using the commands mentioned above.

Few of the batch script commands to control the use of specific available resources are as follows:
```
sbatch Options for Resources
#SBATCH --nodes=2 <number> ----> node count
#SBATCH --ntasks-per-node=16     # number of tasks per node
#SBATCH --cpus-per-task=1        # cpu-cores per task (>1 if multi-threaded tasks)
#SBATCH --mem-per-cpu=2G         # memory per cpu-core (4G per cpu-core is default)
#SBATCH --gres=gpu:4             # number of gpus per node
```
So basically it will work something like this.
Suppose my Machine Learning Task is demanding and I want to use GPU and also more want to allot more number of
cores for each task instead of default 1 task per core.
First I will check the number of cores available using command `$ scontrol show node -a`.
Here I see details of all the nodes available to me and can also see that each node as 40 cpu cores and only 2 nodes have GPU with 8 cores each and of type volta.

I can use this information as the upper limit to resource allocation.

##### With the knowledge of the upper limit I can add the following line to my batch script for allocating resource.
```
#!/bin/bash
#SBATCH --job-name=multinode     # create a short name for your job
#SBATCH -o multinode.op%j        # slurm out file name
#SBATCH --nodes=2                # node count
#SBATCH --ntasks-per-node=16     # number of tasks per node
#SBATCH --cpus-per-task=2        # cpu-cores per task (>1 if multi-threaded tasks)
#SBATCH --mem-per-cpu=2G         # memory per cpu-core (1G per cpu-core is default)
#SBATCH --gres=gpu:4             # number of gpus per node
#SBATCH --time=04:00:00          # total run time limit (HH:MM:SS)
#SBATCH --mail-type=all          # send email on job start, end and fail
#SBATCH --mail-user=bdas2@uh.edu

module purge
python model.py
```

•	Now looking at the constraints as we know that we have only 2 nodes having GPU we have set #SBATCH --nodes=2. Setting the value anything above 2 will throw error as that will crossing the upper limit.<br/>
•	Similarly, we know that we have a total of 40 cores in each node. Looking at the parameters we have chosen in the above sample we are using 32 cores per node which lies within the limit(ntasks-per-node=16 * cpus-per-task=2)<br/>
•	The upper limit of memory in each of the nodes having GPU is 386408M but we 128GB which again lies in the limit (mem-per-cpu=2G * gres=gpu:4 * ntasks-per-node=16)<br/>
•	Finally, there are total 8 GPU cores in each of the node having GPU, if we set the parameter `#SBATCH --gres=gpu:4`, anything above 8 we will get an error.<br/>

#### Note: If it's needed to use more than 2 nodes then we must remove the command #SBATCH --gres=gpu:4

However, it should be noted that the maximum resources allocated should be optimized because if too much of resources is allocated our job may be done faster but our job will be placed far behind in the queue and won't start unless the specified amount of resource is not available. This basically means though our work will be done faster but it will take a lot of time before our job is even started on the cluster.<br/>

#### P.S: One thing that I found unusual and haven’t found an answer to yet is that when we set #SBATCH --nodes=11 i.e the number of nodes to be 11 we still get a job id and our job goes to a pending state which is unusual as we have a total of 10 nodes (compute-0 [0-9]), so setting the number of nodes to 11 should throw error

## Useful Resources
1. [Princeton Research Computing](https://researchcomputing.princeton.edu/education/online-tutorials/getting-started/introducing-slurm)
2. [Rochester Institute Of Technology Research Computing](https://www.rit.edu/researchcomputing/instructions/Slurm-Basic-Commands)
3. [High Performance Computing at ICER](https://wiki.hpcc.msu.edu/display/ITH/Display+Compute+Nodes+and+Job+Partitions+by+sinfo+command#:~:text=Users%20can%20use%20SLURM%20command%20sinfo%20to%20get,SLURM%20and%20-l%20for%20long%20description%20are%20used.)
4. [Introduction to SLURM Tools](https://www.youtube.com/watch?reload=9&v=U42qlYkzP9k&feature=player_embedded)
