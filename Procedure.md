Due to the nature of our project, an exact procedure can not be produced, but a general overview is possible. The procedure is split into three sections: Data Extraction, Training and Testing
## Data Extraction
The process of data extraction varies between file types, but in for our project, the file types were primarily DICOMs and NIfTI files; we wrote two tools to extract data into an .aura file. A .aura file is essentially a numpy array either in float 64 or float 16, depending on the number of images. These two tools will iterate through each image in a directory containing all the DICOM or NIfTI files, resize to dimensions 256 by 256 and append to an output numpy array, which will eventually be saved to a .aura file, with the file name containing the file dimensions. File dimensions are stored within two braces: `{}`. Dimensions are separated by x’s: for example, an image array named `HELLO_WORLD` with 400 000 images, all 256 long and 256 wide would have the aura dimension format `HELLO_WORLD{256x256x400000}.aura`. This tells the aura parser the dimensions of the array for it to parse the file back into a numpy array. The two tools mentioned are called `dcm_extractor.py` and `nii_extractor.py`.

## Training
Training involves lots of fine-tuning and testing to optimise the model to fit the data. There are several variables that can be adjusted in our convolutional neural network: number of convolutional layers, amount of max pooling, number of dropouts, dropout value, number of fully connected layers, and number of neurons in dense layers. It took us over a month of fine tuning to create Model-10. The general guideline is to reduce overfitting and to prevent underfitting. Overfitting can be detected when a model has an unreasonably high training accuracy and a low testing accuracy. To reduce overfitting, we found that certain steps can be taken:
* Collect more data
* Adjust model structure
* Increase dropout
* Reduce architecture complexity

Collecting more data means that the model will be able to generalise to more situations, assuming is not exactly the same as before. Adjusting model structure can allow the model to better fit the data by adjusting the layers. Dropout is explained in a previous section so its effect will not be explored in this section. Reducing architecture complexity prevents the neural network from specifying to the data and failing to recognize training images. This often includes reducing layer or neuron count. 

## Technical Details
The platform we trained on was the Google Cloud Platform. The virtual machine instance we trained on consisted of 16 CPUs and 180 gigabytes of memory. The third version of the python language was used to code the CNN trainer as well as to execute the script. To detach from a session so that the training could run in the Cloud while the computer was off, screen was used. The proper installation procedure in Linux Bash is:
```
apt-get update
apt-get upgrade
apt-get install screen
```
Run sudo if necessary. To detach, `Ctrl + A` and `Ctrl + D` is used to detach from a session safely, without stopping the training process. The development environment used to build the scripts was Pycharm Professional Edition, while the execution of the code occurred only on the Cloud Platform with Python 3.
## Testing
To test a new model, the process is as follows:
* Load the model
* Load the testing data
* Select a random sample of images to view, to verify that images are valid.
* Evaluate the model based on testing data.
* Record reported accuracy.
* Use the model to predict individual images to test for functionality.
* Record predictions and repeat step 6 until confident that the model is valid.
