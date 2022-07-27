Welcome to the OpenNeural wiki!
The algorithm strucutre is on my homepage\
https://sites.google.com/view/gesope/projects/a-i/neural-network-algorithm-explanation?authuser=0
***
- Activation options : 
> - "softmax" : softmax between 0 to 1
> - "sotftmax_normal" : softmax between -1 to 1
> - "max_min limit": between -1 to 1
> - "sigomid" : sigmoid function 
> - "tanh(x)" : arc tangent function
> - "ReLU" : max(0, x)
> - "leakReLU" : max(0.3 * x, x) not 0.1
> - "parametricReLU" : max(-0.3 * x, x) not 0.1
> - "ReLU:1.0" : (limit max as 1)
> - "leakReLU:1.0" : (limit max as 1)
> - "parametricReLU:1.0" : (limit max as 1)
- Batch normal options : 
> - "normal" : normlization 
> - "znormal" : znormlization 
- Loss function options : 
> - MPE : Mean percentage error
> - MSE : Mean square error
> - RMSE : Root mean square error
> - CROSS : cross entropy
> - BINARY_CROSS : binary cross entropy 0 or 1
> - RELATIVE_ENTROPY : relative cross entropy
> - DIRECT : directly input error 
- Weight initialization : 
> - xavier_initialization : xavier uniformal normal initialization
> - he_initialization : he uniformal normal initialization
- Optimization options : 
> - adamRMSP : if adam_rmsp is true, it is working with class variable depened on step
> - dropout_rate : the percentage dropout for hidden layer (not input and output layer)
- Other options : 
> - csv save : save W_layer and B_layer
> - csv load : load W_layer and B_layer ! should be the same shape
> - user function : make your own activation function then using function pointer in to add_layer function

## v 1.6.0
This version include new feature normalization for each batch options and merge run function
- I tested cpu thread and gpgpu (opencl and cuda) but it is slower than cpu version ( cpu avg : 0.004, gpu avg : 0.1, cpu parallel : 0.04)
- I think the copy of python numpy array to gpu memory takes more time
- I think I lost some point for parallel pipeline for using threading.thread
## below v 1.5.0
Don't use it, new release version is better