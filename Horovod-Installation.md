## Enabling Distributed Data Parallel (DDP) with Horovod

Here's how to enable Distributed Data Parallel (DDP) with Horovod for OPUS-ET, a popular framework for distributed deep learning:
First of all, you should clone horovod from https://github.com/horovod/horovod.
After cloning, switch to the horovod directory and activate the OPUS-ET environment,
```conda activate opuset```

**Install Dependencies:** 

Our goal is building a Horovod with openmpi and nccl support for pytoch. You should have those dependencies installed on your cluster.
The recommended version of openmpi is openmpi/4.0.2. You can normaly load them by ```module load openmpi``` on a cluster.
Other dependencies include, cudatoolkit and nccl, which can be installed via ```conda```. For example,
```
conda install nvidia/label/cuda-11.3.1::cuda-toolkit
conda install -c conda-forge nccl=2.8.4.1
```
will install the ```cuda-toolkit``` and ```nccl``` into your environment. Here, we suppose the cuda version
of your OPUS-ET evironment is 11.3.1 .
Next, you should have ```cmake 3.26.4``` and ```gcc >= 8``` for compiling horovod. 
you can load them via ```module load cmake``` and ```module load gcc```.

For pytorch 2.6.0, we recommend using ```gcc 12```. On a cluster,

**Compilatition:**
After all dependencies are installed, you can start compiling horovod by
```
HOROVOD_NCCL_LINK=SHARED HOROVOD_HOROVOD_BUILD_CUDA_CC_LIST=70 HOROVOD_CUDA_HOME=/work/home/nifengyun/.conda/envs/opuset/ HOROVOD_NCCL_INCLUDE=/work/home/nifengyun/.conda/envs/opuset/include HOROVOD_NCCL_LIB=/work/home/nifengyun/.conda/envs/opuset/lib/ HOROVOD_GPU_OPERATIONS=NCCL HOROVOD_WITH_PYTORCH=1 HOROVOD_WITHOUT_TENSORFLOW=1 HOROVOD_WITHOUT_GLOO=1 python setup.py install
```
Rember to change HOROVOD_HOROVOD_BUILD_CUDA_CC_LIST=70 according to your gpu, and replace the paths in the above command according to the directory of your environment. 

This command will compile and install Horovod.
After compilation is completed, you can check your horovod installation by
```
horovodrun -cb
```
The expected output is
```
Horovod v0.24.3:

Available Frameworks:
    [ ] TensorFlow
    [X] PyTorch
    [ ] MXNet

Available Controllers:
    [X] MPI
    [ ] Gloo

Available Tensor Operations:
    [X] NCCL
    [ ] DDL
    [ ] CCL
    [X] MPI
    [ ] Gloo
```
Then you are have Horovod installed and can start using DDP for training OPUS-ET.

If you are using pytorch 2.6.0, you should modify the file ```horovod/torch/CMakeLists.txt```
```
 # Create library
 set_output_dir()
 add_library(${PYTORCH_TARGET_LIB} SHARED ${SOURCES} ${PYTORCH_SOURCES})
 target_compile_features(${PYTORCH_TARGET_LIB} PUBLIC cxx_std_17)
 target_include_directories(${PYTORCH_TARGET_LIB} PRIVATE "${EIGEN_INCLUDE_PATH}")
 target_include_directories(${PYTORCH_TARGET_LIB} PRIVATE "${FLATBUFFERS_INCLUDE_PATH}")
 target_link_libraries(${PYTORCH_TARGET_LIB} ${LINKER_LIBS} ${PYTORCH_LINKER_LIBS})
```
by adding a new line ```target_compile_features(${PYTORCH_TARGET_LIB} PUBLIC cxx_std_17)``` to the corresponding location.
This makes the horovod compilation be compitable with ATen in pytorch 2.6.0.