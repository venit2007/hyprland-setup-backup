# HYPRLAND 0.54.0 BUILD RECIPE (NVIDIA RTX 4050)
Date: April 2026

## 1. COMPILER SETUP
Before building any component, run these exports:
export CC=gcc-14
export CXX=g++-14
export PATH=$HOME/.local/bin:/usr/local/bin:$PATH

## 2. BUILD COMMANDS
Use these flags for C++23 compatibility on Ubuntu 24.04:
cmake -DCMAKE_BUILD_TYPE:STRING=Release -DCMAKE_CXX_FLAGS="-std=c++23" -B build
cmake --build ./build --config Release --target all -j$(nproc)

## 3. NVIDIA FIXES
Ensure these are in your start-hyprland.sh:
- LIBVA_DRIVER_NAME=nvidia
- GBM_BACKEND=nvidia-drm
- WLR_NO_HARDWARE_CURSORS=1
