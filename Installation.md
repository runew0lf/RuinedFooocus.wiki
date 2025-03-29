# Installation (Windows)

A step-by-step guide on how to install RuinedFooocus on different platforms and devices.

1. There are two versions of RuinedFooocus, [2.0](https://github.com/runew0lf/RuinedFooocus/releases/tag/Release-2.0.0) (latest) and [retro](https://github.com/runew0lf/RuinedFooocus/releases/tag/Retro) (old version if you prefer an outdated gradio). 
2. Download either of the `.7z` files. The "full" version contain most of the python modules and is much larger, use this if you have issued getting the smaller installation file.
2. Uncompress the file with [7-zip](https://7-zip.org/) and run the “run.bat” file.
3. The software will automatically download the necessary models from the Internet.
4. If you already have the models, you can copy them to the `RuinedFooocus\models\checkpoints` folder to speed up the installation.
5. Wait for the installation to complete and launch the software.

# Installation (Linux)

1. Make user you are using python 3.10 with `python --version`. If you don't have 3.10, you can use [pyenv](https://github.com/pyenv/pyenv) to setup a virtual environment with the correct version.
2. If you didn't use pyenv, create a virtual environment with `python -m venv venv` and then `venv/bin/activate`.
3. Start RuinedFooocus with `python launch.py`
4. Wait...

# Verbose pip

If you want to see what pip does while installing modules you can set the environment variable `LAUNCH_LIVE_OUTPUT=1`

# CUDA version and llamas on GPU

By default RuinedFooocus will install torch compiled with CUDA 12.4 and work with NVIDIA cards up to RTX40xx and llama-modules compiled to run on the CPU, which is slower but is a safer choice for people with less VRAM.

If you want to change the setup, edit `settings\pip.json`. Edit the "setup" section and restart RF.

"torch" can be: `cu124`, `cu128` (supports RTX50xx) or `cpu` (very slow)

"llama" can be: `cpu` (slow) or `gpu` (uses some of the VRAM you might want for your image generation).  

To force a reinstall you can edit the "installed" section and put `reinstall` for the part you want removed and reinstalled. 

settings\pip.json:
```
{
  "setup": {
    "torch": "cu124",
    "llama": "cpu"
  },
  "installed": {
    "torch": "cu124",
    "llama": "cpu"
  }
}
```
