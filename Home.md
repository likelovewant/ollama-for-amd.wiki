Welcome to the ollama-for-amd wiki!

## Aims, 
 The purpose of this post is to extend support for GPUs that Ollama Official does not currently cover due to the AMD official rocms limits on Windows. Hence, in this thread, we aim to remove GPU limitations mentioned by Ollama and include support for additional AMD graphics card models not listed yet officially. Please note, this assistance is provided on a voluntary basis.

If you need help with an issue, kindly provide the serve logs in issue section. Thank you for your cooperation and being a part of this
community effort.

If you require any help, kindly share your error logs within the issue section. Without these details, offering effective support may be challenging. Your cooperation in providing comprehensive information will greatly facilitate our ability to assist you. Thank you for understanding and contributing to this community effort.

## Tips
Tips， if you are not a coder ,you may skip those steps to use the demo release version in last steps and replace the `rocblas files` in 
`Rocblas Support Section`

## Development

Make preparation as guide on [development.md on windows
](https://github.com/ollama/ollama/blob/main/docs/development.md#windows)

Note:make sure you have [Strawberry Perl](https://strawberryperl.com/) installed , (as recommed by ByronLeeeee , if you come across the issue during build  `ninja: build stopped: subcommand failed`.,move the enviroment path for strawberryperl before the [MinGW-w64](https://www.mingw-w64.org/))

## Download  
git clone ollama repo 
```
git clone https://github.com/ollama/ollama.git
```
or git clone from this repo with the edited version.

## Edit

Then edit the file
```
https://github.com/ollama/ollama/blob/main/llm/generate/gen_windows.ps1
```
add your gpu on the gpu list.

official support list  
` "gfx900"   "gfx906:xnack-"   "gfx908:xnack-" "gfx90a:xnack+" "gfx90a:xnack-"   "gfx940" "gfx941"  "gfx942"    "gfx1010""gfx1012"  "gfx1030" "gfx1100""gfx1101" "gfx1102"`

example extra list add on this repo. 

`"gfx803" "gfx902"  "gfx90c:xnack-""gfx940" "gfx941" "gfx942" "gfx1010:xnack-" "gfx1011" "gfx1012:xnack-" "gfx1030" "gfx1031"  "gfx1032""gfx1034" "gfx1035" "gfx1036" "gfx1103" `


## Rocblas support
Make sure your have Hip SDK availble(Install HIP SDK 5.7 from https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html and have rocblas supported .) Currenly Hip SDK FOR 6.1.2 not support . and will be support if there is provn speed benefit .


A list of compatible GPUs can be found [here](https://rocm.docs.amd.com/projects/install-on-windows/en/develop/reference/system-requirements.html).  
if support ,please use the ollama official version.you don't need to build anything except you want to learn how to build . (ie,gfx906,gfx1030,gfx1100,gfx1101,gfx1102)

If your GPU is not on the list, you may need to build your own roclabs, please follow the instructions in [learn how to build rocblas](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/wiki)

Or find the available rocblas for [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU)， chose only one of them if your gpu show up in several packages.

`gfx803、gfx900、gfx1010、gfx1031、gfx1032` on [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/blob/main/rocBLAS-HIP5.7.1-win.rar)

`gfx1010、gfx1011、gfx1012、gfx1030、gfx1031、gfx1032、gfx1034、gfx1035、gfx1036、gfx1100、gfx1101、gfx1102、gfx1103` on [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/blob/main/Rocm%20rocblas%20HIP5.7.0.V2.7z)( around 20MB , unziped up to 1.6G)

`gfx1033` on [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/blob/main/rocBLAS-HIP5.7.0-win.7z)
`gfx1035` on [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/blob/main/gfx1035%20amd680%20rembrandt%20V2.7z)

`gfx902` on [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/blob/main/rocblas%20for%20gfx902.7z)
`gfx940;gfx941;gfx942`[here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/blob/main/rocblas%20for%20gfx940_%20gfx941_%20gfx942.7z)
`gfx90c:`on [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/blob/main/rocblas%20for%20gfx90c%20workable.7z))
`gfx1010:xnack-`on [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/blob/main/rocblas%20for%20gfx1010-%20xnack-%20with%20building%20guide.7z)
`gfx1012:xnack-`on [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/blob/main/rocblas%20for%20gfx1012%EF%BC%9Axnack-%20with%20building%20guide.7z)


For others , please build yourself or search from others source .you may also leave a message on issues to get gupport from community

Place `rocblas.dll` into `C:\Program Files\AMD\ROCm\5.7\bin`( this fold will appear after install HIP SKD ) replace the origianl one ,replace `library `within `rocblas\library` , 

After done .

## Build 
Then follow the guide [here](https://github.com/ollama/ollama/blob/main/app/README.md)


If you want to build the installer, youll need to install https://jrsoftware.org/isinfo.php

In the top directory of this repo, run the following powershell script to build the ollama CLI, ollama app, and ollama installer.

run 

`$env:CGO_ENABLED="1"`


`powershell -ExecutionPolicy Bypass -File .\scripts\build_windows.ps1`

after done the installer `OllamaSetup.exe` will available in the dist folder .

run the installer , its will work as exactly as the official release one .

## Demo release version.

If you want to test whether its works before build .please download and install the demo release from [release page](https://github.com/likelovewant/ollama-for-amd/releases)

As guide in above `Rocblas Support`  replace files in the ollama program folder with your gpu arch `rocblas.dll` file and `library` folder，eg. the file in （`C:\Users\usrname\AppData\Local\Programs\Ollama\rocm`） this report will not update regulary ,serve an example only .

Note: For` gfx1103( AMD 780M`, you don't need to replace anything , it's nativly support by this repo. gfx803 reported partily working due to it hip memory wrongly detected ,that's a bug in llama.cpp , expect support untill llama.cpp fix its issue.


Note2：Please first try the new build rocblas and library for gfx90c:xnack-,gfx1010:xnack-, gfx1012:xnack-
if can not get your gpu running , then try the following steps
For `gfx90c` features with `xnack-` and other arch like` gfx1012:xnack-`, need to add this HSA_OVERRIDE_GFX_VERSION=9.0.12 in your System Variables .And HSA_OVERRIDE_GFX_VERSION=10.1.2 for gfx1012 . More information , you may refer it [How to set the path and environment variables in Windows](https://www.computerhope.com/issues/ch000549.htm)
and start the server in `C:\Users\usrname\AppData\Local\Programs\Ollama\ollama_runners\rocm_v5.7`:
```
./ollama serve
```
Finally, in a separate shell, run a model(eg):
```
./ollama run llama3
```

### Note: Don't click the update 
##  Update

if you use this demo relesase version. Don't not clik the update if the ollama pop up undate available .The update came from ollama official , instead ,you need to came back this release page to manuly download the udpate one . otherwise , your ollama will only run on your cpu rather than your gpu. 


