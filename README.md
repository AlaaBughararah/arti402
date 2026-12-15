
# ARTI402 – Deep Learning Labs

This repository contains my completed lab assignments for the ARTI402 Deep Learning course.

## Lab 1 – Neural Network Fundamentals

This lab covers:

- Neurons, weights, and biases
- Dense layers
- Matrix multiplication
- Forward propagation
- Building a basic neural network using NumPy

**Notebook:** [arti402_lab1_2240005619.ipynb](arti402_lab1_2240005619.ipynb)

## Lab 2 – Activations, Loss, and Network Learning

This lab covers:

- ReLU, sigmoid, and softmax activation functions
- Dense-layer implementation
- Categorical cross-entropy loss
- Numerical derivatives and gradient descent
- Backpropagation and the chain rule
- Training a neural network using NumPy

**Notebook:** [arti402_lab2_2240005619.ipynb](arti402_lab2_2240005619.ipynb)

## Lab 3 – CNN Architecture: The Four Building Blocks

This lab covers:

- Implementing convolution and ReLU
- Implementing max pooling and flattening
- Tracking tensor shapes and counting parameters
- Extracting features using frozen Sobel filters
- Training a fully connected classification head
- Comparing raw pixels with CNN features on shifted images
- Exploring how pooling affects translation invariance

The raw-pixel model achieved 100% training accuracy and 33.3% test accuracy. The CNN pipeline with global max pooling achieved 100% accuracy on both sets using 15 trained dense-layer parameters.

**Notebook:** [arti402_Lab3_2240005619.ipynb](arti402_Lab3_2240005619.ipynb)

## Lab 4 – Recurrent Networks: RNN, LSTM, and GRU

This lab covers:

- Implementing RNN and LSTM cells from scratch using NumPy
- Running a recurrent cell over a sequence and tracking its hidden state
- Comparing parameter counts for RNN, GRU, and LSTM
- Training a classifier on the final hidden states of frozen RNN and LSTM models
- Testing how sequence length and forget-gate bias affect memory

At 40 time steps, the RNN achieved 27.5% test accuracy and the LSTM achieved 94.2%. The LSTM’s accuracy dropped to 79.2% at 80 steps.

**Notebook:** [arti402_Lab4_2240005619.ipynb](arti402_Lab4_2240005619.ipynb)

To rerun Lab 4, place the lab’s `arti402_figures.py` file in the same folder as the notebook.

## Lab 5 – Backpropagation and Optimization Algorithms

This lab covers:

- Implementing backpropagation and verifying gradients against numerical derivatives
- Comparing the computational speed of backpropagation and numerical gradients
- Implementing SGD, SGD with momentum, RMSProp, and Adam from scratch using NumPy
- Applying learning rate decay and mini-batch training
- Visualizing optimizer behavior on a narrow loss surface
- Comparing optimizer performance on a spiral classification dataset
- Investigating the effect of different learning rates on Adam
- Examining generalization and overfitting through training and test accuracy

Backpropagation was approximately 199 times faster than numerical gradient computation. After 10,000 epochs, Adam achieved the highest training accuracy of 96.7% and test accuracy of 82.0%. The learning rate experiment also showed that Adam still requires appropriate tuning, with a learning rate of 0.05 achieving 95.7% training accuracy after 2,000 epochs.

**Notebook:** [arti402_Lab5_2240005619.ipynb](arti402_Lab5_2240005619.ipynb)

## Lab 6 – Regularization: Closing the Gap

This lab covers:

- Identifying overfitting through training and validation loss and accuracy curves
- Implementing L1 and L2 regularization and their gradients from scratch using NumPy
- Comparing the effects of L1 and L2 regularization on weight distributions
- Implementing inverted dropout for forward and backward propagation
- Investigating the effect of weight initialization on activation magnitudes in deep networks
- Implementing the forward pass of batch normalization
- Comparing baseline, L2, dropout, and combined regularization models
- Visualizing decision boundaries and evaluating model generalization

The baseline model achieved 98.3% training accuracy and 70.7% validation accuracy, with a generalization gap of 27.7 percentage points. L2 regularization achieved the best validation accuracy of 74.3%, reduced validation loss from 1.867 to 0.955, and narrowed the generalization gap to 22.3 percentage points. L1 regularization pushed approximately 60% of the weights toward zero, while L2 reduced the largest absolute weight from 19.0 to 1.8.

**Notebook:** [arti402_Lab6_2240005619.ipynb](arti402_Lab6_2240005619.ipynb)

To rerun Lab 6, place the lab’s `arti402_figures.py` file in the same folder as the notebook.

## Lab 7 – Introduction to TensorFlow and Keras

This lab covers:

- Building neural networks using the Keras Sequential API
- Compiling, training, and evaluating neural networks
- Using Adam and sparse categorical cross-entropy
- Applying L2 regularization and dropout
- Implementing early stopping with Keras callbacks
- Using tf.data pipelines for efficient training
- Understanding the difference between epochs and gradient updates
- Saving and reloading trained models
- Reproducing Lab 6 experiments using TensorFlow and Keras
- Visualizing decision boundaries and analyzing overfitting

The baseline achieved 98.3% training accuracy and 73.0% validation accuracy. L2 regularization achieved the highest validation accuracy of 73.3%, while early stopping achieved the lowest validation loss of 0.954. All three regularization techniques reduced validation loss compared with the baseline. The saved and reloaded model also produced identical predictions on the checked samples.

**Notebook:** [arti402_Lab7_2240005619.ipynb](arti402_Lab7_2240005619.ipynb)

To rerun Lab 7, place the lab's `arti402_figures.py` file in the same folder as the notebook.

## Lab 10 – Attention and Self-Attention

This lab covers:

- Implementing scaled dot-product attention from scratch using NumPy
- Understanding the Query, Key, and Value (Q, K, V) mechanism
- Exploring attention as a differentiable lookup operation
- Investigating the importance of scaling in preventing softmax saturation
- Comparing attention-based retrieval with a fixed-size bottleneck
- Implementing self-attention and visualizing attention weights using heatmaps
- Understanding the need for positional encoding and the concept of multi-head attention
- Implementing causal masking to prevent attention to future positions
- Comparing masked and unmasked self-attention weights

At a sequence length of 64, attention achieved 95.8% retrieval accuracy, compared to only 1.5% for the bottleneck approach. The causal masking experiment also demonstrated how attention can be restricted to current and previous positions, illustrating a fundamental mechanism used in GPT models.

**Notebook:** [arti402_Lab10_2240005619.ipynb](arti402_Lab10_2240005619.ipynb)

To rerun Lab 10, place the lab's `arti402_figures.py` file in the same folder as the notebook.

## Lab 11 – Generative Models: VAEs and GANs

This lab covers:
- Variational Autoencoders (VAEs)
- The reparameterization trick
- KL divergence and reconstruction loss
- Gradient verification
- Comparison between plain autoencoders and VAEs
- Posterior collapse and beta regularization
- Latent space interpolation
- Generative Adversarial Networks (GANs)

The results demonstrate that VAEs generate more realistic digits than plain autoencoders, achieving a judge confidence of 67.6% compared to 49.5%. The lab also demonstrates posterior collapse and successful adversarial training.

**Notebook:** [arti402_Lab11_2240005619.ipynb](arti402_Lab11_2240005619.ipynb)

**Note:** The `arti402_figures.py` file is required to rerun the notebook.

## Tools Used

- Python
- NumPy
- Matplotlib
- TensorFlow
- Keras
- Jupyter Notebook
