Welcome to the OpenNeural wiki!
The algorithm strucutre is on my homepage\
https://sites.google.com/view/gesope/projects/a-i/neural-network-algorithm-explanation?authuser=0
***
- ETC function:
> - shannon_entropy : calculate channon entropy x must be between 0 to 1
> - drop_Out : input list and randomly make 0 by drop_per variable
> - JSD : Jensen-Shannon Divergence
> - KLD : Kullback-Leibler Divergence
All active and normal functions can be treated as pointer function for the neural network add_layer function
- Activation options : 
> if (gradient = True)  then return gradient of activation function
> - linear_x : input x output x gradient 1
> - logp1_x : input x output log(x+1) gradient 1/(x+1)
> - arctan : arc tangent function
> - sigomid : sigmoid function 
> - ReLU : max(0, x)
> - parametricReLU : max(a * x, x) (a is base on user)
> - leakReLU : max(0.03 * x, x) not 0.1
- Batch normal options :
> if (gradient = True)  then return gradient of normalization
> - znormal : znormlization 
> - min_max_normal: min max normlization
> - bitsoftmax : softmax 0 or 1
> - softmax : softmax between 0 to 1 by log(x+1)
- Loss function options 
> give two values(in turple form) gradient, error: 
> - SIMPLE : y-x, return x
> - MPE : Mean percentage error
> - MSE : Mean square error
> - MSE2 : Mean square error but 2 instead of N
> - RMSE : Root mean square error
> - HUBER : Huber error
> - PSEUDO_HUBER : Smooth style Huber error
> - CROSS_ENTROPY : cross entropy
> - BINARY_CROSS : binary cross entropy 0 or 1
> - RELATIVE_ENTROPY : relative cross entropy
- Weight initialization : 
> - xavier_initialization : xavier uniformal normal initialization
> - he_initialization : he uniformal normal initialization
- Optimization options : 
> - ADAM : Adam optimization
> - NADAM : Nesterov Adam optimization
> - dropout_rate : the percentage dropout for hidden layer (not input and output layer)
- Other options : 
> - numpy_save : save W_layer and B_layer
> - numpy_load : load W_layer and B_layer ! should be the same shape
> - user function : make your own activation function then using function pointer in to add_layer function
## v 1.7.0
This version change some of function as function pointer version
and the return value will return the output and save it in self.output
## v 1.6.0
This version include new feature normalization for each batch options and merge run function
- I tested cpu thread and gpgpu (opencl and cuda) but it is slower than cpu version ( cpu avg : 0.004, gpu avg : 0.1, cpu parallel : 0.04)
- I think the copy of python numpy array to gpu memory takes more time
- I think I lost some point for parallel pipeline for using threading.thread
## below v 1.5.0
Don't use it, new release version is better