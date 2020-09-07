# Basic Instructions For Using Maui And Moana Clusters 
## 1. Instructions to Use Maui Cluster
>### 1.1 Getting Access To Maui
>### 1.2 Logging-In to the Maui Cluster
>>#### 1.2.1 Maui Details
>>#### 1.2.2 Getting Access to Linux OS
>>#### 1.2.3 Login Using Ubuntu 20.04:
>### 1.3 Transferring Data to the Cluster 
>>#### 1.3.1 Transferring files from local computer to the Cluster
>>#### 1.3.2 Transferring files from remote cluster directory to the local computer
>### 1.4 Setting Up Environment for Machine Learning
>### 1.5 Running A Job on Maui Cluster
>>#### 1.5.1 Scheduling Method
>>#### 1.5.2 Interactive Method
>### 1.6 Examples
>### 1.7 Reference

## 2. Instructions to Use Moana
>### 2.1 Getting Access To Moana
>### 2.2 Logging-In to the Moana Cluster
>>#### 2.2.1 Moana Details
>>#### 2.2.2 Getting Access to Linux OS 
>>#### 2.2.3 Login Using Ubuntu 20.04:
>### 2.3 Transferring Data to the Cluster 
>>#### 2.3.1 Transferring files from local computer to the Cluster
>>#### 2.3.2 Transferring files from remote cluster directory to the local computer
>### 2.4 Setting Up Environment for Machine Learning
>### 2.5 Running A Job on Moana Cluster
>### 2.6 Examples

# 1. Instructions to Use Maui Cluster
## 1.1 Getting Access To Maui
To get access to the Maui Cluster an email needs to be sent to Jeffrey Sarlo (JSarlo@central.uh.edu) along with a copy of the email to the professor. Access is granted typically on the same day and once access is granted it is necessary to sign-in to the cluster within a week using the username given during granting of access else the access to the cluster will be lost. The details procedure for signing-in to the cluster will be mentioned in the access mail and will also be covered in the documentation below.

## 1.2 Logging-In to the Maui Cluster
For logging in to the Maui cluster the username and the hostname will be needed which will be provided with the access grant email.

