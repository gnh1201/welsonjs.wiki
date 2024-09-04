## Screen Time Feature
Starting from WelsonJS version 0.2.7.34, a feature called 'Screen Time' is supported.

This was introduced to enable integration with highly restrictive applications. It is useful in cases where integration methods like APIs are not supported, and the status can only be checked visually on the computer screen.

***This feature does not allow operation in the background.*** It only functions in `User Interactive` mode, where users can monitor the progress.

## How to Use

1. Configure the `settings.ini` file as follows:

    ```ini
    [Service]
    DISABLE_SCREEN_TIME=true
    ; SCREEN_TIME_PARAMS=backward,save,sample_ocr,sample_clipboard
    SCREEN_TIME_PARAMS=save
    ```

    The `save` parameter is used when you need to save screenshots. The save directory is located at `app/assets/img/_captured`.

2. Place the template (image fragment) you want to match in PNG format in the `app/assets/img/_templates` directory. If you need to ignore color values (grayscale), prefix the file name with `binary_`.

3. Run the service in `User Interactive` mode. Execute the `startInteractiveService.bat` file.

4. Through the `onServiceScreenTime()` event, you can receive the name of the matched template (image fragment) and the coordinates where it was matched. You can find an example of usage in `defaultService.js`.

## Available options
- `backward`: Searches the image from the end.
- `save`: Saves the screenshot for storage. The save path is `app/assets/img/_captured`.
- `sample_ocr`: Performs OCR (Use [Tesseract OCR](https://github.com/tesseract-ocr/tesseract)) in a 128x128 pixel area around the detected coordinates of the template (image fragment).
- `sample_clipboard`: Copies to the clipboard a 128x128 pixel area around the detected coordinates of the template (image fragment).

## Report abuse
- abuse@catswords.net
- ActivityPub [@catswords_oss@catswords.social](https://catswords.social/@catswords_oss)
- [Join Catswords on Microsoft Teams](https://teams.live.com/l/community/FEACHncAhq8ldnojAI)
