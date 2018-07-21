**Get the pretrained model**
* Clone darknet github rep0
```
git clone https://github.com/AlexeyAB/darknet.git
cd darknet
```
* Change Makefile to compile GPU training
```
vi Makefile
(Change the GPU and CUDANN from 0 to 1 and save it)
Make
```
* Once it's complete, you will be able to run the below command successfully
```
./darknet
```
* Create the folder called 'cfg_traffic'

* Get the content from the below link and store it in the above created folder.
```
Link: https://drive.google.com/open?id=1xc2o8sVKy_gZjZcpZe1-ECIxadreuMsA 
```
* Create folder called 'weights'

* Download the darknet weights trained on imagenet from the below link and saved to above folder.
```
Link: https://medium.com/r/?url=https%3A%2F%2Fpjreddie.com%2Fmedia%2Ffiles%2Fdarknet53.conv.74
```
**Now we need to prepare the annotated dataset for the training**
* Create a folder called 'data_traffic'
* Download the python file for training dataset preparation from below link and copied to the above folder
```
Link: https://drive.google.com/open?id=1_X0wMVKAIhMrAMDMqY8vAQr7mLuAZNRG
```
* Edit the file to change to point the annotated dataset
* Run the file using python command will generate train.txt and test.txt

 


