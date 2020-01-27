# Visual Altimeter

## Project Requirements:
  
- Windows or Linux OS' are able to collect images in Airsim
- Python 3.6+
- Define image amount: 10000
- Define split size: 80/20
- Define the size of each image (goal is 224x224)
- Define grayscale or color: grayscale
- Define the number of classes: 3

***

## Project Scope

1. [Documentation](#documentation)  
2. [Modeling](#modeling)  
3. [Data Collection](#data-collection)  

***

### 1. Documentation

#### Tasks

* Record and explore ability and limitations of this project
* Maintain and document everything for Github repo.  
    * View other repositories with excellent README .md files.  
    * Ensure environments and issues are documented.  
    * Document Project Requirements, Computer Environment Requirements, and How to use Repo, etc.   
    * Ensure there is a structure for all final code with comments in code as necessary.  
    * Review code for Data Collection and Model Building.  

#### Current State

* Github is out of date.  
* Github repository has many documents.  
* Github repository code is not up to date.  
* ReadME file does not clarify much about the project.  

#### Future State

* ReadMe include Project Description, requirements, and any additional information for the repo.  
* All current information is held on Github.  
* Any test and rough draft work will be held in one repository under the team-members name.  
* No Data nor confidential information is uploaded to Github.  

***

### 2. Data Collection

#### Tasks

* Utilize the AirSim environment to create and label image data for training.  
* Optimize the data collection process.  
* Document code and Time it takes to run.  
 
#### Data Collection Requirements:

* Windows or Linux OS' are able to collect images in Airsim however, we recommend Windows for now
* Python 3.6 was used to build collect_images.py script. Python 3.6+ should work but has been untested
* Define image amount: 10000
* Define split size: 80/20
* Define the size of each image (goal is 224x224)
* Define grayscale or color: grayscale
* Define the number of classes: 3

##### collect_images.py file steps

The following is a description of what is happening in the collect_images.py file. 

* Steps collect_images.py script goes through the neighborhood environment in Airsim (5-10 Minute for 10,000 images).  
* The simulator must be launched.  
* The drone follows a rectangular route according to every 5 units (delta) at altitudes of 60, 75, and 90 ft.    altitudes and labels them.  
* Defined path points.  
* SimCoordinates() evenly spaces images between points.   
* Client.set_orientation() sets the camera and vehicle orientation.   

#### Future State

* Data will collect hundreds of thousands of images in 224x224 pixels to classify 10 different altitudes and upload them to the directory.  
* .md file will have instructions and descriptions on how to collect data.  
* Code explanations within collect_images.py script will be in comments.  
* Edit Script to run over 10 different altitudes (Classifications)

***

### 3. Modeling

#### Tasks

* Set up the small scale(few images) POC for a Resnet50 in Keras
    * Keras or Pytorch
    * 1000 images (224x224)
    * Define/Visualize Measurement Process
* Optimize any preprocessing or model steps
* Document Code

#### Current State

* .py script was implemented to use a Convolutional Neural Network
* Classifies images into 3 different altitudes

#### Future State

* Document and add comments to the code base to help beginners out
* Use Keras/Pytorch to use ResNet50 on hundreds of thousands of images
* Classifies images into 10 different altitudes

*** 

