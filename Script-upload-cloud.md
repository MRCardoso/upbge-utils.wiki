## Origin
upload a file (psd, image, video) to s3 bucket, wherever file you need versioning, but is too large to store in git

### Benefits
- [x] Optimize and patronize place to save textures, photoshop, musics and another big files in game projects

### Disadvantage
- [x] need to download this lib
- [x] need a Python minimal knowledge
- [x] know how to install a third part python lib 
- [x] probably has a better solution on the web

## Dependencies
- [x] Has an AWS account, probably take a cost depending size of your files to be store
- [x] install and configure the aws cli
- [x] python lib `boto3`
- [x] python lib `tqdm`

## Execution
```
python cloud-files.py
```

### Arguments

|**Argument**|**Default**|**Options**|**Description**|
|---|---|---|---|
|**Bucket**|Required|-|Your bucket name|
|**Basedir**|Required|-|The directory to map and upload selected files|
|**Folder**|Required|-|The folder destiny in bucket|
|**Is Public**|y|**y -** Yes<br>**n -** No|let acl public-read to the uploaded file|