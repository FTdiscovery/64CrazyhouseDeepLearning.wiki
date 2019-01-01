As of Jan 1, 2019, 11:33:00 AM (GMT +8), I am training a 10x128 residual policy network. 

A Poisson negative log likelihood function is used to train the final softmax layer, as this loss function is useful for the classification of 'classes', which, in the context of this project, denotes different moves. In addition, a Poisson distribution is especially useful to predict the number of times an event occurs in an interval of time or space.

An Adam Optimizer is used for the training of this network. It is an efficient alternative to the basic stochastic gradient descent algorithm that adapts its learning rate and improves upon the principles of both AdaGrad and RMSPProp. The default learning rate (and the one I use) is set as 1e-3.