#### 1.2.1 Maui Details
```
The Hostname: maui.rcdc.uh.edu
The username: bxyz2 (Username depends on the name of the user. I am using bxyz2 for convenience and for easy understanding)
```
#### Note: To log in to Maui Cluster one needs to use the Secure Shell(ssh) command available on Linux. Hence, it’s recommended to use a Linux OS for connecting to Maui Cluster for convenience. In the case of Windows OS PuTTy can be used to login to the Maui Cluster but the complexity of the process goes on increasing as we proceed with running our job on the Cluster.
#### 1.2.2 Getting Access to Linux OS 
1. To get access to a Linux OS a request can be made to the professor to get remote access to Linux OS computers in the lab.
2. A Virtual Machine with Linux OS can be used on Windows to login to the Cluster. The detailed steps of setting up the virtual machine is explained in this [YouTube](https://www.youtube.com/watch?v=x5MhydijWmc&t=404s) video in detail.

#### 1.2.3 Login Using Ubuntu 20.04:
1. Connect to the UH VPN if trying to access the cluster outside the campus
2. Open the terminal first. Here the hostname can be seen to be something like `<local username>@Desktop`
3. Type and run the command `ssh -l bxyz2 maui.rcdc.uh.edu` 
4. A prompt for the password can be seen where the user needs to provide the cougarnet password.
5. If all the steps are followed appropriately then the user will get access to the cluster and the hostname can be seen changing to `bxyz2@maui.rcdc.uh.edu`


## 1.3 Transferring Data to the Cluster 
#### 1.3.1 Transferring files from local computer to the Cluster
1. Open the terminal on the local computer with the local host where the hostname is like `<local username>@Desktop`
2. Type the following command:
   `scp <file.txt> bxyz2@maui.rcdc.uh.edu: /home/bxyz2`
where scp stands for secure copy command, <file.txt> is the file that we want to transfer from our local machine to the remote directory and `/home/bxyz2` is the remote directory path in the cluster
3. Type the following command to copy a folder from the local directory to remote directory in the cluster:
    `Scp -r <file.txt> bxyz2@maui.rcdc.uh.edu: /home/bxyz2`
  Here the extra -r stands for recursive copy
#### 1.3.2 Transferring files from remote cluster directory to the local computer
1. Open the terminal on the cluster where the hostname is like `bxyz2@maui.rcdc.uh.edu`
2. Type the following command:
`scp bxyz2@maui.rcdc.uh.edu:<file.txt> /home/<local username>`
where scp stands for secure copy command, <file.txt> is the file that we want to transfer from   remote machine to the local directory and `/home/<local username>` is the local directory path in our local computer

## 1.4 Setting Up Environment for Machine Learning
It is necessary to setup a python environment using Anaconda in the cluster as we may not have sufficient permission to install dependencies to run our code. To tackle this problem, we can install anaconda in the cluster and create our virtual environment where we can install all the dependencies that are needed to run our code on the cluster. The method for installing anaconda and setting up the environment is explained below
1. Login to the server using the command `ssh -l bxyz2 maui.rcdc.uh.edu`
2. Install the anaconda distribution on the local Machine from the [website](https://www.anaconda.com/products/individual)
3. Run the command `scp ~/Download/Anaconda3-2020.07-Linux-x86_64.sh bxyz2@maui.rcdc.uh.edu:./`  on the  terminal of the local machine. It will copy anaconda3 installer to the home depository on the server.
4. On the terminal of the server i.e. the logged in terminal run the following command to install anaconda3 on the server
`chmod 777 Anaconda3-2019.07-Linux-x86_64.sh && ./Anaconda3-2019.07-Linux-x86_64.sh` 
5. To add conda to the path run the following command: `echo 'export PATH="~/anaconda3/bin:$PATH"' >> .bashrc && source .bashrc`
6. Once anaconda3 is installed and the base path is added we can create a virtual environment using the following command:`conda -create yourenvname python=3.6.8 `

Once the virtual environment is created, we can activate the environment using the command `conda activate yourenvname` and install all the dependencies required using command `conda install dependency`  

For more information on virtual environment please refer to the following [link](https://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/)


## 1.5 Running A Job on Maui Cluster
There are basically 2 ways of running a job on the Maui Cluster. One is through interactive run session where our connection to the server will be lost and our job will be terminated if the local computer goes to sleep. The other method is through scheduling where we have to write a batch script with details of the resources we need. Once we run the batch script, we will be provided with a JobID and will be notified through email when our job starts and ends. To learn more about the bash script please refer to the following [link](https://vitux.com/how-to-write-a-shell-script-in-ubuntu/) . It must be noted that Maui Cluster uses SLURM for job scheduling. Hence slurm commands will be used for running jobs on Maui Cluster. In this documentation only basic slurm commands will be covered that is needed for running the job. For more on slurm resources are provide in the resource section.  
#### 1.5.1 Scheduling Method
In this method we need to open the nano editor and write our commands in the editor and save it as < example_name>.sh. Inside this editor we mention all the resource allocation that is needed for the job. A batch script file looks like the one shown below
```
#!/bin/bash

#SBATCH -J write_test                   # Job name
#SBATCH -o result.o%j                   # slurm out file name

#SBATCH -N 1                            # number of nodes
#SBATCH --gres=gpu:2                    # number of GPUs
#SBATCH --ntasks-per-node=20            # processors per node
#SBATCH -t 00:05:00                     # time in hours
#SBATCH --mem-per-cpu=2048              # number of MB per processor
#SBATCH --mail-user=<useremail>@gmail.com
#SBATCH --mail-type=begin               # email me when the job starts
#SBATCH --mail-type=end                 # email me when the job finishes

module load tensorflow/1.14.0
python write_file.py
```

Once the batch script file is written and saved, we can run the file using the command `sbatch <example_name.sh>`. Once the job is completed the output of our program will be stored in the home directory of the remote cluster
#### 1.5.2 Interactive Method
In the interactive method simple commands such as follows are used to run the program interactively:
`srun -N 1 --ntasks-per-node=1 --gres=gpu:2 -t 120:00:00 --mem-per-cpu=2048 --pty bash -l`

Running command interactively is not a preferred method due to instability and inflexible resource allocation.
More on Interactive methods for running a job in dicussed in the [UH HPC Link](https://uh.edu/rcdc/support-services/user-guide/getting-started-clusters/#interactive2) under More resources section.


## 1.6 Examples
Running a Simple Tensorflow job on Maui and saving the model:
1.  Open the nano editor and copy the following python code to the editor and save it as test.py
```
# MLP for Pima Indians Dataset saved to single file
from numpy import loadtxt
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense
# load pima indians dataset
dataset = loadtxt("pima-indians-diabetes.csv", delimiter=",")
# split into input (X) and output (Y) variables
X = dataset[:,0:8]
Y = dataset[:,8]
# define model
model = Sequential()
model.add(Dense(12, input_dim=8, activation='relu'))
model.add(Dense(8, activation='relu'))
model.add(Dense(1, activation='sigmoid'))
# compile model
model.compile(loss='binary_crossentropy', optimizer='adam', metrics=['accuracy'])
# Fit the model
model.fit(X, Y, epochs=150, batch_size=10, verbose=0)
# evaluate the model
scores = model.evaluate(X, Y, verbose=0)
print("%s: %.2f%%" % (model.metrics_names[1], scores[1]*100))
# save model and architecture to single file
model.save("model.h5")
print("Saved model to disk")
```

2. Open the nano editor and copy the following batch script and save it as write.sh
```
#SBATCH -J tensorflow_job               # Job name
#SBATCH -o tensorflow_job.o%j           # slurm out file name

#SBATCH -N 1                            # number of nodes
#SBATCH --gres=gpu:2                    # number of GPUs
#SBATCH --ntasks-per-node=20            # processors per node
#SBATCH -t 00:10:00                     # time in hours:minutes:seconds
#SBATCH --mem-per-cpu=2048              # number of MB per processor
#SBATCH --mail-user=<username>@gmail.com
#SBATCH --mail-type=begin               # email me when the job starts
#SBATCH --mail-type=end                 # email me when the job finishes

module load tensorflow/1.14.0
python write_file.py
```
3. Run the following command to run the code: `sbatch write.sh` (Note: You also need to move your dataset to the cluster using scp command alredy discussed or by cloning your repository to the cluster home directory before running the code.)
4. Once we run the above command, we can find model.h5 file being created which we can use in the future computations
5. Other details about the program like the error messages else the accuracy percentage if the code runs without any error can be found in `output.txt` and `result.o%%%%`

## 1.7 Reference
1. [UH HPC Link](https://uh.edu/rcdc/support-services/user-guide/getting-started-clusters/#interactive2)
2. [slurm official page](https://slurm.schedmd.com/tutorials.html)
3. [slurm basic commands](https://rc.byu.edu/wiki/?id=SLURM+Commands)
4. [UH Research Computing Data Core](https://uh.edu/rcdc/support-services/user-guide/job-execution/#)
5. [University Of Utah HPC YouTube Videos](https://www.youtube.com/watch?v=LRJMQO7Ercw&list=PLPPvrxDFPZ41KLWMqqDJuXGs_kV7Juxkw&index=7)

#### Final Note: It’s highly suggested to go through the [UH HPC Link](https://uh.edu/rcdc/support-services/user-guide/getting-started-clusters/#interactive2) which is a quick start guide for sabine/Opuntia cluster by University of Houston. Sabine Cluster also uses slurm and most of the commands mentioned in the website are also valid for Maui except one exception mentioned below.

As per the testing conducted the following command in the batch script throws error and doesn’t work for the Maui Cluster. Make sure to remove the command before saving and running the batch script
`#SBATCH -p gpu`


# 2. Instructions to Use Moana
Moana doesn’t use any SLURM for scheduling of jobs and can be used with simple linux command line prompts. The details of using Moana Cluster is discussed below in details:

## 2.1 Getting Access To Moana
Similar to Maui to get access to Moana an email needs to be sent to Manjunatha Shenoy (mshenoy@central.uh.edu) along with a copy of the email to the professor. Access is granted typically in half a day. Once the access is granted it it possible to sign in to the cluster and use the GPU resource. The Sign in procedure to moana is very similar to that of Maui but for the sake of clarity will be discussed below again.

## 2.2 Logging-In to the Moana Cluster
For logging in to the Moana cluster the username and the hostname will be needed which will be provided with the access grant email.

#### 2.2.1 Moana Details
```
The Hostname: moana.ee.e.uh.edu
The username: bxyz2 (Username depends on the name of the user. I am using bxyz2 for convenience and for easy understanding)
```

#### Note: To login to Maui Cluster one needs to use Secure Shell(ssh) command available on Linux. Hence, it’s recommended to use a Linux OS for connecting to Maui Cluster for convenience. In case of Windows OS PuTTy can be used to login to the Maui Cluster but the complexity of the process goes on increasing as we proceed with running our job on the Cluster.

#### 2.2.2 Getting Access to Linux OS 
1. To get access to a Linux OS a request can be made to the professor to get remote access to Linux OS computers in the lab.
2. A Virtual Machine with Linux OS can be used on Windows to login into the Cluster. The detailed steps of setting up the virtual machine is explained in this [YouTube](https://www.youtube.com/watch?v=x5MhydijWmc&t=404s) video in detail.

#### 2.2.3 Login Using Ubuntu 20.04:
1. Connect to the UH VPN if trying to access the cluster outside the campus
2. Open the terminal first. Here the host name can be seen to be something like `<local username>@Desktop`
3. Type and run the command `ssh bxyz2@moana.ee.e.uh.edu`
4. A prompt for the password can be seen where the user needs to provide the cougarnet password.
5. If all the steps are followed appropriately then the user will get access to the cluster and the hostname can be seen changing to `bxyz2@moana.ee.e.uh.edu`

## 2.3 Transferring Data to the Cluster 
#### 2.3.1 Transferring files from local computer to the Cluster
1. Open the terminal on the local computer with the local host where the hostname is like `<local username>@Desktop`
2. Type the following command:
   `scp <file.txt> bxyz2@ moana.ee.e.uh.edu: /home/bxyz2`
where scp stands for secure copy command, <file.txt> is the file that we want to transfer from our local machine to the remote directory and `/home/bxyz2` is the remote directory path in the cluster
3. Type the following command to copy a folder from the local directory to remote directory in the cluster:
    `scp -r <file.txt> bxyz2@ moana.ee.e.uh.edu: /home/bxyz2`
  Here the extra -r stands for recursive copy
#### 2.3.2 Transferring files from remote cluster directory to the local computer
1. Open the terminal on the cluster where the hostname is like `bxyz2@moana.ee.e.uh.edu`
2. Type the following command:
`scp bxyz2@ moana.ee.e.uh.edu:<file.txt> /home/<local username>`
where scp stands for secure copy command, <file.txt> is the file that we want to transfer from remote machine to the local directory and `/home/<local username>` is the local directory path in our local computer

## 2.4 Setting Up Environment for Machine Learning
Similar to that of Maui we need to install anaconda in Moana and create a virtual environment to install all dependencies as we may not have sufficient permission to install all the dependencies on the cluster. The following are the steps for installing anaconda and setting up the environment:
1. Login to the server using the command   ssh -l bxyz2 maui.rcdc.uh.edu
2. Install the anaconda distribution on the local Machine from the [link](https://www.anaconda.com/products/individual)
3. Run the command `scp ~/Download/Anaconda3-2020.07-Linux-x86_64.sh bxyz2@maui.rcdc.uh.edu:./`  on the  terminal of the local machine
It will copy anaconda3 installer to the home repository on the server.
4. On the terminal of the server i.e. the logged in terminal run the following command to install anaconda3 on the server
`chmod 777 Anaconda3-2019.07-Linux-x86_64.sh && ./Anaconda3-2019.07-Linux-x86_64.sh`
5. To add conda to the path run the following command:
`echo 'export PATH="~/anaconda3/bin:$PATH"' >> .bashrc && source .bashrc`
6.  Once anaconda3 is installed and the base path is added we can create a virtual environment using the command using the following command:
`conda -create yourenvname python=3.6.8 `
7. Once the virtual environment is created, we can activate the environment using the command `conda activate yourenvname` and install all the dependencies required using command `conda install dependency`  


## 2.5 Running A Job on Moana Cluster
As already mentioned above running a job in moana is simple and involves usage of normal Linux command prompt. A step by step method for running a job on Moana is discussed below.
1. Once all the dependencies are installed in the virtual environment, the virtual environment can be activate using the command `$ conda activate <your environment name>`
2. Once the Environment is activated the machine learning codes that are needed to be run can be transferred to the cluster using the scp command discussed above along with the datasets needed to run the code.
3. Once all the files and datasets are in the cluster, command prompt can be used to run the code.
4. For example, if the name of my file is `cnn.py` then inorder to run the code following command can be used `$ python cnn.py`

## 2.6 Examples
For the purpose of demonstration, I am using a code for fitting and evaluating a CNN model on the MNIST dataset. The process is discussed in steps as follows for the ease of understanding
1. Open text editor using the command $nano write the entire code as given below:
```
# example of a cnn for image classification
from numpy import asarray
from numpy import unique
from numpy import argmax
from tensorflow.keras.datasets.mnist import load_data
from tensorflow.keras import Sequential
from tensorflow.keras.layers import Dense
from tensorflow.keras.layers import Conv2D
from tensorflow.keras.layers import MaxPool2D
from tensorflow.keras.layers import Flatten
from tensorflow.keras.layers import Dropout
# load dataset
(x_train, y_train), (x_test, y_test) = load_data()
# reshape data to have a single channel
x_train = x_train.reshape((x_train.shape[0], x_train.shape[1], x_train.shape[2], 1))
x_test = x_test.reshape((x_test.shape[0], x_test.shape[1], x_test.shape[2], 1))
# determine the shape of the input images
in_shape = x_train.shape[1:]
# determine the number of classes
n_classes = len(unique(y_train))
print(in_shape, n_classes)
# normalize pixel values
x_train = x_train.astype('float32') / 255.0
x_test = x_test.astype('float32') / 255.0
# define model
model = Sequential()
model.add(Conv2D(32, (3,3), activation='relu', kernel_initializer='he_uniform', input_shape=in_shape))
model.add(MaxPool2D((2, 2)))
model.add(Flatten())
model.add(Dense(100, activation='relu', kernel_initializer='he_uniform'))
model.add(Dropout(0.5))
model.add(Dense(n_classes, activation='softmax'))
# define loss and optimizer
model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy'])
# fit the model
model.fit(x_train, y_train, epochs=10, batch_size=128, verbose=0)
# evaluate the model
loss, acc = model.evaluate(x_test, y_test, verbose=0)
print('Accuracy: %.3f' % acc)
# make a prediction
image = x_train[0]
yhat = model.predict(asarray([image]))
print('Predicted: class=%d' % argmax(yhat))
```
2. Once the code is written save the file using ctrl+X and name the file as `cnn.py`
3. Please note that the dataset needed here is available in the tensorflow hence no transfer of dataset from local computer was needed.
4. Once the file `cnn.py` is ready it can be run using the command `$python cnn.py`
5. After the program runs successfully the following results can be seen
``` 
(28, 28, 1) 10
Accuracy: 0.987
Predicted: class=5
```

