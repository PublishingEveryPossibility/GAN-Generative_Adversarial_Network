# Generating clothing images with a GAN

A generator learns to create grayscale clothing images while a discriminator learns to distinguish generated samples from Fashion-MNIST examples. The notebook uses TensorFlow and Keras to build and train both networks.

## Run the notebook

Open [GAN.ipynb](GAN.ipynb) in a Python 3 Jupyter environment. Install the dependencies in a notebook cell with `%pip install tensorflow numpy matplotlib`. Run the cells in order.

The first run downloads Fashion-MNIST. The final cell requests 10,000 training iterations with batches of 64 and a sample interval of 1,000. For a short check, reduce both the training length and the interval. Compare sample grids for variety as well as recognizable shapes. Repeated shapes can indicate mode collapse.

## AI experiments and model interpretation

[Income classification and fairness](https://github.com/PublishingEveryPossibility/Bias-Detection-Exercise) · [SHAP for housing predictions](https://github.com/PublishingEveryPossibility/SHAP-value)
