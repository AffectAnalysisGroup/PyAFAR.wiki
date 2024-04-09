## How to Download
Download the .whl file of the latest version from PyAFAR's [release](https://github.com/AffectAnalysisGroup/PyAFAR/releases) website.

## Dependencies
In your terminal, run the following code to install PyAFAR:

```
conda env create -n pyafar python=3.7 # and activate the environment; rest of the steps are to be done in the environment
conda install conda-forge:dlib
conda install cmake
pip install PyAFAR-1.0-py3-none-any.whl
```

If you are installing PyAFAR on Ubuntu, you may need additional requirements below:

```
sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
sudo apt install g++-11
```

We encourage users to install CUDA on their own. PyAFAR GPU capabilities work only on Ubuntu or WSL2.

## Downloading models

Once PyAFAR is installed from the above code, type `download_models` from your terminal to download AU prediction models. This should take some time depending on your internet speed.