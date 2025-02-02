1. Download the ZIP file (**not** the source code) from the [releases page](https://github.com/champred/pokeemerald/releases) for the version of the game you want to play.
2. Extract the ZIP to your Tracker extensions folder so that it looks like this:

![image](https://github.com/user-attachments/assets/ff6dda1f-b71c-4b38-94d0-d7b9e630d9fe)

3. Locate the patch (BPS file) for your game inside of the folder you unzipped in the previous step.
4. Apply the patch to a **clean** ROM using the [patcher](https://www.marcrobledo.com/RomPatcher.js/). If it is not clean the site will show an error message.
5. Configure the "New Runs" page in your tracker to use `upr.jar` (from the unzipped folder) and the **patched** ROM from the previous step. There are provided settings files, but you may use other settings as long as they don't use any unsupported options (which will be mentioned in the release description). It should look something like this:

![image](https://github.com/user-attachments/assets/2aa3c0ad-f0b5-463e-9f8d-5fa679025e88)

6. Configure the "Extensions" page in your tracker by clicking "Install New" and enabling the extension by marking the box here:

![image](https://github.com/user-attachments/assets/88a2bfaf-8f17-42e5-8041-14a6bd218053)

7. **Important note for MAX.Dex (FireRed)**: you must first load the _unrandomized_ ROM before attempting to randomize, as this will copy over the necessary file. Alternatively you can do this manually by copying the `custom_offsets.ini` from the version you're playing to the same folder as `upr.jar`. It is _very_ important that the JAR is left where it comes, as the extension depends on it being in that location.