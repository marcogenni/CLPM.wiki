You can find below a very brief overview of the original statistical model that `CLPM` uses. A more detailed exposition of the technical aspects can be found in http://arxiv.org/abs/2103.17146

# Generative process for the interaction data

The __statistical model__ assumes that the nodes of the network move along trajectories in a 2-dimensional Euclidean latent space. The trajectories are _piece-wise linear_: this means that the nodes move along a straight line, but occasionally change direction and velocity. These change-points are simultaneous for all nodes and are equally spaced over time. A _penalization_ term is included so that nodes tend to minimize their movements over time: this makes the results more interpretable.

Conditionally on the positions and trajectories of the nodes in the latent space, the interaction data is created. There are two mechanisms that are considered:

* __Projection model__: the rate of interaction between two nodes is determined by the _dot product_ of their positions, at each time. A large dot product value gives frequent interactions. In this model, the latent positions are constrained to the first quadrant of the space.

* __Distance model__: the rate of interaction between two nodes is determined by the _Euclidean distance_ between their positions, at each time. A small distance gives frequent interactions, whereas nodes located far apart from each other will not interact as much.

# Inference

The `CLPM` algorithm infers the latent positions and trajectories of the nodes from the list of all interactions. The algorithm is completely written in Python and uses the library `pytorch` to perform _gradient descent_ on a _penalized negative log-likelihood function_.

