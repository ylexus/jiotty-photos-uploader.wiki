Jiotty Photos Uploader is a simple desktop application for Windows, macOS and Linux that scans a folder, including all subfolders, for photos and videos, and uploads them to your Google Photos gallery arranging into albums according to the directory structure.

# How it works
Each album name is composed of all the intermediate folders in the hierarchy, separated by colon. For example, the following structure:
```
Folder1
    photo1.jpg
    Folder2
       video1.mov    
photo2.jpg
```
will result in this layout in your Google Photos gallery:

| Media item  | Will be uploaded to album        |
|-------------|----------------------------------|
| photo1.jpg | Folder1                          |
| photo2.jpg | *Will not be added to any album* |
| video1.mov  | Folder1: Folder2                 |

The app is able to resume where it left off, so it will not attempt to re-upload all those photos and videos it already uploaded, unless you ask it to. 

# FAQ
## If a photo has already been uploaded, will duplicate be created?
No. 
1. If a photo or video has been uploaded by this app, and you selected to resume uploads, Jiotty will not even attempt to upload it again.
2. If a photo or video has been uploaded by this app, and you selected not to resume uploads, Jiotty will upload it again, but Google Photos will match it to the previously uploaded photo, and no duplicate will be created.
3. If a photo or video has been uploaded by yourself before via Google Photos web interface or a smartphone app, and you asked Jiotty to upload the same photo or video, Jiotty will upload it again, but Google Photos will match it to the previously uploaded photo, and no duplicate will be created. However, see limitations below in this case, namely, Jiotty will not be able to add it to a new album that matches the folder structure.
 
## If an album existed, will a duplicate be created?
No. 
1. If the album was created by Jiotty before, it will just be reused.
2. If the album was created by yourself via Google Photos we interface or app, it will not be reused - see limitations below. The upload of all items located in the corresponding folder will fail. Please rename or delete the existing album and try uploading again.

## How do I ignore certain files or folders?
Open Settings (Preferences on macOS) via menu and add file or folder patterns as regular expressions. If you do not know what regular expressions are, go google it :-) or simply add file names you want to ignore, one per line.

# Limitations
Google Photos does not allow applications like Jiotty Photos Uploader to change anything that's been uploaded or created by the user directly.  

Also, we know that Google Photos is quite clever about duplicates: it will detect that a particular image is already uploaded and will not create a copy. Judging by what I experienced, the image must be the exact copy: if you edited in in any way or changed the format, it will not be matched to the existing one.

Given the above, the following limitations exist:
1. Jiotty will not be able to add the photo that you uploaded yourself to the corresponding folder-based album. The photo will remain in all the albums you added it to yourself, and the upload will fail. Either delete this item from Google Photos manually and try uploading again, or ignore this error, if you are fine with the items remaining where they currently are in your library.
2. If an album was created by yourself in Google Photos, and this album happen to have the same name as the folder that you asked Jiotty to upload, then Jiotty will not be able to add any items to it. The uploading of such items will fail. Please rename or delete the existing album and try uploading again.

All restrictions above are unfortunate, but are caused by limitations of the Google Photos API.

# Download
[Download the latest version here](https://github.com/ylexus/jiotty-photos-uploader/releases/tag/1.0.2).

# Problems? 
For suggestions and bug reports, feel free to [browse for existing issues and create new ones here](https://github.com/ylexus/jiotty-photos-uploader/issues) or post to [Google Groups](https://groups.google.com/forum/#!forum/jiotty-photos-uploader-support)

[[Privacy Policy|Privacy Policy]]