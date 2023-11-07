RuindFooocus has experimental support for [LCM](https://latent-consistency-models.github.io/). This type of model claim to produce high-quality 768×768 images in 2~4-steps.

To enable LCM in RuinedFooocus you need to:

* Create a folder called `models/checkpoints/lcm` and create an empty file called `dreamshaper.bin`
* Edit your `settings/resolutions.json` file to add some new options to fit, like this:

```
{
  "512x512": {"width": 512, "height": 512},
  "768x512": {"width": 768, "height": 512},
  "512x768": {"width": 512, "height": 768},
  "786x768": {"width": 768, "height": 768},
  "1:1": {"width": 1024, "height": 1024},
  "4:3": {"width": 1152, "height": 896}, 
  "3:2": {"width": 1216, "height": 832},
  "16:9": {"width": 1344, "height": 768},
  "21:9": {"width": 1536, "height": 640},
  "3:4": {"width": 896, "height": 1152},
  "2:3": {"width": 832, "height": 1216},
  "9:16": {"width": 768, "height": 1344},
  "9:21": {"width": 640, "height": 1536}
}
```

These are just examples. You can add or remove as you please, but only using resolutions made for SDXL will produce bad images.

* Optional: LCM doesn't support samplers or schedulers other than it's own. But you probably want to create a couple of "LCM performance options". CFG is supported but I haven't seen much difference when using it. Simply make one with 4 and one with 8 steps. Or use `Custom...` if you don't want to save it.

After you've done this. First time you select the lcm-model under `Models` it will download the actual files from Huggingface. This will take some time. But after that things should work nicely.

When I've been testing 4~8 steps enough. Quality depends _a lot_ on the prompt and might not be the best. But a very nice workflow I've found is to use the LCM-model to find a nice pose or setting and then use SDXL with img2img to generate a "pretty" image.