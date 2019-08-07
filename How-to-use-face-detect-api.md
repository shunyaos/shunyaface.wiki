# Using Face Detection with the Shunyaface

## Code example

**Here is a sample code which reads an image and plots a bounding box on the face and also plots the facial landmarks such as lips and the eyes**

``` 
// Header file for Shunyaface(Face-Recognition/Detection)
#include "shunyaface.h"
#include "opencv2/opencv.hpp"
#include <bits/stdc++.h>
#include "fstream"
using namespace std;
using namespace cv;
int main(int argc, char** argv){
	// Create instance of class FaceRec
	FaceRec facerec;
	Mat frame;
	Mat frame2;
	// Read the image using OpenCV			
	frame = imread("roger2.jpg", CV_LOAD_IMAGE_COLOR);
	// Pass the frame to the detect function which will return the frame with a bounding-box on the face and points on the lips and eyes
	frame2 = facerec.detect(frame); 
	// Display the frame to the user
	imshow("face-detect", frame2);
	waitKey(0);
	return(0);
}
```

**You can find the source code here along with the necessary files for compilation below:**

[sample-facedetect.tar.gz](https://drive.google.com/open?id=1a-bMYAAD1x6B9Rcm8RgM0LbNZn20IJ9I)

**To compile this code run the following command:**

``` shell
tar -xvzf sample-facedetect.tar.gz
cd sample-facedetect
./setup.sh
```

**Note: You need to have cmake and face-rec installed**

**To run this code run the following command:**

``` shell
./build/facedetect
```

**Expected Output:**

![Output](https://drive.google.com/open?id=1z2IbIYsBnm2KV5XeJu92DOWP5_3uHtZ4)

## API

### `detect()`

**Description** : Detects a face and plots a bounding box(on the detected face) and facial landmarks(eyes and ends of the lips) on the given frame

**Parameters**  

*  `frame`(Mat) - A frame captured or read from OpenCV 

**Return-type** : cv::Mat

**Returns**: frame having bounding box and facial landmarks plotted on it

**Usage** :

```
Facerec facerec  //create an instance of class FaceRec
cv::Mat frame  
second_frame = facerec.detect (frame); //call detect using facerec instance
//the frame above given is raw frame
```

---
