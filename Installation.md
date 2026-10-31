# Installation script

The easiest way to install is probably using the [rf-setup](https://github.com/yownas/rf-setup) script. It helps you choose python version, download the latest version of RuinedFooocus and optionally allow you to manually select a torch version that fits your GPU.

1. Download [rf-setup.ps1](https://github.com/runew0lf/RuinedFooocus/releases/download/rf-setup/rf-setup.ps1) (Windows) or [rf-setup.sh](https://github.com/runew0lf/RuinedFooocus/releases/download/rf-setup/rf-setup.sh) (Linux) and save it in an empty new folder where you want to install RuinedFooocus.
2. Run the script.
3. In the menu, select python version.
4. Install RuinedFoocus by selecting branch (you most likely want the "main" branch)
5. Optional: Select Torch version. RuinedFooocus will try to automatically find a good version that fits your GPU, but AMD users might need to force a specific version.
6. Optional (but recommended): Create a run.bat or run.sh script that will start RuinedFooocus
7. Run run. :)

The first run _will_ take a long time since there are a lot of python modules and some initial models to download and install. 

# Manual installation

If you don't want to use the script, but rather setup your own python environment, you can do that.

* Setup and activate an environment with python 3.13
* Clone https://github.com/runew0lf/RuinedFooocus.git with git
* Install some initial requirements `pip install -r requirements_versions.txt`
* Start with `python entry_with_update.py` (or `python launch.py` to skip "git pull" at startup)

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