This page provides technical details on how the algorithm should be used.

# Model fit function
The function to call to fit a model is
```{phyton}
ClpmFit(epochs, 
            n_changepoints, 
            model_type = 'distance',
            penalty = 10.,
            lr_Z = 1e-3, 
            lr_beta = 1e-7, 
            device = 'cpu')
```

# Input

### Edgelist

The package takes in input an **edgelist** where the generic row is (t, i, j):

* t is the timestamp at which the instantaneous interaction takes place

* i is one of the nodes involved in the interaction

* j is the other node involved in the interaction


### Changepoints

The package also takes in input a **vector of changepoints**. This vector can be chosen in an _arbitrary_ way and it defines those moments in time where the trajectories of the nodes can change.

* The changepoints should be already _sorted in increasing order_.

* It is fundamental that the first changepoint is smaller than the smallest timestamp, and that the last changepoint is larger than the largest timestamp.

* The first and last changepoints define the time-interval under consideration in the analysis, so they should be chosen keeping this in mind.

* The algorithm can currently work only with **equally spaced changepoints**.

* The number of changepoints, however, is user-defined. A higher number of changepoints will give more flexibility to the trajectory of the nodes, but it will also increase computing times.

### Initialization

The latent positions and intercept term _must be initialized_ and passed to the algorithm.


### Other comments on format

Here are some important things to note and to ensure before running the model estimation procedure:

* CLPM can currently only fit **undirected networks**: this means that there is no difference between an interaction between i and j and an interaction between j and i. Thus, the user should ensure that there are no repetitions in the edgelist (e.g. two nodes interacting more than once in the same instant).

* The time t can be any non-negative value.

* The edgelist should not include any inactive nodes. The nodes' labels are assumed to be set to the smallest integers possible. 

* The data should be provided in Python format, i.e. _indexing starts from zero_.


# Output

The algorithm returns

* The _optimal value_ for the **intercept parameter**, beta. 

* An array Z, indicating the **optimal positioning** of all nodes at each of the changepoints, in a two-dimensional space. In between any two changepoints, the nodes move along a straight line and with a constant velocity.

If the **projection model** is fitted, the nodes are constrained in the first quadrant at all times, and the scalar product between the respective positions is used to determine the rates of interactions. Nodes that are aligned in the same direction tend to interact more often, whereas nodes that point in perpendicular directions do not interact. Also, nodes located far from the origin of the space will tend to have more interactions.

If the **distance model** is fitted, the latent positions of nodes are unconstrained, within the real plane. For the distance model, nodes that are close to each other tend to interact more often than nodes that are located far apart.

