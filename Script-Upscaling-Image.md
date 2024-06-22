## Origin
Nothing more here, I just wondered how a way to resizing to up images for textures in my game projects

### Benefits
- [x] A good way to upscale image/texture without requiring re-texturing

### Disadvantage
- [x] need to download this lib
- [x] need a Python minimal knowledge
- [x] know how to install a third-party Python lib 
- [x] probably has a better solution on the web

## Dependencies
- [x] Download lib [realesrgan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan), and save in cicd/realesrgan-windows
- [x] python lib ffmpeg
- [x] python lib cv2
- [x] python lib numpy
- [x] python lib PIL

## Execution
```
python image-processor.py
```

### Arguments

|**Argument**|**Default**|**Options**|**Description**|
|---|---|---|---|
|**Basedir**|Required|-|The directory to map and list files|
|**Mode**|0|**0 -** Super Resolution<br>**1 -** pillow|The lib used in the upscaling process|
|**Resolution**|0|**0 -** 3840x2160<br>**1 -** 2560x1440<br>**2 -** 1920x1080|The scale of the Image file|