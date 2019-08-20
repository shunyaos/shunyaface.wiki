# Shunyaface API list and description

## Face Detection API - Beta

| **API** | **Description** | **Details** |
| ------ | ------ | ------ |
| `detect()`| detects a face and returns a frame with a bounding box on the face and facial landmarks plotted on it.| [Read More](#detect ) |
|`face_features()` | detects a face and returns the co-ordinates of the bounding box on the face and facial landmarks plotted on the frame | [Read More](#face_features ) |

## Face Recogntion API - Alpha (Developer testing only) 
| **API** | **Description** | **Details** |
| ------ | ------ | ------ |
| `embeddings()` | Returns embeddings for frame which is 128-D vector  | [Read More](#embeddings) |
| `same_face()` | returns true if two images belong to same person. | [Read More](#same_face) |

## Database API - Alpha (Developer testing only) 

| **API** | **Description** | **Details** |
| ------ | ------ | ------ |
| `add_face()`| adds face to database.| [Read More](#add_face) |
| `find_face()`| find face from database.| [Read More](#find_face) |
| `db_flush()`| flushes the database entries.| [Read More](#db_flush) |

## Continuous API - Alpha (Developer testing only) 
| **API** | **Description** | **Details** |
| ------ | ------ | ------ |
| `webcam_loop()` | performs face detection in while loop | [Read More](#webcam_loop)|

---

# Detailed API description

## Face Detection API

### `detect()` 

**Description** : Detects a face and plots a bounding box(on the detected face) and facial landmarks(eyes and ends of the lips) on the given frame

**Return-type** : cv::Mat

**Returns**: frame having bounding box and facial landmarks plotted on it

**Usage** :
           
           Facerec facerec  //create an instance of class FaceRec

           cv::Mat frame  

           second_frame = facerec.detect (frame); //call detect using facerec instance
         //the frame above given is raw frame

### `face_features()`

**Description** : detects a face and returns the co-ordinates of the bounding box on the face and facial landmarks plotted on the frame

**Return-type** : SMtcnnFace;

      Struct SMtcnnFace{
              
            float score;
            int boundingBox[4];   //x1, y1, x2, y2;
            int landmark[10];      //x1, x2, x3, x4, x5, y1, y2, y3, y4, y5
      }

**Usage**: 

       FaceRec facerec;    //create an instance for FaceRec class.

       SMtcnnFace bbox;

       bbox = facerec.face_features(frame);  //call face_features using facerec instance
         //the frame above given is raw frame 

---

## Face Recogntion API

### `embeddings()`

**Description** : returns vector of 128-D having unique face information

**Return-type** : vector<float> 

**Usage** : 

        FaceRec facerec;   // create an instance for FaceRec class

        vector<float> features; 

        features = facerec.embeddings(frame);  //call embeddings using facerec instance
         //the frame above given is raw frame 

---

### `same_face()`

**Description** : checks whether two frames belong to same person or not  

**Return-type** : bool

**Returns** : 

          returns true , if two frames belong to same person

          returns false, if two frames doesn't belong to same person

**Usage** : 

          FaceRec facerec   //create an instance for FaceRec class.

          bool val;

          val = facerec.same_face(frame1, frame2);  //call same_face using facerec instance
         //the frame above given is raw frame


---

## Database API

### `add_face()`

**Description** : adds facial features to database with name tag  

**Return-type** : void

**Usage** : 

         FaceRec facerec  //create an instance for FaceRec class.

         facerec.add_face(frame,name);  //call add_face using facerec instance
         //the frame above given is raw frame

---

### `find_face()`

**Description**: find name of face from the database  

**Return-type**: string 

**Returns** :
   returns name for the person if found in the database or returns "null".

**Usage**: 

          FaceRec facerec;  //create an instance for FaceRec class.

          string name;
          
          name = facerec.find_face(frame);   // call find_face using facerec instance
          //the frame above given is raw frame
---


### `db_flush()`

**Description** : flushes the database entries 

**Return-type**: void

**usage** : 

          FaceRec facerec;   //create an instance for FaceRec class.

          facerec.db_flush()  //call db_flush using facerec instance.

---
## Continuous API

### `webcam_loop()`

**Description** : Detects faces in while loop   

**Return-type** : void


**Usage** : 

           FaceRec facerec;    //create an instance for FaceRec class.

           facerec.webcam_loop()  //call webcam_loop using facerec instance.
---
