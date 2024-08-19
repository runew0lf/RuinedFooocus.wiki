# Img2STL

![image](https://github.com/user-attachments/assets/5b24fb53-e3af-496c-aa9b-af397a62bac1)

This will try to create a 3D model and an .stl file of your image. Simply drop an image into `Input Image` and press `Generate`.

![2024-08-19_22-34-45_1801](https://github.com/user-attachments/assets/d9022cb0-648b-42d1-88a0-419d79c6b506)

By default this uses the repo at [stabilityai/stable-fast-3d](https://huggingface.co/stabilityai/stable-fast-3d) which require a Huggingface token. Create an account at huggingface and make a token [here](https://huggingface.co/settings/tokens), then add this in the prompt `token: hf_...your token...` the first time you run Img2STL. Alternatively use another repo like [cocktailpeanut/sf3d](https://huggingface.co/cocktailpeanut/sf3d) by adding `  "img2stl_repo": "cocktailpeanut/sf3d"` to your `RuinedFooocus\settings\settings.json`. (Just be careful to get the commas right so you don't mess up the json file.)