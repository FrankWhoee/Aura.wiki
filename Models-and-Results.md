# Models
Find here all the information about our models, their structures, performances and analysis.

## Model-11
### Accuracy and Results

| Dataset | Accuracy | Loss | Dataset size |
| ------- | -------- | ---- | ------------ |
| Training  | 0.9897 | 0.0380  | 270179  |
| Testing  | 0.9964  | 0.0149  | 30018 |

<img src="https://raw.githubusercontent.com/FrankWhoee/Aura/master/assets/Figures/Model-11-results.png" alt="results-histogram">

### Structure
<img src="https://raw.githubusercontent.com/FrankWhoee/Aura/master/assets/Figures/convolutions.png" alt="convolutional">
Figure 1
<img src="https://raw.githubusercontent.com/FrankWhoee/Aura/master/assets/Figures/neuralnet.png" alt="neuralnet">
Figure 2 <br>
Note: Output layer of Figure 1 is the same as Figure 2.
<br>
<a href="https://codepen.io/FrankWhoee/pen/NoeXPy/">3D-Visualisation of Model-11</a>

### Analysis
We trained a total of 11 models, and the 11th model, which incorporated the Brain Tumour Progression, RIDER Neuro MRI, and HCP Young Adult databases achieved an accuracy of 98.97% on the training set, while attaining a 99.64% accuracy on the test set. The loss was notably lower for the test set than the training set, proving that the model has not overfitted [CN], neither has the model under fitted, since the accuracy is at an acceptable standard. The training involved 1239 patients, 1200 from the HCP Young Adult database, 19 from the RIDER Neuro MRI database, and 20 from the Brain Tumour Progression database. This came to a total of 300197 images, with 90% of it being used for training and 10% for validation.