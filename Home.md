Welcome to the ollama-for-amd wiki!



This wiki aims to extend support for AMD GPUs that Ollama Official doesn't currently cover due to limitations in
official ROCm on Windows. Our goal is to remove these GPU limitations and include support for more AMD
graphics card models.  Remember, this help is provided voluntarily by our community.


**Need Help?**

If you run into any issues, please share your server logs in the issue section. This helps us understand the
problem and provide better assistance. Thanks for being part of this community effort!

**Tips**

* If you're not a coder, you can skip the development steps and use the **Demo Release Version** mentioned later.
*  For using the demo, simply replace the `rocblas files` in the `Rocblas Support Section`.

## **Development Guide**


Follow the guide on [development.md](https://github.com/ollama/ollama/blob/main/docs/development.md#windows) for
Windows development setup.
* **Important:** Make sure you have [Strawberry Perl](https://strawberryperl.com/) installed. If you encounter a
build error like "ninja: build stopped: subcommand failed", try moving the Strawberry Perl environment path before
the [MinGW-w64](https://www.mingw-w64.org/) path.（ Thanks ByronLeeeee for this tips)

## **Downloading & Editing**

1. **Clone the Ollama Repository:**
   ```bash
   git clone https://github.com/ollama/ollama.git
   ```
or simpley cone this repo.

2. **Edit the `gen_windows.ps1` File:**
   * Locate this file:
[ollama/llm/generate/gen_windows.ps1](https://github.comollama/ollama/blob/main/llm/generate/gen_windows.ps1)
   * Add your GPU model to the existing list. Here's an example of the official supported list:

   ```
   "gfx906:xnack-" "gfx1030" "gfx1100""gfx1101" "gfx1102"
   ```

   * Add your desired GPU models to this list (see examples in the original text).
   **Example Additional GPUs for This Repo:**


  `"gfx803","gfx900", "gfx902","gfx908:xnack-", "gfx90a:xnack+", "gfx90a:xnack-", "gfx940", "gfx941", "gfx942",
   "gfx90c:xnack-","gfx1010:xnack-", "gfx1011", "gfx1012:xnack-", "gfx1031", "gfx1032", "gfx1034", "gfx1035", "gfx1036",
   "gfx1103"`


## **ROCm Support**

* Ensure you have a compatible Hip SDK installed. Install HIP SDK 5.7 from
[hip-sdk](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html).
* **Important:** Currently, HIP SDK 6.1.2 is not supported. Support for this version will be added if there are
significant speed benefits.

**Official AMD ROCm Supported GPUs:**
You can find a complete list of officially supported GPUs here:
[rocm.docs.amd.com](https://rocm.docs.amd.com/projects/install-on-windows/en/develop/reference/system-requirements.html)

For **supported GPUs**, please use the official ROCm version from AMD. You don't need to build anything unless you
want to learn how. (Examples: gfx906, gfx1030, gfx1100, gfx1101, gfx1102)

**If your GPU is not on the list:**
* **Try pre-built ROCm libraries:**
    * Some pre-built `rocblas` libraries are available for specific GPUs at:
[ROCmLibs for HIP SDK 5.7](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.5.7)
    * Choose the appropriate library based on your GPU model (e.g., `gfx902`, `gfx1032`).

**Building ROCm libraries:**
* You may need to build `rocblas` yourself if a pre-built version is not available for your GPU.
* Refer to the [Rocm documentation](https://docs.amd.com/en/rocm) for detailed building instructions. [learn how to build rocblas](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/wiki)


**Installing and Replacing Libraries:**

1. **Install HIP SDK:** This will create a `C:\Program Files\AMD\ROCm\5.7\bin` folder.
2. **Place `rocblas.dll` in the `C:\Program Files\AMD\ROCm\5.7\bin` folder.** Replace any existing `rocblas.dll`.
3. **Replace `library` within `rocblas\library`:** This ensures your code uses the correct library files.



**Community Support:**

* If you encounter issues or need assistance in rocblas and library, please leave a message on the project's [issues
page](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/issues) for community support.

## Building the ollama.exe:**
```
$env:CGO_ENABLED="1"
go generate ./...
go build .
```
After build.

you can start the server in your `Ollama `directory:
```
./ollama serve
```
Finally, in a separate shell, run a model(eg):
```
./ollama run llama3
```


## Building the Installer:**

* **Install Inno Setup:** To build an installer for Ollama, you'll need to install Inno Setup:
[https://jrsoftware.org/isinfo.php](https://jrsoftware.org/isinfo.php).
*  **Run PowerShell Script:** In the top directory of the Ollama repository, run this PowerShell script:
   ```
   $env:CGO_ENABLED="1"
   powershell -ExecutionPolicy Bypass -File .\scripts\build_windows.ps1
   ```
* **The Installer:**  After the build is complete, you'll find the `OllamaSetup.exe` installer in the `dist`
folder. This will work exactly like the official release.

## **Demo Release Version:**

* **Test Drive Ollama:** If you want to test before building from source, download and install a demo release from
[ollama-for-amd/releases](https://github.com/likelovewant/ollama-for-amd/releases).
* **Replace Files:**  As instructed in the ROCm supprot, replace files in your Ollama program folder with the
`rocblas.dll` and `library` folder from the demo release that matches your GPU architecture.(eg. the file in （`C:\Users\usrname\AppData\Local\Programs\Ollama\rocm`） this report will not update regulary ,serve an example only .)


**Important Notes:**

**Try pre-built ROCm libraries:**
    * Some pre-built `rocblas` libraries are available for specific GPUs at:
[ROCmLibs for HIP SDK 5.7](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.5.7)
    * Choose the appropriate library based on your GPU model (e.g., `gfx902`, `gfx1032`).

 **gfx1103 (AMD 780M)**  is natively supported by this repository, so no file replacements are needed.

**gfx803** has reported partial functionality due to a bug in llama.cpp that incorrectly detects HIP
memory. Support for this architecture will be added when llama.cpp fixes the issue.

**gfx90c:xnack-, gfx1010:xnack-, gfx1012：xnack- and Similar Architectures:**
   * Start by trying the pre-built `rocblas` and `library` files for your GPU.
   * If you encounter issues, try setting the environment variable `HSA_OVERRIDE_GFX_VERSION=9.0.12`（for gfx90c），`HSA_OVERRIDE_GFX_VERSION=10.1.2`（ gfx1012） . Refer to the
Windows documentation for guidance on setting environment variables:
[https://www.computerhope.com/issues/ch000549.htm](https://www.computerhope.com/issues/ch000549.htm).


* **Running Your Models:** After setting up ROCm and Ollama, run your models in a separate shell using the
command: `./ollama run [model name]`, replacing "[model name]" with the actual name of your model.



and start the server in `C:\Users\usrname\AppData\Local\Programs\Ollama\`:
```
./ollama serve
```
Finally, in a separate shell, run a model(eg):
```
./ollama run llama3
```
* **Update Carefully:**  If you are using a demo release, **DO NOT** click the "Update" button if Ollama prompts
you. Download updates manually from this release page:
[ollama-for-amd/releases](https://github.com/likelovewant/ollama-for-amd/releases)


