Welcome to the OpenNeural wiki!
The algorithm structure is on my homepage\
https://sites.google.com/view/gesope/projects/a-i/neural-network-algorithm-explanation?authuser=0
# How to install
1. install git
2. in command(terminal) pip install git+https://github.com/Naptwen/usgAI.git
# openRL
>```openRL```
> this is a class for declaring the reinforcement 
>
>```RL_SETTING```
> this is a function that set the reinforcement learning environment and learning 
>
>```CREATE_Q```
> this function adds a neural network for class, always the first class be the agent
>
>```E_Q_DECAY_SETTING```
> this is an epsilon-greedy setting function
>
>```RL_RUN```
> this is the actual function that makes agent learning 
>
>```RL_SAVE```
> this saves the setting and neural networks of reinforcement in save folder in same directory
>
>```RL_LOAD```
> this loads the setting save file in save folder in same directory


_________
# openNeural
## Private function
> ```__cpu_run ``` 
> > running forward by cpu return deepcopy of forward result

> ``` __cpu_back ``` 
> > running backpropagation by cpu. Update weight and bias layer

> ## Public function
> ```run(input_val, drop_rate)```
> > forward for the neural network then return the output value from the last layer
> * _input_val (np.ndarray)_ - input values for input layer
> * _dropout_rate (float)_ - between 0 and 1, the drop out rate for hidden layer (not first anda last)

> ``` opt_reset()``` 
> > if you set learn_optima in ```learning_set```, this function initialize the optimization

> ``` gradient_clipping_value(grad_list, max_threshold, min_threshold)```
> > not working for v1.7

> ``` gradient_clipping_norm(grad_list, threshold)```
> > restrict the limit of gradient descent, if you set the gradient_clipping_norm > 0 then it is applied automatically in backpropagation function.
> * _grad_list (np.ndarray) - the list of gradient
> * _threshold (float)_ - the threshold for gradient limit restriction

> ```learning_set(gradient_clipping_norm, learning_rate, dropout_rate, loss_fun, learn_optima, processor)```
> > this is setting the backpropagation options
> * _gradient_clipping_norm (float)_ - set the gradient clipping threshold
> * _learnig_rate (float)_ - learning rate 
> * _dropout_rate (float)_ - drop out rate >= 0
> * _loss_func (function)_ - see the loss function option
> * _learn_optima (str)_ - 'NONE', 'ADAM', 'NADAM'
> * _processor (str)_ - 'cpu' (it is not working v1.7: only CPU is working)

> ``` learn_start(out_val, target_val, diret_gradeint=None)```
> > this is starting the learning for the weight layer
> * _out_val (np.ndarray)_ - the output value from the neural network or the loss function x variable
> * _target_val (np.ndarray)_ - the target value for neural network or the loss function y variable
> * _direct_gradient (np.ndarray)_ - it is some NumPy array, and if put this value directly you set the gradient error for the last layer. default is None

> ```generate_weight()```
> > this created the weight layer, bias, and other layers related to the weight layer a bias\
> you must run this function after the finish to create layer

> ``` xavier_initialization()```
> > Xavier initialization for weight layer

> ``` he_initialization()```
> > he initialization for weight layer


> ``` show_layer()```
> > show layer information

> ``` add_layer(number, active_fn=ReLU, normal=linear_x)```
> > _add layer(create layer)_ - for the current neural network
> * _number(float)_ - the number of nodes
> * _active_fn(function)_ - the activation function type
> * _normal(function)_ - normalization type for right before the activation function

> ```get_shape()```
> > get the shape of layer form

> ```get_layer()```
> > get the weight and bias layer

> ```get_update_layer()```
> > get the weight and bias update record layer

> ``` set_w_layer(layer)```
> > set weight layer by input np.ndarray
> * _layer(np.ndarray)_ - the replace layer for the weight layer (deep copy)

> ``` set_b_layer(layer)```
> > set bias layer by input np.ndarray
> * _layer(np.ndarray)_ - the replace layer for the bias layer (deep copy)

> ```numpy_save(file_name)```
> > save the layers in this neural network as npy

> ```numpy_load(file_name)```
> > save the layers in this neural network as npy

> ```layer_copy(__W_layer, __B_layer)```
> > set weight and bias layer both by input arrays
> * ___W_layer(np.ndarray)_ - the replace layer for the weight
> * ___B_layer(np.ndarray)_ - the replace layer for the bias

> ## OPTIONS
> All active and normal functions can be treated as pointer functions for the neural network add_layer function
> - Activation options : 
> > if (gradient = True)  then return gradient of activation function
> > - linear_x : input x output x gradient 1
> > - logp1_x : input x output log(x+1) gradient 1/(x+1)
> > - arctan : arc tangent function
> > - sigomid : sigmoid function 
> > - ReLU : max(0, x)
> > - parametricReLU : max(a * x, x) (a is base on user)
> > - leakReLU : max(0.03 * x, x) not 0.1
> - Batch normal options :
> > if (gradient = True)  then return gradient of normalization
> > - znormal : znormlization 
> > - min_max_normal: min max normalization
> > - bitsoftmax : softmax 0 or 1
> > - softmax : softmax between 0 to 1 by log(x+1)
> - Loss function options 
> > give two values(in turple form) gradient, error: 
> > - SIMPLE : y-x, return x
> > - MPE : Mean percentage error
> > - MSE : Mean square error
> > - MSE2 : Mean square error but 2 instead of N
> > - RMSE : Root mean square error
> > - HUBER : Huber error
> > - PSEUDO_HUBER : Smooth style Huber error
> > - CROSS_ENTROPY : cross entropy
> > - BINARY_CROSS : binary cross entropy 0 or 1
> > - RELATIVE_ENTROPY : relative cross-entropy
> - Weight initialization : 
> > - xavier_initialization : Xavier uniform normal initialization
> > - he_initialization : he uniform normal initialization
> - Optimization options : 
> > - ADAM : Adam optimization
> > - NADAM : Nesterov Adam optimization
> > - dropout_rate : the percentage dropout for hidden layer (not input and output layer)
> - Other options : 
> > - user function : make your own activation function then using function pointer in to add_layer function

> # ETC function:
> > - shannon_entropy : calculate Shannon entropy x must be between 0 to 1
> > - drop_Out : input list and randomly make 0 by drop_per variable
> > - JSD: Jensen-Shannon Divergence
> > - KLD: Kullback-Leibler Divergence

## v 1.7.1
Complete the RL learning for catching ball
!(https://drive.google.com/file/d/1ruCUVY1hRU8WhJ02nx3SsLtwhBVMkm0D/view?usp=sharing)

## v 1.7.0
This version change some of the function as the function pointer version
and the return value will return the output and save it in self. output
## v 1.6.0
This version includes new feature normalization for each batch option and merge run function
- I tested cpu thread and gpgpu (opencl and cuda) but it is slower than cpu version ( cpu avg : 0.004, gpu avg : 0.1, cpu parallel : 0.04)
- I think the copy of python numpy array to gpu memory takes more time
- I think I lost some point for parallel pipeline for using threading.thread
## below v 1.5.0
Don't use it, the new release version is better
***
