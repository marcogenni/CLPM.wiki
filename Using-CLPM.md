This page provides technical details on how the algorithm should be used.

# Class CLPM

The object of class CLPM can be defined as follows:
```{python}
network = NetworkCLPM(edge_list, verbose=True, device='cpu')
model = ModelCLPM(network, n_change_points, model_type, penalty, verbose)
```
 - `edge_list` is the list of timestamped interactions.

 - `n_changepoints` number of points in time when the nodes' directions and speed are allowed to change.

 - `model_type` can be `'distance'` for the distance model, or `'projection'` for the projection model.

 - `penalty` a nonnegative value. Higher values will ensure that nodes tend to move as little as possible.
 
 - `verbose` whether to print messages to the console.

 - `device` can be set to `'cuda'`, if available.

# Model fit function

Then, the method that is called to fit a model is:
```{python}
model.fit(network, n_epochs, batch_size, lr_z=1e-3, lr_beta=1e-7, threshold = None)
```
 - `n_epochs` the number of iterations in the gradient ascent procedure.

 - `batch_size` the number of nodes to be used in the mini-batch procedure.

 - `lr_Z` and `lr_beta` are the learning rates for the positions parameters and for the intercept, respectively.

 - `threshold` stop the algorithm early if this threshold is hit.

The function automatically writes all the relevant __output__ in a folder named `'output_distance'` or `'output_projection'`, whichever is appropriate.

# Plotting function

The function that is called to create a video animation of the trajectories is:

```{python}
ClpmPlot(model_type = 'distance', period = 1, frames_btw = 5, ...)
```

 - `period` is the number of seconds corresponding to the time in-between any two consecutive change points. High values will make the video longer.

 - `frames_btw` is the number of frames in the video that are used in-between any two consecutive change points. High values will make the video animation smoother.

The other parameters are aesthetics and can be checked from the code itself.

The function reads the model output directly from the relevant folders.


# Some additional notes

## Edgelist

`CLPM` reads the edgelist from the working folder. The generic row of this csv file is (t, i, j):

* t is the timestamp at which the instantaneous interaction takes place

* i is one of the nodes involved in the interaction

* j is the other node involved in the interaction

Interactions are undirected and are assumed to be instantaneous.

* The time t of an interaction can be any non-negative value.

* The edgelist should not include any inactive nodes. The nodes' labels are assumed to be set to the smallest integers possible. 

* The data should be provided in Python format, i.e. _indexing starts from zero_.

## Change points

These are equally spaced points in time that correspond to the moments when all the nodes may change direction and speed. A higher number of changepoints will give more flexibility to the trajectory of the nodes, but it will also increase computing times.
