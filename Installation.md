## How to Download
Download the .whl file of the latest release from PyAFAR's [release](https://github.com/AffectAnalysisGroup/PyAFAR/releases) website. If you wish to use the GPU version of PyAFAR use the latest release that ends with `gpu` tag otherwise select `cpu`.

## Dependencies
The following steps will help PyAFAR installation.

1. Create a python3.7 environment and activate it
```
conda env create -n pyafar python=3.7
conda activate pyafar
```

2. Install dlib and make
```
conda install conda-forge:dlib
conda install cmake
```

If you are installing on Ubuntu, dlib may need additional requirements below:

```
sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
sudo apt install g++-11
```

3. Install PyAFAR

```
pip install PyAFAR-1.0-py3-none-any.whl
```

We encourage users to install CUDA on their own. PyAFAR GPU capabilities work only on Ubuntu or WSL2.

## Downloading models

Once PyAFAR is installed from the above code, type `download_models` from your terminal to download AU prediction models. This should take some time depending on your internet speed.