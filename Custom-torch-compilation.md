Work notes for compiling torch for older AMD cards, like gfx803.

Edit: A better version is available at https://cmdr2.org/notes/2025/01/1737566382/

Next steps:
1. Try compiling ROCm for gfx803 in the docker container
  - Write and run a test rocblas program to add two numbers (to isolate the problem): https://github.com/ROCm/rocBLAS-Examples/blob/develop/Level-1/dot/dot.cpp . see also: https://gist.github.com/cgmb/6ae0d118bf357fc4576a7568b85e1c45
    - failing that, compile rocblas with gfx803 override, and use that in the torch wheel.



---
```
# start docker
docker pull rocm/pytorch/rocm5.7_ubuntu20.04_py3.9_pytorch_1.13.1
docker run -it <image_id> bash

# create the venv
cd ~
curl -LsSf https://astral.sh/uv/install.sh | sh

## source the bash file for uv

uv venv --python 3.10 torch-gfx803
cd torch-gfx803
source bin/activate
ln -s /var/lib/jenkins/pytorch pytorch

# get builder
git clone https://github.com/pytorch/builder.git

cd pytorch

# fix 5.7-specific build issues
ln -s /usr/bin/patchelf /usr/local/bin/patchelf
mkdir -p .ci/docker/ci_commit_pins
echo "34f8189eae57a23cc15b4b4f032fe25757e0db8e" > .ci/docker/ci_commit_pins/triton-rocm.txt
echo "2.1.0" > .ci/docker/triton_version.txt

edit builder/manywheel/build_rocm.sh and remove the +{TRITON_SHORTHASH} suffix at the end of the script
or just comment out the entire triton block

# ccache
sudo apt install ccache

# env
export HSA_OVERRIDE_GFX_VERSION="8.0.3"
export ROC_ENABLE_PRE_VEGA="1"
export PYTORCH_ROCM_ARCH="gfx803"
export ROCM_ARCH="gfx803"
export TORCH_BLAS_PREFER_HIPBLASLT="0"
export USE_CUDA="0"
export USE_ROCM="1"
export USE_NINJA="1"
export FORCE_CUDA="1"
export DESIRED_CUDA="rocm5.7"
export DESIRED_PYTHON="3.10"
export PYTORCH_FINAL_PACKAGE_DIR="/root/torch-gfx803/wheels"
export PYTORCH_ROOT="/root/torch-gfx803/pytorch"

# build
~/torch-gfx803/builder/manywheel/build_rocm.sh

```

---
gaps:
- `sudo apt install libopenmpi-dev`

```
wget -O- https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB | gpg --dearmor | sudo tee /usr/share/keyrings/oneapi-archive-keyring.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/oneapi-archive-keyring.gpg] https://apt.repos.intel.com/oneapi all main" | sudo tee /etc/apt/sources.list.d/oneAPI.list
sudo apt update
sudo apt install intel-oneapi-mkl-devel=2024.0.0-49656

export LD_LIBRARY_PATH=/opt/intel/oneapi/mkl/2024.0/lib:$LD_LIBRARY_PATH
```

```
libmkl_core.so
libmkl_gf_lp64.so.2
libmkl_gnu_thread.so
libmkl_intel_lp64.so
libmpi.so.40
libopen-rte.so.40
```