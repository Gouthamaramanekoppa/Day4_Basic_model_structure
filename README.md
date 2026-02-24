# Day4_Basic_model_structure
Built a simple neural network using Keras Sequential API. Studied dense layers, activation functions, and model architecture.


The focus was on building a simple neural network using the Keras Sequential API in TensorFlow. This marked the transition from basic tensor operations to constructing an actual deep learning model.

The Sequential API was used because it allows stacking layers one after another in a linear structure. A neural network typically consists of an input layer, one or more hidden layers, and an output layer.

Dense layers (fully connected layers) were introduced. In a dense layer, every neuron is connected to every neuron in the previous layer. Each connection has a weight, and the network learns by adjusting these weights during training.

Activation functions such as ReLU (Rectified Linear Unit) and Softmax were studied:

ReLU introduces non-linearity and helps the model learn complex patterns.

Softmax is used in the output layer for classification tasks, converting outputs into probability values.

The model.summary() function was used to analyze:

Number of layers

Output shape of each layer

Total trainable parameters

By the end of Day 4, there was a clear understanding of how neural networks are structured, how layers are connected, and how data flows through the model. This formed the foundation for compiling and training the model in the following days.
