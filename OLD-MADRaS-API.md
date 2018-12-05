Currently we still support the old API of MADRaS at the branch [Version1](https://github.com/madras-simulator/MADRaS/tree/Version1).
# Examples using the old API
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