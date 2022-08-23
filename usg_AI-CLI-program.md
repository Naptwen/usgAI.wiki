# V1.0.5 --alpha
* Inner base the extra reward which base on metric sharp reward system (it will be remove) 
* Socket TCP/IP multicast network is not working
* CNN is not working for multiple channels now (only one channel is allowed)
* CNN kernel is 3x3 with 1 stride, padding size also 1 with 0, and pooling size is 2x2 with 2 strides.
* model and environment setting file not necessary
 to be JSON; it is just for showing how to write the structure for data
* Working in fix some bugs, Linux network socket and fix algorithms..
___
![screen v1 0 5](https://user-images.githubusercontent.com/47798805/186267476-8c950908-5945-46db-9cad-b9aecb8950b0.PNG)
___
# Functions
* ```--license```: this shows the license
* ```--example``` : this shows the created example 
* ```--client``` : _this is not working for v1.x.x alpha_
* ```--server``` : _this is not working for v1.x.x alpha_
* ```--create [type]``` : this creates the neural network, RL model and environment rule
* ```--check [type]``` : this displays the created file for neural network, RL model and environment file
* ```--how2use``` : this shows how to use this program
## Options
### mode
This is for example option
* ``RUL(r)``: this shows the machine learning base on the example_enviro.json and example_model.json file
### func
* ```ENV(e)``` : _this is not working for v1.x.x alpha_
* ```RWD(r)``` : _this is not working for v1.x.x alpha_
### type
* ```NET(n)``` : this indicates the neural network
* ```SAC(s)``` : this indicates the SAC RL model (incompleted)
* ```DQN(d)``` : this indicates the DQN RL model (random shuffle with greedy epsilon)
* ```CNN(c)``` : this indicates the CNN layer for Neural Networks
* ```PPO(p)``` : this indicates the PPO RL model
* ```RUL(r)``` : this indicates the environment rule
* ```TEST(t)```: this is used to create the example files for Rule base CNN + SAC 5x5x5 space
___
# Neueral network option list
![screen2 v1 0 5](https://user-images.githubusercontent.com/47798805/186269170-0972abf2-c912-49c8-82a5-3cf0db270404.PNG)
![screen3 v1 0 5](https://user-images.githubusercontent.com/47798805/186268573-700ddedf-c6da-4d5b-a961-8da0130d9fec.PNG)
___
# Convolutional network layer option list
![screen4 v1 0 5](https://user-images.githubusercontent.com/47798805/186268860-e283ae6d-16d1-4ed0-a72c-c402ad78cea1.PNG)

___
* How to change the example_model.json file for ```--example R```\
(you can easily edit the example_model.json file for various test for --example R)
* **DQN model**\
```"Model":{"model_name":["DQN"]``` Change the model name from SAC to DQN it work as DQN\
```"Neural":{"active_layer":[...,"X"]``` Since it is DQN change the last from SOFTMAX to X\
```"loss_function":["MSE2"]``` Since it is DQN change the loss(cost) function from KLD to MSE2
* **PPO model**\
you can use the same model but change the ```"model_name":["PPO"]```

## Order of creating and run
1. ```--create n```: Creating neural network 3 different files. \
ex) A.json, B.json, C.json.\
*** For SAC, B and C are should be the same file so after creating B.json copy it as C.\
2. ```--create s```: Creating the SAC RL model with the above created 3 different neural networks \
ex) D.json, it includes all neural network data and also the model data.\
3. ```--create r```: Creating the root rule.\
ex) R.json, it is the file that has the root rule for the environment file.\
4. ```--run [model file] [rule file] [max iteration]```\
ex) ```--run D.json R.json 10000``` max iteration indicates the maximum of each episode.\
5. If the machine learning is finished write the save file name\
You can also directly edit the model file and environment rule file
### Direct editing data file
* the model file (json is not required, any format should be like below)
```c
[{
	"Model":{
		"model_name":[(str)], // this is RL model type
		"discount_rate":[(float)], // this is discount rate for RL learning
		"update_rate":[(float)], // this is target update rate for soft update algorithm
		"replay_size":[(int)], // this is replay buffer size
		"minibatch_size":[(int)], // this is mini batch buffer size
		"value_update_frequency":[(int)], // this is agent neural network update frequency
		"target_update_frequency":[(int)] // this is old agent neural network update frequency
	}
},{
	"Neural":{
		"w_layer":[comma seperated array(float)], // this is the weight layer 
		"b_layer":[comma seperated array(float)], // this is the bias layer
		"z_layer":[comma seperated array(float)], // this is linear vector layer
		"x_layer":[comma seperated array(float)], // this is variable layer for activation function
		"a_layer":[comma seperated array(float)], // this is the activation function result layer
		"vtw_layer":[comma seperated array(float)], // this is used for the weight in the Adam and Nadam velocity layer
		"mtw_layer":[comma seperated array(float)], // this is used for the weight in the Adam and Nadam momentum layer
		"vtb_layer":[comma seperated array(float)], // this is used for the bias in the Adam and Nadam velocity layer
		"mtb_layer":[comma seperated array(float)], // this is used for the bias in the Adam and Nadam momentum layer
		"gE_layer":[comma seperated array(float)], // this is using for the gradient descent layer 
		"layer_shape":[comma seperated array(int)], // this is the layer shape for each layer (first is input and last is output)
		"normal_layer":[comma seperated array(str)], // this is the normalization function for batch layer
		"active_layer":[comma seperated array(str)], // this is the activation function layer
		"learning_rate":[(float)], // this is learning rate
		"gradient_cliiping":[(float)], // this is gradient norm clipping 0 is recommended
		"drop_out_rate":[(float)], // this is dropout rate (v1.0.0) is not working
		"learning_optimization":[(str)], // this is learning optimization function 
		"optimization_reset":[(int)], // this is reset frequency for the optimization per learning
		"loss_function":[(str)] // this is loss(cost) function
	}
}
}]
```
_(I don't recommend writing the directly neural net file, please using my editor)_
* environment rule base file
For generalizing the reinforcement of machine learning in different environments, 
I made the rule that follows below
```cpp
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
  "episode_yyyy":[{... same structure but you can give specific rule for it} ],
    "root":[{ // the root is the basic rule for all episodes should follow, but if the setting were already written in each episode setting, the episode follows its own rule. In other words, if the episode has some empty setting, it follows the root setting.
        "state_setting" : { // this is the as same as above
            "lbd":[comma separated array(float)], // this is the lower bound for the state, the state of the machine can't be less or equal to the lower bound. If some elements of its state array, that elements of the state array which is outside of boundedness reset to the previous status. As same as the explanation of the root, you can give different boundaries by writing in an episode state setting.
            "ubd":[comma separated array(float)], // this is the upper bound for the state, the state of the machine can't be greater or equal to the upper bound. If some elements of its state array, that elements of the state array which is outside of boundedness reset to the previous status. As same as the explanation of the root, you can give different boundaries by writing in an episode state setting.
            "ini":[comma separated array(float)], // this is the initial state for each episode, if you set this in the root and didn't write in the episode, every time after termination of the episode its state is initialized the same state. If you want to give a different initial state, set it in the episode you want to have a different initial state.
        "ter":[comma separated array(float)] // this is the termination condition for the state when the episode is terminated but if not, it runs until the maximum iteration. it is not necessary and you can also set it separately in each episode.
        },
        "action_setting" : { // this is the action that can be played by a machine, the number of actions must be as same as the output layer size.
            "keyword1":[comma separated array(float)], <-- the keywords are just for distinction, the most important part is the array, the array should be the same size as the state that is given (input layer size). The action array change the state such as the [1,0,0,0] is change state [1,1,0,0] to [2,1,0,0].
            "keyword2":[comma separated array(float)],
            "keyword3":[comma separated array(float)],
             ....
        },
        "reward_setting": { // this is reward setting as same as above. If one of any reward settings in the episode is empty, it follows the root reward setting.
            "Termination":[(bool)], // this is a termination condition when the machine gets a reward, if it is not set, basic is false.
            "reward":[(float)] // this is the reward number for reward setting.
        }
    }]
}
```
### Setting writing tips
For example, we want to make a 5x5 grid world that finds the shortest path from [0,0] to [4,4].\
Instead gives the all information of the 5x5 grid world, we want to give specific information to the machine\
as its position and object position. \
So the input layer size is [4] and so each state in environments, actions, and rewards are size [4].\
Such as [player position x, player position y, object position x, object position y]\

1. State setting\
However, the world is a 5x5 grid and so creating boundaries for it.\
Let's assume the gird world looks like \
[0,0,0,0,0]\
[0,0,0,0,0]\
[0,0,0,0,0]\
[0,0,0,0,0]\
[0,0,0,0,0]\
Then in the computer display position the left up corner is 0,0 position and right down corner is 5,5
lower bound [-1,-1,-1,-1] means \
    [-1,-1,-1,-1,-1]\
[-1][0,0,0,0,0]\
[-1][0,0,0,0,0]\
[-1][0,0,0,0,0]\
[-1][0,0,0,0,0]\
[-1][0,0,0,0,0]\
In state_setting "lbd" : [-1,-1,-1,-1]\_
Upper bound [5,5,5,5,5] means\
    [-1,-1,-1,-1,-1]\
[-1][0,0,0,0,0][5]\
[-1][0,0,0,0,0][5]\
[-1][0,0,0,0,0][5]\
[-1][0,0,0,0,0][5]\
[-1][0,0,0,0,0][5]\
    [5,5,5,5,5]\
In state_setting "ubd" : [5,5,5,5]\_
Then we can choose the initial position \
We want to find from [0,0] to [5,5].\
So the initial position is [0,0,4,4] the first two values indicate the player position and last two values means the goal(object)\
    [-1,-1,-1,-1,-1]\
[-1][P,0,0,0,0][5]\
[-1][0,0,0,0,0][5]\
[-1][0,0,0,0,0][5]\
[-1][0,0,0,0,0][5]\
[-1][0,0,0,0,G][5]\
    [5,5,5,5,5]\
In state_setting "ini" : [-1,-1,-1,-1]

2. Action setting\
We only want to make the player move not the goal(object) moving.\
And there are 5 different actions, up, down, left, right, and stop.\
We know the state array is **[player position x, player position y, object position x, object position y]**
So the actions are in actions_setting\
"up"      : [0,1,0,0],
"down"    : [0,-1,0,0],
"left"    : [-1,0,0,0],
"right"   : [0,1,0,0],
"stop"    : [0,0,0,0]

3. Reward setting\
We want to give a reward when it reaches a goal which means the position of the player and the goal are the same \
In addition, we want to give a reward point of 1 and terminate the current episode when it reaches the goal.\
So the reward setting is\
"termination" : [true]\
"reward" : [1]\
"state" : [4,4,4,4]

Thus the final format rule is
```json
{
 "root":[{
        "state_setting" : {
            "lbd":[-1,-1,-1,-1],
            "ubd":[5,5,5,5],
            "ini":[0,0,4,4]
        },
        "action_setting" : {
            "up":[0,1,0,0],
            "down":[0,-1,0,0],
            "left":[-1,0,0,0],
            "right":[1,0,0,0],
            "stop":[0,0,0,0]
        },
        "reward_setting": {
            "termination":[true],
            "reward":[1]
            "state" : [4,4,4,4]
        }
    }]
}
```
4. Episode setting\
After it reaches the goal we want to change its initial position and give the different goal\
So we want to set each episode in a different state setting but reward and boundaries are the same\
If you want, you can set the different activities or different reward values.
However, rule 1 is **"Keep the same state size"**
```JSON
{
 "episode_1":[{ 
        "state_setting" : {
            "ini":[0,0,4,4]
        },
        "reward_setting": {
            "state":[4,4,4,4]
        }
    } ],
 "episode_2":[{ 
        "state_setting" : {
            "ini":[0,0,3,2]
        },
        "reward_setting": {
            "state":[3,2,3,2]
        }
    } ],
 "root":[{
        "state_setting" : {
            "lbd":[-1,-1,-1,-1],
            "ubd":[5,5,5,5],
            "ini":[0,0,4,4]
        },
        "action_setting" : {
            "up":[0,1,0,0],
            "down":[0,-1,0,0],
            "left":[-1,0,0,0],
            "right":[1,0,0,0],
            "stop":[0,0,0,0]
        },
        "reward_setting": {
            "termination":[true],
            "reward":[1]
        }
    }]
}
```