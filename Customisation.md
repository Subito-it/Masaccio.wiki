Attributes
-----

Besides the standard `android:` attributes, custom ones has been defined to be able to set specific parameter related to the view.

Below a list of the attributes, their default value (if any) and their correspondent Java method (if any).

#### Center Face

Tells the view whether to automatically crop the image so to center an eventually detected face.

- XML Attribute:`masaccio:center_face` 
- Method: `MasaccioImageView.setCenterFace(boolean)` 
- Default value: `false` 

#### Face Detection Activation Flags

Sets the flags indicating in which situation to activate the face detection (0 means always).
Possible values regards the aspect ratio of the source image, that is, if the height is greater than the width (`portraitImage`), the width is greater than the height (`landscapeImage`) or they are equals (`squareImage`). Note that the flags can be composed with `|` in the XML or with `&` in Java.
Note also that, in case the center face attribute is `false`, the flags will be ignored.

- XML Attribute: `masaccio:activate_face_detection` 
- Method: `MasaccioImageView.setActivateDetectionFlags(int)`  
- Default value: `0` 