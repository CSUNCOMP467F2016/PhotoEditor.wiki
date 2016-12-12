**Scale Image**

***

Image scaling was not implemented in our finalized code; however, I will explain how it works. Scaled image works based on three important values, the width, height, and aspect ratio. Using our imageAspectScaled function we can take the width and height of the image uploaded into the app. Based on this width and height, we create an aspect ratio and store it into a variable imageAspectRatio. If the new canvas picture is larger than the original aspect ratio, then we use a function resizeFactor to change the size of width and height of the new image, thus scaling the image properly using a correct aspect ratio.

**Rounded Image**

***

Rounded image works similarly to scaling. The algorithm behind rounded imaging is taking the width and height of the photo uploaded. Whichever value is smaller, the circle is drawn by taking the length of the smallest side, creating a midpoint from the diameter and drawing a circle from the radius. Around the circle, a square is formed with the new radius value. The RGBA colors of the circle remain the same, anything outside the circle becomes set to 255 or the matching color of the background we are using in the application. This creates a circle image which can be used for profile pictures.
