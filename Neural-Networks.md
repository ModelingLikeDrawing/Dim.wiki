# Neural Networks Configuration
At this level we can launch our scripts to stress test our system, but we have noticed that for the first use case ( 1 Room & N users ) we had some issues :
* When you have a large number of users who are drawing in room "X", the users in another room "Y", have to wait that the Neural Network finish the query of the room"X" to start recognition.
  

## Considered Options
When a user starts drawing :
1. * Launch a **certain number of Neural Network containers** and load balance between them ( round robin ).
2. * Launch for every room its **own Neural Network container**.

## Options detailed description

### Launch a **certain number of Neural Network containers** :

When a user enter a room, X  neural network containers are lunched ( x is a number that we can change as we want), and we load balance between them using a a round robin algorithm that we coded ourselves.

* Good, because it responded to the requests we wanted. Now 
* Bad, because it s not dynamic like we wanted in the first place. We have 3 working Neural Network containers even if we have one user who is drawing ( In this case only one could do the work). 

### Launch for every room its **own Neural Network container** :

When a user enter a room, a neural network container is launched. So at the end, every room has its own Neural Network.

* Good, because it responded to the requests we wanted and the containers are launched on demand.  

## Decision Outcome

Chosen option: "[Launch for every room its **own Neural Network container**]", because :
* It's better to launch containers when we need them.


# Things to adjust 

* We have to find a solution to stop the running containers when we don't use them.
