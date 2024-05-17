## MediaPipe

[MediaPipe](https://hand.mediapipe.dev/) allow real-time 3D hand recognition on your phone. Depth is grayed out.

![image](https://github.com/AR-tist/ARtist/assets/118040860/bc70e588-010b-4ac5-b023-8ffa3dd71c2a)

An ML Pipeline for Hand Tracking and Gesture Recognition

Our hand tracking solution utilizes an ML pipeline consisting of several models working together:
* A palm detector model (called BlazePalm) that operates on the full image and returns an oriented hand bounding box.
* A hand landmark model that operates on the cropped image region defined by the palm detector and returns high fidelity 3D hand keypoints.
* A gesture recognizer that classifies the previously computed keypoint configuration into a discrete set of gestures.

## Hand landmarks

The MediaPipe Hand Landmarker task lets you detect the landmarks of the hands in an image. You can use this task to locate key points of hands and render visual effects on them.

The hand landmark model bundle detects the keypoint localization of 21 hand-knuckle coordinates within the detected hand regions. The model was trained on approximately 30K real-world images, as well as several rendered synthetic hand models imposed over various backgrounds.
![image](https://github.com/AR-tist/ARtist/assets/118040860/a4249363-1711-452b-985b-9587c10e7b54)

`<Normalized Landmark (x=0.82465744 y=0.35935506 z=0.17578825)>`

Landmark coordinates optimized for the image.

X and Y are relative positions on the image (0 to 1)

Z is depth information about how far away from the camera

`<Landmark (x=0.0125016915 y=-0.025187666 z=0.03265381)>`

Landmark coordinates optimized for 3D environments.

Coordinates located from the center of the three-dimensional space for all X, Y, and Z