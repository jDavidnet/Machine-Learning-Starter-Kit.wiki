# Windows 10 (64 bit)
* Build 19042.685
* Version 20H2

## Setting up Git (2.30.0 -64-bit)
[Download Git](https://git-scm.com/download/win)

### Installation Settings
* [ x ] **Check daily fort Git for Windows updates**
    * *you might want to select a different editor, maybe [Sublime Text](https://www.sublimetext.com/)*
* [ x ] **Override the default branch name for new repositories**
    * `main` *- [Renaming the default branch from master](https://github.com/github/renaming)*
* [ x ] **Git from the command line and also from 3rd-party software**
* [ x ] **Use the OpenSSL library**
* [ x ] **Checkout Windows-style, commit Unix style line endings**
* [ x ] **Use MinTTY (the default terminal of MSYS2)**
* [ x ] **Default (fast-forward or merge)**
* [ x ] **Git Credential Manager Core**
    * *- the Git Credential Manager Core (Git CMC) is only used for HTTPS protocols, you should use SSH whenever possible anyways, so it might be possible to use the `None` option, but for now just install the (New!) one.*
* [ x ] **Enable file system caching**
* [ x ] **Enable symbolic links**
* [ x ] **Enable experimental support for pseudo consoles**
    * *this seems like a nice feature, but let's see if it's too buggy, I think the dev cycle on this feature will be fast and if you update git regularly I expect this to be very usable over time.*
* Click - `Install`

### GitHub SSH
1. [GitHub: Connecting to GitHub with SSH](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh) - make sure to select the correct tab that matches your OS.
2. [How to Launch Sublime Text on Windows from Git Bash](https://www.freecodecamp.org/news/how-to-launch-sublime-text-from-your-terminal/) - do this or something like this to use a modern GUI Text editor instead of vim

## Python
> **WARNING:** Installing Python from the windows store will cause problems.
1. [Download and Install Python 3.8.x](https://www.python.org/downloads/) *- Python 3.8.7 - Released 2020-12-21*
2. Check
    * [ x ] `Add Python 3.8 to PATH`
3. Click - `Install Now`
4. Click - `Disable path length limit`
    * Python may not provide this option during the installation process. If this happens, continue the installation and we will correct this during the Tensorflow installation process.
5. Open `Git Bash` and type `$ python --version`
it should read `Python 3.8.7`

## Tensorflow on the CPU Only
> **NOTICE:** *the directions below have corrected a few minor errors with the TensorFlow.org instructions, use this page as a reference when following their directions.*
1. visit [TensorFlow: Install TensorFlow with pip](https://www.tensorflow.org/install/pip#windows)
2. verify python and pip are installed
```bash
$ python3 --version
$ pip3 --version
```
3. Download and Install the *Microsoft Visual C++ Redistributable for Visual Studio 2015, 2017 and 2019*
    * *Restart your computer*
4. Make sure **LONG PATHS ARE ENABLED**, if you didn't do this when you installed python fix it now
    * Tensorflow may not provide this option during the installation process. If this is the case, [enable the NTFS long paths policy](https://superuser.com/questions/1119883/windows-10-enable-ntfs-long-paths-policy-option-missing) using Gpedit.msc.
    * If Gpedit.msc is not found, it may be due to your windows edition. For Windows 10 Home users, [enable Gpedit.msc](https://www.itechtics.com/enable-gpedit-windows-10-home/) with the GPEdit Installer.
5. Launch the Command Prompt in **Administrator Mode**  *- if you do not, you will get a permissions error*s
6. Create a Python Virtual Environment
```
C:\>  python -m venv --system-site-packages .\venv
C:\>  .\venv\Scripts\activate
```
7. Update Pip in the virtual environment
```
(venv) C:\>  pip install --upgrade pip
(venv) C:\>  pip list
```
8. Install Tensorflow with Pip in the venv
```
(venv) C:\>  pip install --upgrade tensorflow
```
9. Verify the install of tensorflow
```
(venv) C:\>  python -c "import tensorflow as tf;print(tf.reduce_sum(tf.random.normal([1000, 1000])))"
```
> ***WARNING:*** *the print out below is showing that it found 2 GPUs, but that the CUDA libraries are not installed yet.* 
```
2021-01-05 23:12:57.019318: W tensorflow/stream_executor/platform/default/dso_loader.cc:60] Could not load dynamic library 'cudart64_110.dll'; dlerror: cudart64_110.dll not found
2021-01-05 23:12:57.019555: I tensorflow/stream_executor/cuda/cudart_stub.cc:29] Ignore above cudart dlerror if you do not have a GPU set up on your machine.
2021-01-05 23:13:03.423649: I tensorflow/compiler/jit/xla_cpu_device.cc:41] Not creating XLA devices, tf_xla_enable_xla_devices not set
2021-01-05 23:13:03.445551: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library nvcuda.dll
2021-01-05 23:13:03.596908: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1720] Found device 0 with properties:
pciBusID: 0000:08:00.0 name: GeForce RTX 2080 Ti computeCapability: 7.5
coreClock: 1.635GHz coreCount: 68 deviceMemorySize: 11.00GiB deviceMemoryBandwidth: 573.69GiB/s
2021-01-05 23:13:03.597218: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1720] Found device 1 with properties:
pciBusID: 0000:42:00.0 name: GeForce RTX 2080 Ti computeCapability: 7.5
coreClock: 1.635GHz coreCount: 68 deviceMemorySize: 11.00GiB deviceMemoryBandwidth: 573.69GiB/s
2021-01-05 23:13:03.600776: W tensorflow/stream_executor/platform/default/dso_loader.cc:60] Could not load dynamic library 'cudart64_110.dll'; dlerror: cudart64_110.dll not found
2021-01-05 23:13:03.602985: W tensorflow/stream_executor/platform/default/dso_loader.cc:60] Could not load dynamic library 'cublas64_11.dll'; dlerror: cublas64_11.dll not found
2021-01-05 23:13:03.603875: W tensorflow/stream_executor/platform/default/dso_loader.cc:60] Could not load dynamic library 'cublasLt64_11.dll'; dlerror: cublasLt64_11.dll not found
2021-01-05 23:13:03.605145: W tensorflow/stream_executor/platform/default/dso_loader.cc:60] Could not load dynamic library 'cufft64_10.dll'; dlerror: cufft64_10.dll not found
2021-01-05 23:13:03.607321: W tensorflow/stream_executor/platform/default/dso_loader.cc:60] Could not load dynamic library 'curand64_10.dll'; dlerror: curand64_10.dll not found
2021-01-05 23:13:03.608330: W tensorflow/stream_executor/platform/default/dso_loader.cc:60] Could not load dynamic library 'cusolver64_10.dll'; dlerror: cusolver64_10.dll not found
2021-01-05 23:13:03.611572: W tensorflow/stream_executor/platform/default/dso_loader.cc:60] Could not load dynamic library 'cusparse64_11.dll'; dlerror: cusparse64_11.dll not found
2021-01-05 23:13:03.616603: W tensorflow/stream_executor/platform/default/dso_loader.cc:60] Could not load dynamic library 'cudnn64_8.dll'; dlerror: cudnn64_8.dll not found
2021-01-05 23:13:03.616757: W tensorflow/core/common_runtime/gpu/gpu_device.cc:1757] Cannot dlopen some GPU libraries. Please make sure the missing libraries mentioned above are installed properly if you would like to use GPU. Follow the guide at https://www.tensorflow.org/install/gpu for how to download and setup the required libraries for your platform.
Skipping registering GPU devices...
```
Here is where it shows tensorflow skipping to a CPU only configuration
```
2021-01-05 23:13:03.622086: I tensorflow/core/platform/cpu_feature_guard.cc:142] This TensorFlow binary is optimized with oneAPI Deep Neural Network Library (oneDNN) to use the following CPU instructions in performance-critical operations:  AVX2
To enable them in other operations, rebuild TensorFlow with the appropriate compiler flags.
2021-01-05 23:13:03.624482: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1261] Device interconnect StreamExecutor with strength 1 edge matrix:
2021-01-05 23:13:03.624638: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1267]
2021-01-05 23:13:03.628742: I tensorflow/compiler/jit/xla_gpu_device.cc:99] Not creating XLA devices, tf_xla_enable_xla_devices not set
```
> ***SUCCESS - TensorFlow is working on the CPU***
```
tf.Tensor(-485.65027, shape=(), dtype=float32)
```
10. deactive the venv when you are done using tensorflow
```
(venv) C:\>  deactivate
```
## TensorFlow with the GPU(s) and installing CUDA
To use CUDA on your system, you will need the following installed:
* a CUDA-capable GPU
* a supported version of Microsoft Windows
* a supported version of Microsoft Visual Studio
* the NVIDIA CUDA Toolkit (available at http://developer.nvidia.com/cuda-downloads)

1. install Microsoft Visual Studio 2019 (?community) (13 GB - 15.5 GB)
    * this will install the MicroSoft Visual studio Compiler (MSVC) Version 192x (< is this supposed to be v142.x)
    * Install the following components (Workloads)
      * Python development, uncheck Python 3 64-bit (3.7.8)
      * Desktop development with C++ * - Windows 10 SDK (10.0.xxxxx.0) might be **optional** if you want to save space *
      * Data science and analytical applications
      * (optional) Data storage and processing
    * Install the following Individual components
      * Code tools: Git for Windows, GitHub extension for Visual Studio
    * Choose: Download, then Install  *- you may have applications open that will block MSVS from installing, and this will improve reliability*
2. [Download the CUDA Toolkit](http://developer.nvidia.com/cuda-downloads)
    * choose the local installer
    * cuda_11.2.0_460.89_win10.exe
    * Express (recommended)
3. Update your PATH
```
C:>  SET PATH=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.2\bin;%PATH%
C:>  SET PATH=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.2\extras\CUPTI\lib64;%PATH%
C:>  SET PATH=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.2\include;%PATH%
```
4. Install the cuDNN for Windows v8.0.5 ( November 9th, 2020) for CUDA 11.1
    * [cuDNN Installation Guide](https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html)
    * [cuDNN Installation Guide for Windows 10 x64](https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html#installwindows)
      * basically unzip the files to a dir
      * then copy the files in `bin` dir to the bin dir here `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\11.2\bin`
      * then copy the files in `include` dir to the include dir here `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\11.2\include`
      * then copy the files in `lib\x64` dir to the lib\x64 dir here `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\vx.x\lib\x64`
      * you can probably skip step 4
      * step 5 is only when you have your own project, so skip for now
5. Fix cusolver64_10.dll Bug
    * navigate to `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.2\bin`
    * make copy of `cusolver64_11.dll` and rename to `cusolver64_10.dll`  *( another solution might be to use the older dll, but that's no fun )*
6. Verify that everything is working
```
C:\>  .\venv\Scripts\activate
(venv) C:\>  python -c "import tensorflow as tf;print(tf.reduce_sum(tf.random.normal([1000, 1000])))"

```
Loading tensorflow libraries.
```
2021-01-06 02:01:42.047540: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cudart64_110.dll
2021-01-06 02:01:45.450766: I tensorflow/compiler/jit/xla_cpu_device.cc:41] Not creating XLA devices, tf_xla_enable_xla_devices not set
2021-01-06 02:01:45.452129: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library nvcuda.dll
```
Finding GPU(s) with those libraries, and testing memory bandwidth as a validation step
```
2021-01-06 02:01:45.571729: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1720] Found device 0 with properties:
pciBusID: 0000:08:00.0 name: GeForce RTX 2080 Ti computeCapability: 7.5
coreClock: 1.635GHz coreCount: 68 deviceMemorySize: 11.00GiB deviceMemoryBandwidth: 573.69GiB/s
2021-01-06 02:01:45.572007: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1720] Found device 1 with properties:
pciBusID: 0000:42:00.0 name: GeForce RTX 2080 Ti computeCapability: 7.5
coreClock: 1.635GHz coreCount: 68 deviceMemorySize: 11.00GiB deviceMemoryBandwidth: 573.69GiB/s
```
loading and linking to the CUDA Tool Kit and the cuDNN libraries
```
2021-01-06 02:01:45.574412: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cudart64_110.dll
2021-01-06 02:01:45.589156: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cublas64_11.dll
2021-01-06 02:01:45.589402: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cublasLt64_11.dll
2021-01-06 02:01:45.597047: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cufft64_10.dll
2021-01-06 02:01:45.599978: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library curand64_10.dll
2021-01-06 02:01:45.623948: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cusolver64_10.dll
2021-01-06 02:01:45.629711: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cusparse64_11.dll
2021-01-06 02:01:45.632931: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cudnn64_8.dll
```
DLL Loading complete
```
2021-01-06 02:01:45.633276: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1862] Adding visible gpu devices: 0, 1
2021-01-06 02:01:45.634723: I tensorflow/core/platform/cpu_feature_guard.cc:142] This TensorFlow binary is optimized with oneAPI Deep Neural Network Library (oneDNN) to use the following CPU instructions in performance-critical operations:  AVX2
To enable them in other operations, rebuild TensorFlow with the appropriate compiler flags.
2021-01-06 02:01:46.385183: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1720] Found device 0 with properties:
pciBusID: 0000:08:00.0 name: GeForce RTX 2080 Ti computeCapability: 7.5
coreClock: 1.635GHz coreCount: 68 deviceMemorySize: 11.00GiB deviceMemoryBandwidth: 573.69GiB/s
2021-01-06 02:01:46.385480: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1720] Found device 1 with properties:
pciBusID: 0000:42:00.0 name: GeForce RTX 2080 Ti computeCapability: 7.5
coreClock: 1.635GHz coreCount: 68 deviceMemorySize: 11.00GiB deviceMemoryBandwidth: 573.69GiB/s
```
tensorflow does another gut check, everything is ok.
now it loads the dlls one more time and then executes the test code
```
2021-01-06 02:01:46.387182: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cudart64_110.dll
2021-01-06 02:01:46.387941: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cublas64_11.dll
2021-01-06 02:01:46.388662: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cublasLt64_11.dll
2021-01-06 02:01:46.389292: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cufft64_10.dll
2021-01-06 02:01:46.389963: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library curand64_10.dll
2021-01-06 02:01:46.390716: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cusolver64_10.dll
2021-01-06 02:01:46.391336: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cusparse64_11.dll
2021-01-06 02:01:46.391994: I tensorflow/stream_executor/platform/default/dso_loader.cc:49] Successfully opened dynamic library cudnn64_8.dll
2021-01-06 02:01:46.392906: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1862] Adding visible gpu devices: 0, 1
2021-01-06 02:01:48.295517: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1261] Device interconnect StreamExecutor with strength 1 edge matrix:
2021-01-06 02:01:48.295687: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1267]      0 1
2021-01-06 02:01:48.297377: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1280] 0:   N Y
2021-01-06 02:01:48.298128: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1280] 1:   Y N
2021-01-06 02:01:48.299869: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1406] Created TensorFlow device (/job:localhost/replica:0/task:0/device:GPU:0 with 9326 MB memory) -> physical GPU (device: 0, name: GeForce RTX 2080 Ti, pci bus id: 0000:08:00.0, compute capability: 7.5)
2021-01-06 02:01:48.302045: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1406] Created TensorFlow device (/job:localhost/replica:0/task:0/device:GPU:1 with 9326 MB memory) -> physical GPU (device: 1, name: GeForce RTX 2080 Ti, pci bus id: 0000:42:00.0, compute capability: 7.5)
2021-01-06 02:01:48.303092: I tensorflow/compiler/jit/xla_gpu_device.cc:99] Not creating XLA devices, tf_xla_enable_xla_devices not set
```
code init complete, execute code
```
tf.Tensor(1932.0338, shape=(), dtype=float32)
```
***SUCCESS:*** * the GPU(s) are working! *

## TensorFlow with AMD GPUs

* https://community.amd.com/t5/hsa/tensorflow-with-amd-gpu/td-p/199925

> You can use AMD Rocm but it will work not work on Windows.

## PyTorch
### PyTorch for CUDA / GPU
> **WARNING:** *Install this after TensorFlow so you can **match** the library versions of CUDA*
> **WARNING:** *PyTorch does not yet support CUDA 11.2, and is limited to to CUDA 11.0*
1. Install CUDA 11.0 along side CUDA 11.2
2. Install PyTorch 1.7.1
```bash
$  pip install torch===1.7.1+cu110 torchvision===0.8.2+cu110 torchaudio===0.7.2 -f https://download.pytorch.org/whl/torch_stable.html
```

### Pytorch for CPU
```bash
$  pip install torch==1.7.1+cpu torchvision==0.8.2+cpu torchaudio===0.7.2 -f https://download.pytorch.org/whl/torch_stable.html
```

## Install Jupyter Notebook
```bash
$  pip install notebook
```