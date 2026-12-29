[SceneNote](../README.en.md) · [한국어](data.ko.md)

# Taking care of your material

## Before capturing a screen

Hide notifications, client names, passwords and meeting links. If you prefer to avoid browser screen sharing, import a cropped sample image.

## Windows

**Moving your library from an earlier standalone app**

1. Close the old app. Back up `%LOCALAPPDATA%\SceneNote\CaptureVault` and leave room for another copy of your library.
2. Open [SceneNote from Microsoft Store](https://apps.microsoft.com/detail/9PG5B36Q69GD). If the new library does not exist, version 3.3.3.0 checks the old library and copies its contents to `%USERPROFILE%\SceneNote\CaptureVault`. The old library stays intact.
3. Check your scenes, handwriting and notes in the new app. The two libraries do not sync. Your library in the user profile remains after you uninstall the Store app.

## Where does it go?

- **Local storage** belongs to the device. On the web, each browser profile has its own library. Clearing site data or closing a private browsing session can remove your material.
- **Optional sync** in supported test builds may send existing and new material to the personal cloud you connect. Check the service and account on both devices. If prompted for an iCloud Drive folder, select the same folder on each device. Supported providers vary by platform and version.
- **Recording sync** has its own switch in supported test builds. Turning it on sends existing and new audio, categories, transcripts, speaker labels and timestamps to your personal drive. Get permission before recording other people. You may receive audio first and the text later, once your connected Mac has finished transcribing. Moving a recording to the Trash on your Mac leaves previously synced copies in place. Check the words and speaker labels against the original audio.
- **Deletion** can affect every category containing the same scene. To remove it from one category, edit its category assignments instead. Deletions may sync to other devices. Keep an independent backup.
- **Moving your library?** Keep the editable originals separately. The study ZIP is designed for reading and sharing. Do not rely on it to restore all editable app data and settings.

## Before sharing

**Before sharing**　In SceneNote 3.3.3.0 for Windows, even a one-page selection can include the entire category note in the PDF. Choose PNG or JPG to leave out typed notes. Exports can differ in other versions and on the web.

1. Check every PDF page for scenes, handwriting and notes you want to keep private.
2. PNG and JPG files show ink and anything already visible in the picture.
3. In the Windows 3.3.3.0 study ZIP, `AI용_메모.txt` contains categories and notes. Original PDFs in `원본자료/` can reveal anything you covered with ink. Check each file before sending.
4. Keep real material out of public issues. See [How to report a problem](../CONTRIBUTING.md).
