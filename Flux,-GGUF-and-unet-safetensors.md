Ruined Fooocus has support for quantized GGUF Flux models that you can find here [city96/FLUX.1-dev-gguf](https://huggingface.co/city96/FLUX.1-dev-gguf) and [city96/FLUX.1-schnell-gguf](https://huggingface.co/city96/FLUX.1-schnell-gguf), and some of the Flux models found on CivitAI that only contain the Unet part.

Since these are missing clip, t5 and the vae, you might need to download these. This should be done automatically but you can do it manually if you want to use other models:

* [comfyanonymous/flux_text_encoders](https://huggingface.co/comfyanonymous/flux_text_encoders/tree/main) - clip_l.safetensors, place in `models\clip`
* [city96/t5-v1_1-xxl-encoder-gguf](https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main) - t5-v1_1-xxl-encoder-Q3_K_S.gguf  ¹, put in `models\clip`
* [black-forest-labs/FLUX.1-schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell/tree/main) - ae.safetensors, in `models\vae`. This one will work for both Dev and Schnell

 ¹ t5-v1_1-xxl-encoder-Q3_K_S.gguf is the smallest and the one used as default. You can change any of these by editing `settings\settings.json`

Example:
```
  "clip_g": "clip_g.safetensors",
  "clip_l": "clip_l.safetensors",
  "clip_t5": "t5-v1_1-xxl-encoder-Q6_K.gguf",
  "gguf_vae": "ae.safetensors"
```
(Make sure you don't misplace the commas at the end of the rows.)

RuinedFooocus can automatically download some files. The list of known files are:

For clip_l:
* clip_l.safetensors

For clip_t5:
* t5-v1_1-xxl-encoder-Q3_K_L.gguf
* t5-v1_1-xxl-encoder-Q3_K_M.gguf
* t5-v1_1-xxl-encoder-Q3_K_S.gguf
* t5-v1_1-xxl-encoder-Q4_K_M.gguf
* t5-v1_1-xxl-encoder-Q4_K_S.gguf
* t5-v1_1-xxl-encoder-Q5_K_M.gguf
* t5-v1_1-xxl-encoder-Q5_K_S.gguf
* t5-v1_1-xxl-encoder-Q6_K.gguf
* t5-v1_1-xxl-encoder-Q8_0.gguf
* t5-v1_1-xxl-encoder-f16.gguf
* t5-v1_1-xxl-encoder-f32.gguf

For gguf_vae:
* ae.safetensors

You should now be able to use GGUF models and Flux safetensors that are missing clip, t5 and vae.

Some models that should work:
* [city96/FLUX.1-dev-gguf](https://huggingface.co/city96/FLUX.1-dev-gguf) - Any of these
* [city96/FLUX.1-schnell-gguf](https://huggingface.co/city96/FLUX.1-schnell-gguf) - Any of these.
* https://civitai.com/models/647237/flux1-dev-gguf-q2k-q3ks-q4q41q4ks-q5q51q5ks-q6k-q8
* https://civitai.com/models/648580/flux1-schnell-gguf-q2k-q3ks-q4q41q4ks-q5q51-q5ks-q6k-q8

There are also models that contain everything and will work out-of-the-box:
* A collection of models in [this discussion](https://github.com/runew0lf/RuinedFooocus/discussions/170#discussioncomment-10564794).

Note that Flux models needs other Performance settings than SDXL. You can set these by selecting `Custom...` as performance. These are two examples that work "ok" and can be a good starting point.

![Screenshot from 2024-08-14 00-26-40](https://github.com/user-attachments/assets/5bfc5ef0-9508-4f71-9de2-cdff764a6b80)![Screenshot from 2024-08-14 00-27-07](https://github.com/user-attachments/assets/d5f549a8-7bac-432a-8749-0210734bf49f)
