While ROCm 5 is no longer officially supported by Ollama, you can still enable it if needed.  For a
complete guide on setting up ROCm 5, please refer to the wiki instructions [wiki](https://github.com/likelovewant/ollama-for-amd/wiki). This page will focus specifically on building Ollama with ROCm 5.7 on Windows.

## **ROCm Support**
## 3, Prepare ROCm
* Ensure you have a compatible Hip SDK installed. Install HIP SDK 5.7.1 from
[hip-sdk](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html).

* **Important( necessary when you build with rocm5.7( eg, gfx803 ,gfx90c,...):** Currently, HIP SDK 5.7 is out of supported. can be enabled by change the `amdhip64_6.dll` to `amdhip64.dll` in [line 38 amd_hip_windows.go](https://github.com/ollama/ollama/blob/main/discover/amd_hip_windows.go) and line 27,change the `C:\\Program Files\\AMD\\ROCm\\6.1\\bin"` to `C:\\Program Files\\AMD\\ROCm\\5.7\\bin"` in [line 26 /discover/amd_windows.go](https://github.com/likelovewant/ollama-for-amd/blob/main/gpu/amd_windows.go)

* **Enable [HSA_OVERRIDE_GFX_VERSION](https://github.com/likelovewant/ollama-for-amd/wiki/Enable-HSA_OVERRIDE_GFX_VERSION-in-CODE) edits，optional for some undetected device in self-build, eg, gfx90c or gfx90c:xnack-:**  , More refer to [Previous-Ollama-Build-Steps]( https://github.com/likelovewant/ollama-for-amd/wiki/Previous-Ollama-Build-Steps)

**Official AMD ROCm Supported GPUs:**
You can find a complete list of officially supported GPUs here:
[rocm.docs.amd.com](https://rocm.docs.amd.com/projects/install-on-windows/en/develop/reference/system-requirements.html)

For **supported GPUs**, please use the official ROCm version from AMD also the Ollama Official. You don't need to build anything unless you
want to learn how. (Examples:gfx900 gfx940 gfx941 gfx942 gfx1010 gfx1012 gfx1030 gfx1100 gfx1101 gfx1102)

**If your GPU is not on the list:**
* **Try pre-built ROCm libraries:**
    * Some pre-built `rocblas` libraries are available for specific GPUs at:

[ROCmLibs for HIP SDK 5.7](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.5.7)

>  [!NOTE]
> * **ROCm 5.7 Compatibility Issue:** The latest `llama.cpp` upstream version has broken support for ROCm 5.7 during
local testing.

> * **Temporary Workaround:** There is a workaround to fix this issue. by copying the following files from
ROCm 6.1 (or any other llvm with clang) (located at `C:\Program Files\AMD\ROCm\6.1\bin`) to ROCm 5.7 (located at `C:\Program
Files\AMD\ROCm\5.7\bin`):

    * `clang.exe` `clang++.exe` `clang-cl.exe`  `clang-format.exe` `clang-offload-bundler.exe`

   Additionally, copy the entire directory " 19" from `C:\Program Files\AMD\ROCm\6.1\lib\clang` to `C:\Program
Files\AMD\ROCm\5.7\lib\clang`.
   

 * Choose the appropriate library based on your GPU model (e.g., `gfx902`, `gfx1032`).

**Building ROCm libraries:**
* You may need to build `rocblas` yourself if a pre-built version is not available for your GPU.
* Refer to the [Rocm documentation](https://docs.amd.com/en/rocm) for detailed building instructions. [learn how to build rocblas](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/wiki)


**Installing and Replacing Libraries:**

1. **Install HIP SDK:** This will create a `C:\Program Files\AMD\ROCm\5.7\bin` folder.
2. **Place `rocblas.dll` in the `C:\Program Files\AMD\ROCm\5.7\bin` folder.** Replace any existing `rocblas.dll`.
3. **Replace `library` within `rocblas\library`:** This ensures your code uses the correct library files.
4. **Add `bin` in the PATH:** eg , C:\Program Files\AMD\ROCm\5.7\bin\ to `Path`( systeme envrimental , PATH , most people forgot this)

(change the path to 5.7 if you want to work on HIP 5.7 )


## 4 , Building the ollama.exe:**

**ROCm 5.7 (HIPSDK 5.7) Build Instructions:**

*  Build with ROCm 5.7 and HIPSDK 5.7 **only if HipSDK 6 does not support your GPU architecture**.
*  For building instructions, refer to the official `llama.cpp` documentation:
[llama.cpp/build.md#hip](https://github.com/ggerganov/llama.cpp/blob/master/docs/build.md#hip)

```
set PATH=%HIP_PATH%\bin;%PATH%
  
cmake -S . -B build -G Ninja -DAMDGPU_TARGETS="gfx803;gfx900:xnack-" -DGGML_HIP=ON -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_BUILD_TYPE=Release -DCMAKE_POLICY_VERSION_MINIMUM=3.5
  
cmake --build build --config Release -j 8
```

After build.

## 5, Start Server
you can start the server in your `Ollama `directory:
```
go run . serve
```
Finally, in a separate shell, run a model(eg):
```
./ollama run llama3
```
Note: if that don't works for you ,then try build the ollama installer .

## 6, Building the Installer:**
* **Installer Build Broken in recent update for rocm5.7:**
simply update below content in `scripts\build_windows.ps1`line129  and change the `rocm6` in `CMakePresets.json` to `rocm5` first
```
            & cmake --fresh --preset "ROCm 5" -G Ninja `
                 -DCMAKE_C_COMPILER="$env:HIP_PATH\bin\clang.exe" `
                 -DCMAKE_CXX_COMPILER="$env:HIP_PATH\bin\clang++.exe" `
                 -DCMAKE_HIP_COMPILER="$env:HIP_PATH\bin\clang++.exe" `
                 -DCMAKE_HIP_ARCHITECTURES="gfx803;gfx902;gfx1103;gfx900:xnack-;gfx90c:xnack-;" `
                 --install-prefix $script:DIST_DIR
```

edit the value `-DCMAKE_HIP_ARCHITECTURES="gfx803;gfx902;gfx1103;gfx900:xnack-;gfx90c:xnack-;" ` to build your dedicted arches eg ,` -DCMAKE_HIP_ARCHITECTURES="gfx803;"`

* **Install Inno Setup:** To build an installer for Ollama, you'll need to install Inno Setup:
[https://jrsoftware.org/isinfo.php](https://jrsoftware.org/isinfo.php).
*  **Run PowerShell Script:** In the top directory of the Ollama repository, run this PowerShell script:
   ```
   powershell -ExecutionPolicy Bypass -File .\scripts\build_windows.ps1
   ```
* **The Installer:**  After the build is complete, you'll find the `OllamaSetup.exe` installer in the `dist`
folder. This will work exactly like the official release.
* ** If the Installer Build Broken in recent update:**  `OllamaSetup.exe` installer in the `dist`
folder has not package all the build libs in `build\lib\ollama` and `rocmlibs`. if that's a necessary steps for you . simply manuly copy it in the Ollama program folder after installed the OllamaSetup.exe   (ie,`C:\Users\UsrName\AppData\Local\Programs\Ollama\lib\ollama\..` and `rocm` as show in demo release `ollama-windows-amd64.7z` on v0.5.9 or ollama official ) .

If the build installer not show the latest version tag, try change the `scripts\build_windows.ps1` line 50
From 
```
$data=(git describe --tags --first-parent --abbrev=7 --long --dirty --always)
```
To 
```
$data = git tag --sort=-creatordate | Select-Object -First 1
```
