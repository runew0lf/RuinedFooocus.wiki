# Installation script

The easiest way to install is probably using the [rf-setup](https://github.com/yownas/rf-setup) script. It helps you choose python version, download the latest version of RuinedFooocus and optionally allow you to manually select a torch version that fits your GPU.

# Installation (Windows)

A step-by-step guide on how to install RuinedFooocus on different platforms and devices.

1. There are two versions of RuinedFooocus, [2.0](https://github.com/runew0lf/RuinedFooocus/releases/tag/Release-2.0.0) (latest) and [retro](https://github.com/runew0lf/RuinedFooocus/releases/tag/Retro) (old version if you prefer an outdated gradio). 
2. Download either of the `.7z` files. The "full" version contain most of the python modules and is much larger, use this if you have issued getting the smaller installation file.
2. Uncompress the file with [7-zip](https://7-zip.org/) and run the “run.bat” file.
3. The software will automatically download the necessary models from the Internet.
4. If you already have the models, you can copy them to the `RuinedFooocus\models\checkpoints` folder to speed up the installation.
5. Wait for the installation to complete and launch the software.

# Installation (Linux)

1. RF has been tested with python 3.10 and 3.13. You can check with `python --version`. It is recommended to use [pyenv](https://github.com/pyenv/pyenv) to setup a virtual environment with the correct version.
2. If you didn't use pyenv, create a virtual environment with `python -m venv venv` and then `venv/bin/activate`.
3. Start RuinedFooocus with `python launch.py`
4. Wait...

# Force reinstallation

You can trigger RF to reinstall the python packages by creating files (or copying them from `RuinedFooocus\help\`:

* `reinstall` - Will trigger a reinstall of _all_ packages.
* `reinstalltorch` - Reinstalls torch.

# torchruntime and torch version

RuinedFooocus will use [torchruntime](https://github.com/easydiffusion/torchruntime) to find a suitable torch version for you.

If you want to manually install torch there are a couple of steps you need to take.

* FIRST!!! We need to stop RF from "updating" torch. Create a file and name it `freezetorch` in your `RuinedFooocus` folder.
* Open up a cmd window with `Win+R` and type `cmd`.
* cd to your RF installation, cd into `python_embeded\Scripts`.
* Then remove the old installation: `pip.exe uninstall torch torchvision torchaudio`
* Install the torch that fits your GPU. ComfyUI has a good [guide](https://github.com/Comfy-Org/ComfyUI#manual-install-windows-linux).

For example for AMD RX9000 series cards: `pip.exe install --pre torch torchvision torchaudio --index-url https://rocm.nightlies.amd.com/v2/gfx120X-all/`.
Or if you want the latest nightly torch for NVIDIA cuda: `pip.exe install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu132/`

# Verbose pip

If you want to see what pip does while installing modules you can set the environment variable `LAUNCH_LIVE_OUTPUT=1`

# Known issues

* Sometimes torchruntime fails find the best torch version. (See above)
* On Windows, sometimes you get issues running RF if it is installed in `C:\Users\`, try creating and moving RF to a folder directly under `C:\` like `C:\RF\`.
* Having onboard graphics might cause issues with torch not finding the right GPU. If you are not using it, disabling it in the BIOS can help.