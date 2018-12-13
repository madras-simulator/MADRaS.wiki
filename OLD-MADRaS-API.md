Currently we still support the old API of MADRaS at the branch [Version1](https://github.com/madras-simulator/MADRaS/tree/Version1).

## Install MADRaS by following these [instructions](https://github.com/madras-simulator/MADRaS/tree/Version1#installation-prerequisities).

# Simulator Configuration
## Before running an experiment make sure that TORCS is configured with the desired settings. 
### STEPS: 
1. Open a new terminal window and run `torcs`.
2. Select `Race` -> `Quick Race` -> `Configure Race`.

_This opens the torcs quick race config window._

NOTE:(After each tab press `accept` to save the settings)
   * Select the desired track
   * Select Driver (NOTE: Any number of drivers can be selected but you must select `scr-server<X>` as it is where the agents connect to the simulator. Select as many `scr-server<X>` as many trainable agents are required. The final selected roster will be shown in the selected table)
   * Finally select the number of laps.
 
_When you are satisfied with the final selection close `torcs`._ 
# Running Experiments 
The examples are currently located in the [example_controllers](https://github.com/madras-simulator/MADRaS/tree/Version1/example_controllers) folder. 
### Behavior Reflex
```terminal
foo@bar~$ python3 -m MADRaS.example_controllers.behavior_reflex.playGame_DDPG 3001 #for single agent training
foo@bar~$ python3 -m MADRaS.example_controllers.behavior_reflex.multi_agent #for multi agent training
```
### PID
```terminal
foo@bar~$ python3 -m MADRaS.example_controllers.pid.playGame_DDPG_pid 3001 #for single agent training
foo@bar~$ python3 -m MADRaS.example_controllers.pid.multi_agent #for multi agent training
``` 
## NOTE:
For multiple agents training in the [multi_agent.py](https://github.com/madras-simulator/MADRaS/blob/54a531a043133dc3c7f5aaa53db5e8f05213d59e/example_controllers/behavior_reflex/multi_agent.py#L12-L14) file set up the number of agents by changing `num_workers` variable.