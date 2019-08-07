# Performing Face Recognition with the Shunyaface Library(API's)

## Code example

**Here is a sample code which lets the user choose whether he wants to register or detect. Once the user selects Register by providing 2 on the commandline he/she will be prompted to enter his/her name and the face will be registered. When user enter 1 the camera will capture a frame and return the name of the detected face.**

``` 
// Header file for Shunyaface
#include "shunyaface.h"
#include "opencv2/opencv.hpp"
#include <bits/stdc++.h>
#include "fstream"
using namespace std;
using namespace cv;
int main(int argc, char** argv){
	string name,person;
	// Create instance of class FaceRec
	FaceRec facerec;
	//choice will be used to store the User selection(detection,register,etc.)
	int choice;
	Mat frame;
	while(1)
	{
		cout << "Enter 1 to Dectect 2 to Register and 3 to exit" << endl;
		cin >> choice; 
		// check User's selection. Result will contain 1 if he/she selects Detect
		if(choice == 1)
		{	
			cout << "Detect Face"<<endl;
			// Capture a frame			
			VideoCapture cap(0);	
			cap >> frame;
			// Pass the frame to the find_face function which will return the name of the person
			name = facerec.find_face(frame);
			// Display the name of the person on the commandline
			cout << "The person found is:" <<name<<endl; 
		}
		// Check if user chose Register a face
		else if(choice == 2)
		{	
			cout << "Enter name of person to register"<<endl;
			// Take person's name as input
			cin >> person;	
			// Capture a frame
			VideoCapture cap(0);	
			cap >> frame;
			// Call add_face function which will register the face and store in the database called database.txt
			facerec.add_face(frame,person);
			cout << "Face is Registered"<<endl;
		}
		// Exit the program
		else 
		{
			cout<< "Exit" << endl;
			return(0);
		}
	}
}
```

**You can find the source code along with the necessary files for compilation below:**

[sample-facerecognize.tar.gz](uploads/e79a885537fbd820ebce0e2203073e4f/sample-facerecognize.tar.gz)

**To compile this code run the following command:**

``` shell
tar -xvzf sample-facerecognize.tar.gz
cd sample-facerecognize
./setup.sh
```

**Note: You need to have cmake and face-rec installed**

**To run this code run the following command:**

``` shell
./build/facetest
```

## API

### `add_face()`

**Description** : adds facial features to database with name tag

**Parameters**  

*  `frame`(Mat) - A frame captured or read from OpenCV 
*  `string` - Name of the person

**Return-type** : void

**Usage** :

```
Facerec facerec  //create an instance of class FaceRec
cv::Mat frame  
facerec.add_face(frame,name); //call add_face using facerec instance
//the frame above given is raw frame
```

---

### `find_face()`

**Description** : finds name of face from the database

**Parameters**  

*  `frame`(Mat) - A frame captured or read from OpenCV 

**Return-type** : string

**Returns** : returns name for the person if found in the database or returns "null".

**Usage** :

```
Facerec facerec  //create an instance of class FaceRec
cv::Mat frame  
string name;
name = facerec.find_face(frame); //call find_face using facerec instance
//the frame above given is raw frame
```

---