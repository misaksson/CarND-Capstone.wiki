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

