# Dependencies

The following describes the inter-dependencies among various files in the file system. Only the files which have some other file as one of its dependency are mentioned. Rest of the files have simple pythonic dependencies. 

## `utils`
* `utils/gym_torcs.py`
```
   * utils/snakeoil3_gym.py
   * utils/madras_datatypes.py
```
## `envs`
* `envs/gym_madras.py`
```
  * utils/snakeoil3_gym.py
  * utils/gym_torcs.py
  * controllers/pid.py  
```
## `example_controllers`

### `behavior_reflex`
* `example_controllers/behavior_reflex/DDPG/ddpg.py`
```
  * example_controllers/behavior_reflex/DDPG/critic_network.py
  * example_controllers/behavior_reflex/DDPG/actor_network.py
  * example_controllers/behavior_reflex/DDPG/ReplayBuffer.py
  * example_controllers/behavior_reflex/DDPG/OU.py
```
* `example_controllers/behavior_reflex/playGame_DDPG.py`
```
  * utils/snakeoil3_gym.py
  * utils/gym_torcs.py
  * example_controllers/behavior_reflex/configurations.py
  * example_controllers/behavior_reflex/DDPG/ddpg.py
```
* `example_controllers/behavior_reflex/multi_agent.py`
```
  * example_controllers/behavior_reflex/playGame_DDPG.py
```

### `pid`
* `example_controllers/pid/DDPG/ddpg.py`
```
  * utils/display_utils.py
  * example_controllers/pid/DDPG/critic_network.py
  * example_controllers/pid/DDPG/actor_network.py
  * example_controllers/pid/DDPG/ReplayBuffer.py
  * example_controllers/pid/DDPG/OU.py
```
* `example_controllers/pid/playGame_DDPG_pid.py`
```
  * utils/gym_madras.py
  * utils/madras_datatypes.py
  * utils/display_utils.py
  * example_controllers/pid/DDPG/ddpg.py
```
* `example_controllers/behavior_reflex/multi_agent.py`
```
  * example_controllers/pid/playGame_DDPG_pid.py
```