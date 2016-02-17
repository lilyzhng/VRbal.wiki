Proposal# 
**Type of work**: Virtual Reality
**Hardware required**: Odroid, Emmc Module, USB Wifi Dongle, Battery Pack, Oculus Rift Kit, Headset.
**Summary**: We are currently working on a Virtual Reality Installation, which will enable the User to play the Virtual Reality game with voice command. Additionally, our group is also planning to mount the oculus rift to the single board processor, odroid, which will enable the game experience to be wireless.
**System Architecture**:
![](https://cloud.githubusercontent.com/assets/10191088/13126873/61e65cb8-d59a-11e5-816f-e0ecbb6307be.PNG)

The Three Main Features

speech recognition
-open source resources: CMU Sphinx
![](https://cloud.githubusercontent.com/assets/10191088/13126892/8049e95e-d59a-11e5-8c4e-e359ac28a3bb.PNG)
Use the voice command to start the game, and have conversation with other avatars in game.
Through research, we found that when the player used several keys the same time to trigger the decisive strike, it could be interesting to trigger the skill by voice command.
![](https://cloud.githubusercontent.com/assets/10191088/13126911/9a47afe4-d59a-11e5-814e-0ef85888eb00.PNG)

Networked multiplayer mode
https://cloud.githubusercontent.com/assets/10191088/13126933/b343ed82-d59a-11e5-9c48-150ae0d292d5.PNG

Real-time networking is a deep engineering discipline. Layered network architectures aim to simplify and shield you from brutally arcane details

https://cloud.githubusercontent.com/assets/10191088/13126943/c72f9f94-d59a-11e5-804f-4d84db115848.PNG

The Unity Networking System
Network Identity
Provides the unique asset ID and other unique parameters, so that the objects can be clearly identified.

Network Behavior
NetworkBehaviours are special scripts that work with objects with the NetworkIdentity component. These scripts are able to perform HLAPI functions such as Commands, ClientRPCs, SyncEvents and SyncVars.

Network Transform
Synchronize the movement and physics of the objects.

Network Manager
The place to put everything together



Embedded Systems 
Embedded the Oculus Rift with the single board processor(eg. odroid)
Challenge 1: The graphics card issue
Challenge 2: The Battery issue
Challenge 3: The Oculus Rift SDK Issue

http://s2016.siggraph.org/real-time-live-submissions