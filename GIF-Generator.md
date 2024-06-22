Generate a GIF file from a video file origin

## Origin

For games uploaded in Steam, it is possible to put a GIF file on the `description` page, 
but it is a good practice to use a small GIF file (steam recommendation) to not compromise the rendering of your game page.

In this way I've created this Python script, to get a short video and generate a GIF file, try to hit a small size 
considering that these GIFs are only intended to give a preview of the game (isn't in the best Resolution)


### Benefits
- [x] Optimize the gif generation for steam
- [x] Optimize the gif generation for any goal, (share the evolution of your games)

### Disadvantage
- [x] need to download this lib
- [x] need a Python minimal knowledge
- [x] probably has a better solution on the web

## Dependencies
- [x] python lib `pip install ffmpeg`
- [x] python lib `pip install opencv-python`


## Execution
```
python video-processor.py
```

### Arguments

|**Argument**|Default|Options|**Description**|
|---|---|---|---|
|**Action**|Required| <ul style="list-style-type:none;"><li>**0:** Generate GIF </li><li>**1:** Upscaling video </li></ul>|The action to operate, use **0** here|
|**Basedir**|Required|-|The directory to map and list files|
|**Outputdir**|Basedir|-|The output directory to save generated file|
|**Scale**|600|-|The scale of the GIF file|
|**FPS**|10|-|The fps of the GIF file|
|**Colors**|128|-| The amount of colors of the GIF file|