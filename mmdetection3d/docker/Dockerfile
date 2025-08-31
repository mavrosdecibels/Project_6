ARG BASE_IMAGE="nvcr.io/nvidia/l4t-pytorch:r35.2.1-pth2.0-py3"
ARG PYTORCH="2.0.0"
ARG CUDA="11.4"
ARG CUDNN="8"

# Use NVIDIA's L4T PyTorch image for Jetson
FROM ${BASE_IMAGE}

# Set environment variables
ENV TORCH_CUDA_ARCH_LIST="8.7+PTX" \
    FORCE_CUDA="1"

# Install system dependencies
RUN apt-get update && \
    apt-get install -y \
    ffmpeg \
    libsm6 \
    libxext6 \
    git \
    ninja-build \
    libglib2.0-0 \
    libxrender-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
RUN pip install --upgrade pip
RUN pip install openmim
RUN mim install "mmengine" "mmcv>=2.0.0rc4, < 2.2.0" "mmdet>=3.0.0"

# Install MMDetection3D
RUN git clone https://github.com/open-mmlab/mmdetection3d.git -b dev-1.x /mmdetection3d
WORKDIR /mmdetection3d
RUN pip install --no-cache-dir -e .

# Set the working directory
WORKDIR /mmdetection3d