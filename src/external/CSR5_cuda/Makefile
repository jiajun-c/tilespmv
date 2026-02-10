#compilers

#GLOBAL_PARAMETERS
VALUE_TYPE = double
NUM_RUN = 1

#ENVIRONMENT_PARAMETERS

#CUDA_PARAMETERS
#NVCC_FLAGS = -O3  -w -m64 -arch=sm_30
NVCC_FLAGS = -O3  -w -m64 -gencode=arch=compute_90,code=sm_90 -gencode=arch=compute_90,code=compute_90
CUDA_INSTALL_PATH = /usr/local/cuda-12.4
CUDA_INCLUDES = -I$(CUDA_INSTALL_PATH)/include -I/staff/chengjiajun/workspace/TileSpMV/cuda-samples-11.1/Common
CUDA_LIBS = -L$(CUDA_INSTALL_PATH)/lib64 -lcudart

cuda:
	nvcc $(NVCC_FLAGS) main.cu -o spmv $(CUDA_INCLUDES) $(CUDA_LIBS) -D VALUE_TYPE=$(VALUE_TYPE) -D NUM_RUN=$(NUM_RUN)
