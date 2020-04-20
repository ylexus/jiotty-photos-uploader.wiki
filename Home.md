[[images/screenshot-upload-screen.png]]

<img src="https://lh3.googleusercontent.com/eGRA5YjoiAvK19OZgWitfKiScUQMtkurPjhQFhIT7T6kPnNEL6bv-EgOxpppkTqTCPZ0-kcsiMNOjrFVOwn5lq0kNbopvGpyqTtRdV7-UHFI0WN9pOPHYsS0IdQuwCt_dzrIfrF3HLJyz90KmPaJkhwc20YJvlW5eu24l5HGIKSMM6svhD4cReVeDm-Fz2GG8sKfxUYXWyVFd_kiSVkYy7f7F-GPMNV3wt5XjcP4nkjMSlaWd7UGfmLwXGNwRp4S7kEjAS7B8oE_7ozjrREMmp4Hnf-TAO7xegf9Uj5awSzVOzoayRPbBJ62kI-xKi6OjWA-HZOd6tFs4I9FL09N6kbNGzhl6qoY8fpWzvOIY0TDbErxrSiZkJE9SOLuaNp_d1MmZ2ZyG6rskbcUJMhTJvmTQqlNxO_EDTH0CNWrePNRVE0xSwNc27OAiso2YBi4Yqi2Z3TMDNVBhCZQN2b_vWnejb_LH-Bk2ABDLRHByADDAholF3p-fZPmQvG8wep3MY3kWvjIIIs12foSnAZ5wnPdbyJpjo6TgW0bV1DvNMPZZN04OSv84FxrXGGDN6KPGV9X7u-ZiOSqc_JMfqAf41kkdQb3qe6HpSLXNdB61QdOivgXKpW-Up2d4-LW96Q1bBjwMC6BOjUTkel6NdKiMjPWLRn3rVeDLRwZvHu0S6K5k__giwbDbOg=w1336-h1580-no" alt="Jiotty Photos Uploader Screenshot" width="400" align="right">
Jiotty Photos Uploader is a simple desktop application for Windows, macOS and Linux that scans a folder, including all subfolders, for photos and videos, and uploads them to your Google Photos gallery arranging into albums according to the directory structure.

# How it works
When creating albums, each album name is composed of all the intermediate folders in the hierarchy, separated by colon. Each media item is uploaded to the album corresponding to its location in the folder hierarchy. For example, the following structure:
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
3. If a photo or video has been uploaded by yourself before via Google Photos web interface or a smartphone app, and you asked Jiotty to upload the same photo or video, Jiotty will upload it again, but Google Photos will match it to the previously uploaded photo, and no duplicate will be created.
 
## If an album existed, will a duplicate be created?
No. 
1. If the album was created by Jiotty before, it will just be reused.
2. If the album was created by yourself via Google Photos we interface or app, it will not be reused - see limitations below. The upload of all items located in the corresponding folder will fail. Please rename or delete the existing album and try uploading again.

## How do I ignore certain files or folders?
Open Settings (Preferences on macOS) via menu and add file or folder patterns as regular expressions. If you do not know what regular expressions are, go google it :-) or simply add file names you want to ignore, one per line.

## Sometimes the uploader seems to be stuck loading albums or uploading files
This is most likely due to the [Google Photos API quota](https://developers.google.com/photos/library/guides/api-limits-quotas) of 10,000 requests per day per application. This quota is, unfortunately, shared by all users of the application. Since version 1.0.3, the uploader shows a flashing warning sign explaining what is happening. I will have to pay Google to increase the quota, but in order to do that I'll have to start charging users for the usage, which is not what I want. In the future I may be able to add an ability to supply your own Google project's credentials to work around the issue. For now the only solution is to wait or stop and try again later.

# Limitations
Google Photos does not allow applications like Jiotty Photos Uploader to change anything that's been uploaded or created by the user directly.  

Also, we know that Google Photos is quite clever about duplicates: it will detect that a particular image is already uploaded and will not create a copy. Judging by what I experienced, the image must be the exact copy: if you edited in in any way or changed the format, it will not be matched to the existing one.

Given the above, the following limitations exist:
1. If an album was created by yourself in Google Photos, and this album happen to have the same name as the folder that you asked Jiotty to upload, then Jiotty will not be able to add any items to it. The uploading of such items will fail. Please rename or delete the existing album and try uploading again.
# Download
[Download the latest version here](https://github.com/ylexus/jiotty-photos-uploader/releases/tag/1.0.3).

# Problems? 
For suggestions and bug reports, feel free to [browse for existing issues and create new ones here](https://github.com/ylexus/jiotty-photos-uploader/issues) or post to [Google Groups](https://groups.google.com/forum/#!forum/jiotty-photos-uploader-support)

[[Privacy Policy|Privacy Policy]]