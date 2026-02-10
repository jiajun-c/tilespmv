#compilers
CC=nvcc

#GLOBAL_PARAMETERS
MAT_VAL_TYPE = double


NVCC_FLAGS = -O3 -w -arch=compute_90 -code=sm_90 -gencode=arch=compute_90,code=sm_90

#ENVIRONMENT_PARAMETERS
CUDA_INSTALL_PATH = /usr/local/cuda-12.4

#includes
INCLUDES = -I$(CUDA_INSTALL_PATH)/include -I/staff/chengjiajun/workspace/TileSpMV/cuda-samples-11.1/Common

CUDA_LIBS = -L$(CUDA_INSTALL_PATH)/lib64  -lcudart
LIBS = $(CUDA_LIBS)

#options
OPTIONS = -Xcompiler -fopenmp -O3 #-std=c99

make:
	$(CC) $(NVCC_FLAGS) main.cu -o test $(INCLUDES) $(LIBS) $(OPTIONS) -D MAT_VAL_TYPE=$(MAT_VAL_TYPE)
