# V1.1.5 --alpha
* Add setting function for console print out the short form
* FIX algorithm for PPO (now you must use a surrogate algorithm for it) and SAC (double Q critic minimum selection is fixed)
* Inner base the extra reward which bases on a metric sharp reward system (it will be removed) 
* Socket TCP/IP multicast network is removed
* CNN is working for multiple channels; the same number of CNN is required for the number of channels.
* CNN kernel is 3x3 with 1 stride, padding size also 1 with 0, and pooling size is 2x2 with 2 strides.
* Working in fix some bugs, Linux network socket, and fixing algorithms.
* Example creates based on 3 x 6 [1] channel grid world with SAC
* Example in folder is based on 3 x 6 x 2 [2] channel grid world with PPO
___
![image](https://user-images.githubusercontent.com/47798805/186578529-fafe98be-6a68-474c-8252-c295c7899e7e.png)

![image](https://user-images.githubusercontent.com/47798805/186536719-1cc20359-ffbc-4397-9fda-66589f04efaf.png)

___
# Functions
* ```--license```: this shows the license
* ```--run``` : run the file or run the example
* ```--client``` : _this is not working for v1.x.x alpha_
* ```--server``` : _this is not working for v1.x.x alpha_
* ```--create [type]``` : this creates the neural network, RL model, and environment rule
* ```--check [type]``` : this displays the created file for the neural network, RL model, and environment file
* ```--how2use``` : this shows how to use this program
* ```--setting``` : create and set the setting file for usg_AI program
## type
* ```NET(n)``` : this indicates the neural network
* ```MODEL(m)``` : this indicates the model algorithm for Reinforcement learning
* ```CNN(c)``` : this indicates the CNN layer
* ```RUL(r)``` : this indicates the environment rule
* ```TEST(t)```: this is used to create the example files for Rule base CNN + SAC 5x5x5 space
___
## etc
It is difficult to set all rewards for the machine learning rules.\
So I made some functions for undetermined rewards.\
* ```NONE```: this follows only the rule base reward policy.
* ```"SHARP"```: this is an extra reward function it measures the metric for each reward and then calculates the extra reward\
In other words, the closer to a positive reward it loses the small the reward point, and the closer to a negative reward lose the bigger the reward.
* ```"TEMPER"```: this is an extra reward function it compares the previous state and the current state and then calculates
the extra reward\
In other words, if it shows a big step it gains a reward but if it shows a small step or don't change the state it does not gain a reward.
___
* How to change the example_model.json file for ```--example R```\
(you can easily edit the example_model.json file for various tests for --example R)
* **DQN model**\
```"Model":{"model_name":["DQN"]``` Change the model name from SAC to DQN it works as DQN\
```"Neural":{"active_layer":[...,"X"]``` Since it is DQN change the last from SOFTMAX to X\
```"loss_function":["MSE2"]``` Since it is DQN change the loss(cost) function from KLD to MSE2
* **PPO model**\
```"Model":{"model_name":["PPO"]``` Change the model name from SAC to PPO it work as PPO\
```"loss_function":["SURROGATE"]``` Since it is PPO change the loss(cost) function from KLD to SURROGATE

## Example using
1. ```--create t```: Creating model and environment file
2. ```--run ex```: run the example
3. If the episode ends, it gives ``example_result.txt```
### Direct editing data file
* The model file (JSON is not required, any format should be like below)
```c
[{
	"Model":{ // this indicates the structure of the RL model
		"model_name":[(str)], // this is RL model type
		"discount_rate":[(float)], // this is discount rate for RL learning
		"update_rate":[(float)], // this is target update rate for soft update algorithm
		"replay_size":[(int)], // this is replay buffer size
		"minibatch_size":[(int)], // this is mini batch buffer size
		"value_update_frequency":[(int)], // this is agent neural network update frequency
		"target_update_frequency":[(int)] // this is old agent neural network update frequency
	}
},{
	"Neural":{ // this indicates the neural network of agent for the model can be multiple
		"w_layer":[comma separated array(float)], // this is the weight layer 
		"b_layer":[comma separated array(float)], // this is the bias layer
		"z_layer":[comma separated array(float)], // this is linear vector layer
		"x_layer":[comma separated array(float)], // this is variable layer for activation function
		"a_layer":[comma separated array(float)], // this is the activation function result layer
		"vtw_layer":[comma separated array(float)], // this is used for the weight in the Adam and Nadam velocity layer
		"mtw_layer":[comma separated array(float)], // this is used for the weight in the Adam and Nadam momentum layer
		"vtb_layer":[comma separated array(float)], // this is used for the bias in the Adam and Nadam velocity layer
		"mtb_layer":[comma separated array(float)], // this is used for the bias in the Adam and Nadam momentum layer
		"gE_layer":[comma separated array(float)], // this is using for the gradient descent layer 
		"layer_shape":[comma separated array(int)], // this is the layer shape for each layer (first is input and last is output)
		"normal_layer":[comma separated array(str)], // this is the normalization function for batch layer
		"active_layer":[comma separated array(str)], // this is the activation function layer
		"learning_rate":[(float)], // this is learning rate
		"gradient_cliiping":[(float)], // this is gradient norm clipping 0 is recommended
		"drop_out_rate":[(float)], // this is dropout rate (v1.0.0) is not working
		"learning_optimization":[(str)], // this is learning optimization function 
		"optimization_reset":[(int)], // this is reset frequency for the optimization per learning
		"loss_function":[(str)] // this is loss(cost) function
	},
        "CNN":{ // this is a convolutional layer for the above neural network can be multiple 
		"input":[(float),(float)], // v1.x.x version not consider the channel, the first is height of data and the second is width
		"order_0":[(str)], //the first layer
		"order_1":[(str)], //the second layer
		"order_2":[(str)], //the third layer
		"out_size":[(int)] //the flattened full layer size (Although you edit it, the program automatically calculates the output size by itself)
	}
}
}]
```
_(I don't recommend writing the directly neural net file, please use my editor)_
* environment rule base file
For generalizing the reinforcement of machine learning in different environments, 
I made the rule that follows below
```CPP
{
   ///the sequence matter! the order of episodes is following the order of writing.
    "episode_xxxx":[{ // this episode should be in front of the header, the first episode 7 words are important others are just for using distinguish.
        "state_setting" : { // the state_setting means the observed episode's environment state. The size of the array must as the same as the input layer size of the neural network.
            "ini":[comma seperated array(float)]
        },
        "reward_setting": { // the reward setting is the setting for when a machine reach some specific state and gets a reward
            "state":[comma separated array(float)]] // the state is specific state for when gets reward. The size of the array must as the same as the input layer size of the neural network.
          ... <-- you can set multiple rewards.
        }
    } ],
  "episode_yyyy":[{... same structure but you can give a specific rule for it} ],
    "root":[{ // the root is the basic rule for all episodes should follow, but if the setting were already written in each episode setting, the episode follows its own rule. In other words, if the episode has some empty setting, it follows the root setting.
        "state_setting" : { // this is the as same as above
            "lbd":[comma separated array(float)], // this is the lower bound for the state, the state of the machine can't be less or equal to the lower bound. If some elements of its state array, that elements of the state array which is outside of boundedness reset to the previous status. As same as the explanation of the root, you can give different boundaries by writing in an episode state setting.
            "ubd":[comma separated array(float)], // this is the upper bound for the state, the state of the machine can't be greater or equal to the upper bound. If some elements of its state array, that elements of the state array which is outside of boundedness reset to the previous status. As same as the explanation of the root, you can give different boundaries by writing in an episode state setting.
            "ini":[comma separated array(float)], // this is the initial state for each episode, if you set this in the root and didn't write in the episode, every time after termination of the episode it's state is initialized the same state. If you want to give a different initial state, set it in the episode you want to have a different initial state.
        "ter":[comma separated array(float)] // this is the termination condition for the state when the episode is terminated but if not, it runs until the maximum iteration. it is not necessary and you can also set it separately in each episode.
        },
        "action_setting": { // this is the action that can be played by a machine, the number of actions must be as same as the output layer size.
            "keyword1":[comma separated array(float)], <-- the keywords are just for distinction, the most important part is the array, the array should be the same size as the state that is given (input layer size). The action array change the state such as the [1,0,0,0] is change state [1,1,0,0] to [2,1,0,0].
            "keyword2":[comma separated array(float)],
            "keyword3":[comma separated array(float)],
             ....
        },
        "reward_setting": { // this is reward setting as same as above. If one of any reward settings in the episode is empty, it follows the root reward setting.
            "Termination":[(bool)], // this is a termination condition when the machine gets a reward, if it is not set, basic is false.
            "reward":[(float)], // this is the reward number for reward setting.
            "reward_fn":[(str)] // this is the reward function for reward policy
        }
    }]
}
```