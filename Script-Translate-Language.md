## Origin
In a recent game project, I've created a little background story for the game, 
how do I plan to release the game in the languages (English and Portuguese - Brazil)
I've got a huge job, translating the base language (English) of the texts, for all the story files, and any text interface required.
This way I can optimize the process, and translate any text in a short time (with an eventual revision)

### Benefits
- [x] Optimize the time of translate UPBGE language file
- [x] Many texts translated at the same time
- [x] For how working with UPBGE in DZAJ way, this is pretty familiar
- [x] Initial for Game project, but useful for any case when you need translate texts from English to Any lang, using lib of the google

### Disadvantage
- [x] need to download this lib
- [x] need a Python minimal knowledge
- [x] know how to install a third part python lib 
- [x] probably has a better solution on the web

## Dependencies
- [x] python lib `pip install googletrans`
- [x] Rename your `_language.py` to `CrossLanguage.py`
- [x] Create a folder on directory `cicd` called `copycat`
- [x] Create a file on directory `cicd` called `add_extra_path.txt`
- [x] Fill that file, with the absolute path of your project source (wherever the ` _language.py` is)
- [x] Remember for translation works, the index 1 must be an empty string

## Execution

### Example CrossLanguage.py
```
titles = {
    "new game" : ["ENGISH titles", ""],
}

texts = {
    "new game": ["ENGISH text", ""],
}
```
```
python translate.py
```

The translated file will be created/updated in the file `copycat/$Mode.py`

### Arguments
|**Argument**|**Default**|**Options**|**Description**|
|---|---|---|---|
|**Mode**|1|**1 -** texts<br>**2 -** titles|the variable target to be mapped and translated|
|**Lang**|pt|**pt -** Portuguese Brasil<br>**es -** Espanhol<br>**ja -** Japonese<br>|The language to be translated, for more languages, check the LANGUAGES var of googletrans lib|