# Features

# Hurt me plenty

Click the checkbox in the lower left corner to access more settings.

While other Stable Diffusion user interfaces gives you access to lots and lots of settings like steps, cfg, samplers, schedulers, seeds, width and height, RuinedFooocus tries to hide as much of the confusing details as possible. Most of the time the default Performance and Aspect Ratio presets will be more than enough, but if you want to tweak settings to fit your needs you can always add your own.

If you want to try different settings, select `Custom...`. The settings will be used when generating images and when you find a setting you like, give it a name and press `Save`.

# PowerUp

![image](https://github.com/runew0lf/RuinedFooocus/assets/13150150/ffb082ad-3141-46b9-956c-cc7c1aa39bd8)

Here you have things like Controlnet, img2img and Upscale. These are features that allows users to upload a base image and modify it with text prompts.

And just as with Performance, you have a selection of presets. If you want to experiment more, select `Custom...`.

# Multiple prompts

![image](https://github.com/runew0lf/RuinedFooocus/assets/13150150/1a853911-26ac-4d36-bf3f-84a1d4eaf79f)

You can split up prompts with `---` in the prompt. Letting you generate multiple different prompts at a time.

#  Random prompt with "One Button"

This will automatically generate a completely random prompt using [OneButtonPrompt](https://github.com/AIrjen/OneButtonPrompt).
It can also be used together with "Multiple prompt" by clicking `Add To Prompt` and they will be separated with `---` and let you generate lots of random images at once.

#  OneButtonPrompt style wildcards in RF:

* `__onebuttonprompt__` --> Executes a random one button prompt with all standard settings. Useful for iterating through many images at once.
* `__onebuttonsubject__` --> Executes a tiny one button prompt, just the subject, no other frills, images types or other stuff. Great for using with styles!
* `__onebuttonhumanoid__`, `__onebuttonmale__`, `__onebuttonfemale__`, same as above, but for all humans, males or females
* `__onebuttonanimal__`, `__onebuttonlandscape__`, `__onebuttonobject__`, `__onebuttonconcept__`, same as above, but for those specific types.

All `__onebutton__` wildcards work with subject override, it can be typed like this:

`__onebuttonprompt:keanu reeves__`

Or

`__onebuttonanimal:cute dog__`

etc.


Wildcard stuff, most interesting stuff:
* `__charactertype__` --> Keanu Reeves as a `__charactertype__` character
* `__cardname__` --> mega wildcard, all your favourites such as black lotus, dark magician girl, ragfields helmet, and 20.000 others.
* `__episodetitle__` --> mega wildcard, names from episodes from tv shows
* `__poemline__` --> random line from a poem
* `__songline__` --> random line from a song 

# Metadata

The settings used during generation will be saved in the images. If you drag-drop an image into the main image-box, the meta data will be read and shown in the prompt.

# Using json metadata as prompt

The json metadata from images can be used directly as a prompt and (hopefully) re-generate an image the same way it was created. Used together with Multiple Prompts you can generate a batch of images with different settings, testing different models or other settings.

While this might seem like a complicated way to view information from old images, there are are couple of nifty things you can do. Internally when generating an image _all_ settings will be taken from the web interface and then overwritten by the json data. This mean you could give a prompt like this `{"Prompt": "cat", "Negative": "cartoon", "seed": 123}` and control the negative prompt and seed from the main prompt while still using the others settings from the ui. (Note that when using json in a prompt, styles from the ui will be ignored. This is to make things work properly when re-generating images.)

Used together with Multiple Prompts you can generate series of images with different settings, allowing you to almost do the same things as what a script like `XYZ plot` in other web ui's would do.

# Subdirectory support

If you have a lot of models or LoRAs you can organize them in subfolders.

# Styles

![image](https://github.com/runew0lf/RuinedFooocus/assets/13150150/a4d23ca0-95d3-4885-aea9-d4fa05be0aff)

Here you can select different presets to enhance your prompt. These are active as soon as you select them but if you want to see what they look like you can press `Send Style to prompt`.

# Inline styles

You can also add styles directly in the prompt. Example: `<style:sai-cinematic>`

# Advanced prompt editing:
* [bla|bla2|bla3] -> repeat each prompt

A1111 style prompt editing:
* [bla:bla2:16] --> after step 16, move on from bla1 to bla2
* [bla:bla2:0.5] --> after 50% of steps move on from bla1 to bla2

* [bla1::16] --> remove bla1 after step 16
* [bla1::0.5] --> remove bla1 after 50% of steps

Lets explore this space more, RF!
 
* [bla|bla2:bla3|bla4:16] --> after5 step 16, move on from [bla1|bla2] to [bla3|bla4]
* [bla:bla2:16] --> after step 16, move on from bla1 to bla2
* [bla1:0.5::0.75] --> Start and remove bla1 from the prompt at 50% and 75%

* [bla1~bla2] --> Same as | but in steps of 10% of steps
* [bla^bla2] --> slowly switch from bla to bla2 with a peak
* [bla?bla2] --> random switch
* [bla1/bla2] --> slowly switch from bla1 to bla2, but keeps bla2 after half
* [bla1\bla2] --> start with bla1, but after half, slowly transform into bla2
