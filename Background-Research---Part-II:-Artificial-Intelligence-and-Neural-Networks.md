Deep learning is a substrate of machine learning and artificial intelligence, where computers teach themselves how to learn by example. Generally, this involves large datasets and vast amounts of computing power. By analyzing the various training datasets, the deep learning model learns how to complete certain tasks.
An algorithmic approach to machine learning involves the development of artificial neural networks. In our deep learning model, we utilize a particular type of neural network, called a convolutional neural network or CNN for short. CNNs have been popularized by their ability to conduct image analysis, classification, and identification through the detection of patterns in images. These patterns, whether they be shapes, lines, or curves, are further analyzed to detect objects or entire scenes (Stanford Deep Learning). This type of neural network is composed of tradition input, output, and hidden convolutional layers.
## Convolutional Neural Networks
CNNs are composed of five essential parts: convolution, max pooling, dropout, flattening, and fully connected layers. Different CNNs have different modifications on them, but the basic structure of a CNN contains the aforementioned parts.
## Defining a Neural Network
A neural network is made up of inputs, layers of neurons and an output. Simply put, inputs are just a numerical value, which is processed by the neurons to create an output. A neuron can accept multiple inputs to process. The first type of artificial neurons created in the 1950s and 1960s by the scientist Frank Rosenblatt were called perceptrons (Michael Nielsen). Perceptrons took the sum of one or more inputs, multiplied a weight, w to each input. A bias, b can also be applied to this sum. This sum is then evaluated according to a threshold, t- if the sum was greater or less than t, it would return 1 or 0, respectively. This operation can be represented in the formula:
<p align="center">
<img src="https://raw.githubusercontent.com/FrankWhoee/Aura/master/assets/Equations/Equation1.png" alt="Equation_1" width="200"> <br>
Equation 1
</p>
These weights, biases, and thresholds can then be adjusted to achieve the best predictive model. However, perceptrons only output either 1 or 0, which leads to a limit on the complexity of the model. Instead, sigmoid neurons are used instead in modern models because they return values from a range of 0 to 1, inclusive. This way, information is not lost between neurons, and floating point numbers can be passed between neurons. The operation done by a sigmoid neuron is represented by this equation:

<p align="center">
<img src="https://raw.githubusercontent.com/FrankWhoee/Aura/master/assets/Equations/Equation2.png" alt="Equation_2" width="200"> <br>
Equation 2
</p>

The sigma is a sigmoid function, which is defined by this equation:

<p align="center">
<img src="https://raw.githubusercontent.com/FrankWhoee/Aura/master/assets/Equations/Equation3.png" alt="Equation_3" width="200"> <br>
Equation 3
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/FrankWhoee/Aura/master/assets/Figures/Figure1.png" alt="Equation_1" width="200"> <br>
Graph of the sigmoid function. Made with Desmos. <br>
Figure 1
</p>

These neurons, if not the output neurons, will pass their results to more neurons, and eventually, output neurons. These complete final processing of the values and return a confidence of prediction between 0 and 1, inclusive. However, sigmoid neurons are not used all the time; sometimes an activation function can be used, where the output would be:
<p align="center">
<img src="https://raw.githubusercontent.com/FrankWhoee/Aura/master/assets/Equations/Equation4.png" alt="Equation_4" width="200"> <br>
Equation 4
</p>
This process is called feedforwarding. Feedforwarding is when a neural network takes an input and passes it through each layer of neurons to generate an output. However, to train a neural network to have predictive power, backpropagation must be used. The output from a feedforward can be used to find the loss, a measure of the performance of a neural network. Loss can be calculated using this equation:
<p align="center">
<img src="https://raw.githubusercontent.com/FrankWhoee/Aura/master/assets/Equations/Equation5.png" alt="Equation_5" width="200"> <br>
Equation 5
</p>
In this equation, n is the total number of training inputs, ŷ is the output of the neural network, and y is the actual value. To calculate how to adjust our weights, we take the derivative and commonly the second derivative of the loss function to slowly optimize the neural network toward the minima of loss, a process known as gradient descent.

## Overfitting and Underfitting
An optimized neural network is supposed to generalize itself to data after training. This allows the model to recognize data it has never seen before. Overfitting is when a neural network trains the model to fit specifically to the training data so that when new data is provided, the model gives an incorrect answer. Overfitting occurs when the neural network observes irrelevant noise in the data, which could be caused by a small dataset or training on the same dataset for too many epochs. When overfitting occurs, the training accuracy rises to  ≈1.0, while the testing accuracy significantly drops.
Underfitting occurs when a neural network is unable to model the training data or generalize to new data. This occurs the model’s structure does not match the data, leading to low accuracy and high loss. 
## Convolution
Convolving is a process by which important features of a matrix can be extracted. For simplicity’s sake, this explanation will describe a two-dimensional matrix. A matrix is received via the input layer, and a kernel of set dimensions is applied. The kernel, which is a matrix with matching dimensionality is assigned to an appropriate section of the input matrix with identical dimensions to the kernel. The two matrices undergo an element-wise multiplication, and the resulting elements are added together to create a single value. The kernel is then shifted by one element in the appropriate direction. These steps are iterated until a two-dimensional matrix with the resulting single values assigned to their corresponding coordinates. Padding is added to prevent down-sampling of the image. This produced matrix is referred to as a feature map. The ultimate goal of convolution is to filter out noise so that the neural network does not pick up on irrelevant data. While training, the kernel’s elements are trained so that convolutions achieve the best predictions.
## Max Pooling and Dropout
Max pooling is a method of downsampling an image. A matrix sections the input, and a new matrix with the greatest values from every section is generated. The effect of max pooling is the prevention of overfitting, as well as expediting the training process. After max pooling, an image is at a lower resolution, which reduces irrelevant noise in the data, and lowers the number of elements in the matrix that will be processed by the neural network. Since there is less noise, it is less likely the neural network will overfit, leading to a more optimized CNN. 
Dropout is another method for preventing overfitting during training. Dropout refers to the random ignorance of neurons in the neural network, an idea developed from a theory of the sex’s in evolution. According to Nitish Srivastava, a PhD student at the University of Toronto, a comparison shows that sexual reproduction is the way most advanced organisms have evolved, however it stands to reason that asexual reproduction should be more effective. Asexual reproduction creates an offspring with a slightly mutated copy of the parent’s genes, while sexual reproduction involves taking half the genes of one parent and half of the other, with some random mutations, to create an offspring. Sexual reproduction seems likely to break up co-adapted sets of genes, especially if these sets are large and intuitively, this should decrease the fitness of organisms that have already evolved complicated co-adaptations. A possible explanation of this phenomenon is that the mixing of co-adapted sets of genes requires the ability to cooperate with other random sets from the genes. This induces robustness in the gene since it cannot simply rely on a large set of partners to be present at all times: it must learn to be useful on its own or in collaboration with other genes. This means that sexual reproduction is useful, not just to spread important genes, but also to reduce complex co-adaptations, thereby reducing the chance that a new gene improves the fitness of an individual. By applying this concept to neural networks, neurons will learn to be more robust on their own, without dependence upon other neurons to correct its shortcomings. This can be facilitated through dropout. 
## Flattening and Fully Connected Layers
Flattening is simply the conversion of a matrix with multiple dimensions into one dimension so that the input layer of neurons can accept input from a multiple dimension matrix. This allows the data to be passed to the fully connected layers, also known as dense layers. Dense layers are composed of our neural network, in the previous section ‘Defining a Neural Network.’
