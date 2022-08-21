# functions
* --license : this shows the license
* --example : this shows the created example 
* --client : this is not working for v1.0.0 alpha
* --server : this is not working for v1.0.0 alpha
* --create [type] : this creates the neural network, RL model and environment rule
* --check [type] : this displays the created file for neural network, RL model and environment file
* -- how2use : this shows how to use this program
## options
### mode
This is for example option
* FUNC : this shows the machine learning base on the created function
* RWD : this shows the machine learning base on the example_enviro.json and example_model.json file
### func
* ENV : this is not working for v1.0.0 alpha
* RWD : this is not working for v1.0.0 alpha
### type
* NET : this indicates the neural network
* SAC : this indicates the SAC RL model
* DQN : this indicates the DQN RL model
* PPO : this indicates the PPO RL model
* RL : this indicates the environment rule
## Example
1. ```--create n``` : Creating neural network 3 different files. 
ex) A.json, B.json, C.json.
*** For SAC, B and C are should be the same file so after creating B.json copy it as C.
2. ```--create s``` : Creating the SAC RL model with the above created 3 different neural network
ex) D.json, it includes all neural network data and also the model data.
3. ```--create r``` : Creating the root rule.
ex) R.json, it is the file that has the root rule for the environment file.
4. ```--run [model file] [rule file] [max iteration]
ex) ```--run D.json R.json 10000``` max iteration indicates the maximum of each episode.
5. If the machine learning is finished writing the save file name
You can also directly edit the model file and environment rule file
### Direct editing data file
* the model file (json is not required, any format should be like below)
```json
[{
	"Model":{
		"model_name":[(str)], <--- this is RL model type
		"discount_rate":[(float)], <--- this is discount rate for RL learning
		"update_rate":[(float)], <--- this is target update rate for soft update algorithm
		"replay_size":[(int)], <--- this is replay buffer size
		"minibatch_size":[(int)], <--- this is mini batch buffer size
		"value_update_frequency":[(int)], <--- this is agent neural network update frequency
		"target_update_frequency":[(int)] <--- this is old agent neural network update frequency
	}
},{
	"Neural":{
		"w_layer":[comma seperated array(float)], <--- this is the weight layer 
		"b_layer":[comma seperated array(float)], <--- this is the bias layer
		"z_layer":[comma seperated array(float)], <--- this is linear vector layer
		"x_layer":[comma seperated array(float)], <--- this is variable layer for activation function
		"a_layer":[comma seperated array(float)], <--- this is the activation function result layer
		"vtw_layer":[comma seperated array(float)], <--- this is used for the weight in the Adam and Nadam velocity layer
		"mtw_layer":[comma seperated array(float)], <--- this is used for the weight in the Adam and Nadam momentum layer
		"vtb_layer":[comma seperated array(float)], <--- this is used for the bias in the Adam and Nadam velocity layer
		"mtb_layer":[comma seperated array(float)], <--- this is used for the bias in the Adam and Nadam momentum layer
		"gE_layer":[comma seperated array(float)], <--- this is using for the gradient descent layer 
		"layer_shape":[comma seperated array(int)], <--- this is the layer shape for each layer (first is input and last is output)
		"normal_layer":[comma seperated array(str)], <--- this is the normalization function for batch layer
		"active_layer":[comma seperated array(str)], <--- this is the activation function layer
		"learning_rate":[(float)], <--- this is learning rate
		"gradient_cliiping":[(float)], <--- this is gradient norm clipping 0 is recommended
		"drop_out_rate":[(float)], <--- this is dropout rate (v1.0.0) is not working
		"learning_optimization":[(str)], <--- this is learning optimization function 
		"optimization_reset":[(int)], <--- this is reset frequency for the optimization per learning
		"loss_function":[(str)] <--- this is loss(cost) function
	}
}
}]
```
* environment rule base file
For generalizing the reinforcement of machine learning in different environments, 
I made the rule that follows below
```json
{
   ///the sequence matter! the order of episodes is following the order of writing.
    "episode_xxxx":[{  <--- this episode should be in front of the header, the first episode 7 words are important others are just for using distinguish.
        "state_setting" : { <--- the state_setting means the observed episode's environment state. The size of the array must as the same as the input layer size of the neural network.
            "ini":[comma seperated array(float)]
        },
        "reward_setting": { <--- the reward setting is the setting for when a machine reach some specific state and gets a reward
            "state":[comma separated array(float)]] <--- the state is specific state for when gets reward. The size of the array must as the same as the input layer size of the neural network.
          ... <-- you can set multiple rewards.
        }
    } ],
  "episode_yyyy":[{... same structure but you can give specific rule for it} ],
    "root":[{ <--- the root is the basic rule for all episodes should follow, but if the setting were already written in each episode setting, the episode follows its own rule. In other words, if the episode has some empty setting, it follows the root setting.
        "state_setting" : { <--- this is the as same as above
            "lbd":[comma separated array(float)], <--- this is the lower bound for the state, the state of the machine can't be less or equal to the lower bound. If some elements of its state array, that elements of the state array which is outside of boundedness reset to the previous status.
As same as the explanation of the root, you can give different boundaries by writing in an episode state setting.
            "ubd":[comma separated array(float)], <--- this is the upper bound for the state, the state of the machine can't be greater or equal to the upper bound. If some elements of its state array, that elements of the state array which is outside of boundedness reset to the previous status.
As same as the explanation of the root, you can give different boundaries by writing in an episode state setting.
            "ini":[comma separated array(float)], <--- this is the initial state for each episode, if you set this in the root and didn't write in the episode, every time after termination of the episode its state is initialized the same state. If you want to give a different initial state, set it in the episode you want to have a different initial state.
        "ter":[comma separated array(float)] <--- this is the termination condition for the state when the episode is terminated but if not, it runs until the maximum iteration. it is not necessary and you can also set it separately in each episode.
        },
        "action_setting" : { <--- this is the action that can be played by a machine, the number of actions must be as same as the output layer size.
            "keyword1":[comma separated array(float)], <-- the keywords are just for distinction, the most important part is the array, the array should be the same size as the state that is given (input layer size). The action array change the state such as the [1,0,0,0] is change state [1,1,0,0] to [2,1,0,0].
            "keyword2":[comma separated array(float)],
            "keyword3":[comma separated array(float)],
             ....
        },
        "reward_setting": { <--- this is reward setting as same as above. If one of any reward settings in the episode is empty, it follows the root reward setting.
            "Termination":[(bool)], <--- this is a termination condition when the machine gets a reward, if it is not set, basic is false.
            "reward":[(float)] <--- this is the reward number for reward setting.
        }
    }]
}
```
