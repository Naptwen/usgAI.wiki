Welcome to the OpenNeural wiki!
The algorithm strucutre is on my homepage\
https://sites.google.com/view/gesope/projects/a-i/neural-network-algorithm-explanation?authuser=0
***
## v 1.5.0
I teseted DDQN and DQN for ping pong game by using this neural network\
So, I think v 1.5.0 version is stablized version untill now
- v1.5.0 is run as cpu by numpy 
- v1.5.0 doesn't provide parallel and gpgpu
> future work will inlcude OpenCL, CUDA, multicore and network paralle in matrix calculation
- Activation options : 
> - "softmax" : softmax between 0 to 1
> - "sotftmax_normal" : softmax between -1 to 1
> - "max_min limit": between -1 to 1
> - "normal" : normlization 
> - "znormal" : znormlization 
> - "sigomid" : sigmoid function 
> - "tanh(x)" : arc tangent function
> - "ReLU" : max(0, x)
> - "leakReLU" : max(0.3 * x, x) not 0.1
> - "parametricReLU" : max(-0.3 * x, x) not 0.1
> - "ReLU:1.0" : (limit max as 1)
> - "leakReLU:1.0" : (limit max as 1)
> - "parametricReLU:1.0" : (limit max as 1)
- Loss function options : 
> - MPE : Mean percentage error
> - MSE : Mean square error
> - RMSE : Root mean square error
> - CROSS : cross entropy
> - BINARY_CROSS : binary cross entropy 0 or 1
> - RELATIVE_ENTROPY : relative cross entropy
> - DIRECT : directly input error 
- Weight initialization : 
> - Xavier : v 1.5.0 version only provide sqaure xavier initialization
- Optimization options : 
> - adamRMSP : if adam_rmsp is true, it is working with class variable depened on step
> - dropout_rate : the percentage dropout for hidden layer (not input and output layer)
- Other options : 
> - csv save : save W_layer and B_layer
> - csv load : load W_layer and B_layer ! should be the same shape
> - Error_optimaization : it is not working in v1.5.0 version
> - Syms auto interpreting user activation function : sym_simplify_eq() is required but don't use it, it makes slow down too much
## below v 1.5.0
Don't use it, new release version is better