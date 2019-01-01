As of Jan 1, 2019, 18:50:00 PM (GMT +8), I plan to train a 10x128 residual value network. 

The final evaluation score is a value from -1 to 1, where -1 denotes a win for black, and 1 denotes a win for white. This score is eventually transformed into a probability score by the MCTS. A standard Mean Squared Error (MSE) Loss function will be used for the training of this network.

An Adam Optimizer will be used for the training of this network. It is an efficient alternative to the basic stochastic gradient descent algorithm that adapts its learning rate and improves upon the principles of both AdaGrad and RMSPProp. The default learning rate (and the one I use) is set as 1e-3.

The current training data consists of games on the Lichess Database where both players have an ELO rating of 2000 and higher. So far, games from 2018 January to 2018 October are used for training, and 2018 November will be used as a testing benchmark. More games will be downloaded and used in the near future.

The evaluation of the latest networks can be checked on the other pages. For each network, I will display a visualization of the kernels, a few self-play games, as well as a score of its accuracy on a testing dataset.

***

NOTE: Once a value network is successfully trained, we will experiment with creating a different network architecture.

The current **MCTSCrazyhouse.py** creates a search tree that takes three inputs as parameters -- a string for the policy network directory, another string for the value network directory, and the maximum depth of the search. While this is completely functional, the convolutions for the policy network may be completely different to the value network. However, for better results, the evaluation of moves and the probability of winning should be based on the same patterns on the board. Therefore, a new 10x128 residual network with both a policy and value head will be experimented upon in the near future.

 
