<img src="https://github.com/ylexus/jiotty-photos-uploader/wiki/images/screenshot-upload-screen.png" width="400" align="right">
Jiotty Photos Uploader is a free desktop application for Windows and macOS that scans a folder, including all subfolders, for photos and videos, and uploads them to your Google Photos library, arranging them into albums according to the folder structure.

# Download and install
[Download the latest version here](https://github.com/ylexus/jiotty-photos-uploader/releases/latest).

* **Windows 10 and 11:** install the app from the [Microsoft Store](https://apps.microsoft.com/detail/9N81THZTFVDP), which also keeps it up to date. Or download the `.msi` file and run it. The installer is not signed, so Windows SmartScreen may say it "protected your PC": click "More info", then "Run anyway". The app installs for your user only and needs no administrator rights.
* **macOS:** download the `.dmg` file for your Mac (`arm64` for Apple silicon, `x64` for Intel), open it and drag the app to the Applications folder.

The first time you start the app it asks you to log in to your Google account and to allow the permissions it needs. The [privacy policy](https://jiotty-photos-uploader.yudichev.net/privacy-policy.html) explains what each permission is used for.

Linux and Raspberry Pi versions are no longer provided. The older Linux releases stopped working in 2025, when Google changed the Google Photos API.

# How it works
When creating albums, each album name is composed of all the intermediate folders in the hierarchy, separated by a colon (or anything else that you want, see Settings). Each media item is uploaded to the album corresponding to its location in the folder hierarchy. For example, if you have the following structure on your disk, and you ask Jiotty to upload "Root Folder":
```
Root Folder
    Folder1
        photo1.jpg
        Folder2
           video1.mov
    photo2.jpg
```
this will be the result in your Google Photos library:

| Media item  | Will be uploaded to album        |
|-------------|----------------------------------|
| photo1.jpg  | Folder1                          |
| photo2.jpg  | *Will not be added to any album* |
| video1.mov  | Folder1: Folder2                 |

Photos appear in each album in the order of their file names, see [In what order do photos appear in an album?](#in-what-order-do-photos-appear-in-an-album)

## Configurable directory depth level
You can configure how many levels of folders are used as albums in Settings (Preferences on macOS). All files in folders deeper than this level are added to the album of their parent folder at that level.
For example, the files organised as shown above will be added to the following albums if you set the level to **2**:

| Media item  | Will be uploaded to album        |
|-------------|----------------------------------|
| photo1.jpg  | Folder1                          |
| photo2.jpg  | *Will not be added to any album* |
| video1.mov  | Folder1                          |

Folder2 is still processed, but it is not used as an album, because it's on level 3. Instead, files in Folder2 and all its sub-folders are added to album "Folder1". If you set the level to **1**:

| Media item  | Will be uploaded to album        |
|-------------|----------------------------------|
| photo1.jpg  | *Will not be added to any album* |
| photo2.jpg  | *Will not be added to any album* |
| video1.mov  | *Will not be added to any album* |

This time, because **1** is the level of "Root Folder", none of its sub-folders are used as albums, and so no albums are created at all.

## Resuming uploads
The app remembers what it has uploaded, so if an upload is interrupted or you upload the same folder again, it does not re-upload the photos and videos it already uploaded, unless you untick "Resume from last attempt".

## Stopping when your Google storage is nearly full
Everything you upload counts towards the storage of your Google account. While uploading, the app shows how much of your Google storage is used. In Settings you can also make it stop when the storage is fuller than a percentage you choose, or has less than a number of megabytes left. Google takes a few minutes to count newly uploaded photos, so the figure, and the check, can lag slightly behind the upload.

## Command line interface
The app also has a command line interface. Run the main binary with the `-h` option to see the available options; without any options it starts the normal window. The binaries are here:

| OS      | Path                                                                                  | Comment                                        |
|---------|---------------------------------------------------------------------------------------|------------------------------------------------|
| macOS   | `/Applications/Jiotty\ Photos\ Uploader.app/Contents/MacOS/Jiotty\ Photos\ Uploader` | if dragged to the standard Applications folder |
| Windows | `%LOCALAPPDATA%\Jiotty Photos Uploader\Jiotty Photos Uploader.exe`                    | installed from the `.msi` file                 |

When started from the command line, the app uses the same settings as the normal window. Settings cannot be changed from the command line: to change them, start the app normally.

# Using your own Google API Client Secret
This is an advanced option that gives you your own independent quota on the number of requests to Google per day (see [Limitations](#limitations)). The setup takes a while, but it is the best solution to the [slow progress problem](#sometimes-the-uploader-seems-to-be-stuck-loading-albums-or-uploading-files).

**IMPORTANT NOTICE 1**. This is for advanced users who understand what they are doing. If at any point you become concerned about safety or anything else, stop and switch back to the shared client secret in Settings.

**IMPORTANT NOTICE 2**. If you use your own Google API Client Secret, use the same one for the whole upload, and do not mix shared and personal secrets, or different personal secrets. To Google, everything Jiotty did with a different secret looks like the work of a different app, so Jiotty cannot see or reuse those albums. See [Limitations](#limitations).

Google changes the layout of its Cloud console from time to time, so the screens may look slightly different from what is described here.

1. Go to https://console.cloud.google.com/. Make sure you're logged in with **the same** Google account that owns the Google Photos library you want to upload to. You can check the account by pointing at the icon in the top right corner.
1. Create a project: open the project picker at the top, click "New project", enter "Jiotty" as the name and click Create. Make sure the new project is selected in the project picker.
1. Open the menu (top left) > APIs & Services > Library. Search for "Photos Library API", open it and click Enable. Do the same for "Google Drive API".
1. Open the menu > Google Auth Platform (or APIs & Services > OAuth consent screen) and click "Get started":
    * App name: `Jiotty`
    * User support email: choose your email
    * Audience: External
    * Contact information: your email again
    * Agree to the policy and click Create.
1. In Google Auth Platform, open "Data access" and click "Add or remove scopes". Under "Manually add scopes", paste these four lines and click "Add to table", then Update, then Save:
    ```
    https://www.googleapis.com/auth/photoslibrary.appendonly
    https://www.googleapis.com/auth/photoslibrary.readonly.appcreateddata
    https://www.googleapis.com/auth/photoslibrary.edit.appcreateddata
    https://www.googleapis.com/auth/drive.appdata
    ```
1. Open "Audience" and click "Publish app", then Confirm. If you leave the app in testing instead, Google logs you out every 7 days.
1. Open "Clients", click "Create client", select Application type `Desktop app`, enter the name `Jiotty Client` and click Create.
1. Download the client secret JSON file from the dialog that appears (or later from the list of clients).
1. If you use a Google Workspace account, this may also be needed, [as suggested by a user](https://github.com/ylexus/jiotty-photos-uploader/issues/125#issuecomment-1469933582): Google Admin Console > Apps > Google Workspace > Settings for Drive and Docs > Features and Applications > Drive SDK > Allow.
1. In Jiotty Settings (Preferences on macOS), in the "Own Google API Client Secret" section, select "Use own dedicated client secret", then click Browse and choose the file you've just downloaded.
1. Click "Logout to apply changes".
1. The Jiotty login window should now say at the top that you're using your own Google API secret. Log in as usual. Google shows the unverified app warning, because you have just created your own Google app identity, which Google has not verified.
1. On the warning page, click Advanced, then "Go to Jiotty (unsafe)", allow all the listed permissions, and you're done.

# FAQ
## Can I upload photos in "Storage saver" quality instead of "Original quality"?
Not directly. The Google Photos API only uploads in original quality, so everything uploaded takes up space in your Google account.
User @grantpinkerton [suggested the following workaround](https://github.com/ylexus/jiotty-photos-uploader/issues/22#issuecomment-618346027) back in 2020, when "Storage saver" was called "High quality". Google has changed its storage plans since, so check that the "recover storage" option still exists in Google Photos settings before relying on it.
> I was uploading a lot of images so for me it was easier to buy 100gb of space for a month, upload everything i needed, compress the images every day and then cancel my 100gb subscription. Hope that helps.
> * Buy enough Google Storage for 1 month to hold all of your library.
> * Upload your library using Jiotty.
> * Go to photos.google.com, and click on the hamburger menu after signing in with the account.
> * Click on Settings, and switch to High Quality. As soon as you do that, you will see a prompt “Recover XYZ.abc GB of storage by also compressing existing items (this can’t be undone).”
> * Check the box and click on the Confirm button. Google Photos will start reducing the size of the photo of the uploaded images to match with High Quality. You should see a message, “Compressing photos & videos to high quality.”. Depending on the size of the images and videos uploaded in Original quality, it may take time. You can close the windows and come back later to check how much storage was recovered. You can note down the amount of storage space left, which is available with the Original radio button option.
> * Cancel the storage subscription.
>
> Note: You can only restore storage once a day.

## If a photo has already been uploaded, will a duplicate be created?
No.
1. If a photo or video has been uploaded by Jiotty (with the same Client Secret, if using [your own Google API secret](#using-your-own-google-api-client-secret)), and you selected to resume uploads, Jiotty will not even attempt to upload it again.
1. If a photo or video has been uploaded by Jiotty (with the same Client Secret, if using [your own Google API secret](#using-your-own-google-api-client-secret)), and you selected not to resume uploads, Jiotty will upload it again, but Google Photos will match it to the previously uploaded photo, and no duplicate will be created.
1. If you uploaded a photo or video yourself before, via the Google Photos website or app, any other app, or Jiotty with a different [Google API Client Secret](#using-your-own-google-api-client-secret), and you ask Jiotty to upload it again, Google Photos matches it to the photo already in your library, and no duplicate is created. Jiotty then adds that photo to the album that matches the folder. If the photo was already in one of your own albums, it stays there too, so it appears in both.

Versions before 2.2.1 had an "Upload Method" choice in Settings. Its second option, which sorted album items by the date taken, could not add such previously uploaded photos to an album, and since Google's API changes of 2025 a single such photo stopped the whole batch of up to 50 photos it was uploaded with from being added to the album. The option was removed in 2.2.1, and Jiotty always uses the method that works. See [In what order do photos appear in an album?](#in-what-order-do-photos-appear-in-an-album)

## In what order do photos appear in an album?
In the order of their file names, which is the order Jiotty uploads them in, not by the date they were taken. To sort an album by date, open it in Google Photos on the web, click ⋮ > Edit album > Sort photos, and choose Oldest first or Newest first.

## If an album existed, will a duplicate be created?
1. If the album was created by Jiotty before (with the same Client Secret, if using [your own Google API secret](#using-your-own-google-api-client-secret)), it is reused.
2. If you created the album yourself in Google Photos, or it was created by another app, or by Jiotty with a different [Google API Client Secret](#using-your-own-google-api-client-secret), Jiotty cannot see it, so it creates a new album with the same name and puts the uploaded photos there. You will have two albums with the same name, see [Limitations](#limitations).

## How do I upload only some files, or ignore some?
Open Settings (Preferences on macOS) and add file or folder patterns to "Ignore these files or folders", or to "Only include these files or folders". Patterns can be glob patterns or regular expressions. If you are not sure what those are, just add the file names you want to ignore, one per line, each prefixed with `glob:**/`, for example `glob:**/description.txt`.

## Sometimes the uploader seems to be stuck loading albums or uploading files
This is most likely due to the [Google Photos API quota](https://developers.google.com/photos/library/guides/api-limits-quotas), a daily limit on the number of requests that is shared by all users of the app. When the quota runs out, the uploader shows a flashing warning sign explaining what is happening. Raising the quota would cost money, and I don't want to charge for the app. The solution is to use your own Google API Client Secret, which comes with its own quota, see [Using your own Google API Client Secret](#using-your-own-google-api-client-secret).

# Limitations
Some limitations exist because the Google Photos API does not let apps do certain things that you can do in the Google Photos website or app.
1. Since March 2025 Google only lets an app see the albums and photos that the app itself created. If an album was created by yourself in Google Photos, or by another app, or by Jiotty using a different [Google API Client Secret](#using-your-own-google-api-client-secret), and this album happens to have the same name as the folder that you asked Jiotty to upload, then Jiotty cannot see it or add anything to it. It creates a new album with the same name instead, so you end up with two albums of that name. If using [your own Google API Client Secret](#using-your-own-google-api-client-secret), use the same one for the whole upload, and do not mix shared and personal secrets, or different personal secrets.
2. Photos in Jiotty's albums are ordered by file name, not by the date taken, see [In what order do photos appear in an album?](#in-what-order-do-photos-appear-in-an-album)
3. Google Photos reads the date and time a photo or video was taken from the file's metadata, such as EXIF, the date and time your camera wrote into the file, and this works with Jiotty uploads too. When a file has no such metadata, the Google Photos website uses the file's modification time instead, which is less reliable but often better than nothing. The Google Photos API does not let apps set the date and time of uploaded media, so Jiotty cannot do the same, and Google Photos uses the time the file was uploaded. The only workaround is to use a tool such as https://exiftool.org, with some scripting, to write the files' modification times into their metadata before uploading them with Jiotty.
4. The Google Photos API only uploads in original quality, so all uploaded media takes up space in your Google account. See [this workaround](#can-i-upload-photos-in-storage-saver-quality-instead-of-original-quality).

# Problems?
For suggestions and bug reports, feel free to [browse for existing issues and create new ones here](https://github.com/ylexus/jiotty-photos-uploader/issues) or post to [Google Groups](https://groups.google.com/forum/#!forum/jiotty-photos-uploader-support).

# Support the project
I am developing the application in my free time. If you find it useful, I would appreciate it if you supported the project by [donating here](https://paypal.me/yudichev).

[[Privacy Policy|Privacy Policy]]
