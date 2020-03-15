Jiotty Photos Uploader is a simple desktop application for Windows, macOS and Linux that scans a folder, including all subfolders, for photos and videos, and uploads them to your Google Photos gallery arranging into albums according to the directory structure.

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

To download, [here is the latest version](https://github.com/ylexus/jiotty-photos-uploader/releases/tag/1.0.1).
 
For suggestions and bug reports, feel free to [browse for existing issues and create new ones here](https://github.com/ylexus/jiotty-photos-uploader/issues).

[[Privacy Policy|Privacy Policy]]