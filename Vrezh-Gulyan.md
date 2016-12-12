**General UI**
 The user interface was designed to be as user-friendly as possible. Tapping of the camera button allows you to select between taking a new picture to edit, or selecting one from the library. After that you press the edit button which takes you to the next screen. On this screen there are multiple buttons linked that are connected to the appropriate functions in code to filter, rotate, or flip the pictures. Using swift optionals all of this code has error handling which makes sure that values are valid before attempting to use them. Where appropriate default values are used in place of the submitted values in case of an error.

**Home Controller**
- Allows for importing images from the phones photo library
- Allows for capturing images from the back or front-facing camera

**Edit Controller**
- Captures touch events from the user to manipulate the photos
- Has a button to reset the photo back to the standard image
- After editing is done the save button allows you to save the edited image to your photo library and be used in other apps or on social media.

**Color Filter**
 The color filter works using the openGl shader language called glsl. On iOs the only way to use this language is to pass in the appropriate code as a string. This function then proceeds by receiving each pixel of a photo one by one and manipulating its rgb values. Depending on what color filters are being applied the red, green, and blue channels are being modified to get the desired result. After every pixel is done being manipulated the new image is returned, converted back into a uiImage(swifts default image format) and displayed to the user.