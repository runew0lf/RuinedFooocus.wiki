# Canny
# Depth
# Recolour
# Sketch
# Img2Img
# Upscale
# LayerDiffuse
# Img2STL

![image](https://github.com/user-attachments/assets/5b24fb53-e3af-496c-aa9b-af397a62bac1)

This will try to create a 3D model and an .stl file of your image. Simply drop an image into `Input Image` and press `Generate`.

![2024-08-19_22-34-45_1801](https://github.com/user-attachments/assets/d9022cb0-648b-42d1-88a0-419d79c6b506)

By default this uses the repo at [stabilityai/stable-fast-3d](https://huggingface.co/stabilityai/stable-fast-3d) which require a Huggingface token. Create an account at huggingface and make a token [here](https://huggingface.co/settings/tokens), then add this in the prompt `token: hf_...your token...` the first time you run Img2STL. Alternatively use another repo like [cocktailpeanut/sf3d](https://huggingface.co/cocktailpeanut/sf3d) by adding `  "img2stl_repo": "cocktailpeanut/sf3d"` to your `RuinedFooocus\settings\settings.json`. (Just be careful to get the commas right so you don't mess up the json file.)

# RemBG
# Inpainting
# Evolve

Evolve is a tool that will let you choose a prompt and then randomly change parts of it. This works best with a fixed seed, then get a prompt and click one of the numbers. RF will generate 9 new images, with slightly different prompts. Click the number that match the image you like best, and you will get 9 new mutations of that prompt...and so on.

![image](https://github.com/user-attachments/assets/a1260911-3dae-4c31-b295-139896c61a5f)

You can select if you want individual tokens to be ranbdomized, or random words to be changed or let One Button Prompt handle it. `Evolve chance %` is the chance for a word/token in the prompt to be replaced.
