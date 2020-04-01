# What we have done so far : 
* Generate a meaningful sequence of messages
* run N users in one room
* run N users in M rooms (N user in each room)
# Pending Tasks
* Rabbit metrics(Maybe we will drop this idea because it does not help in our case of study)
* Manual statistics:
  * Neural Networks : Shape  sent in capture => Shape rendering
  * Inference : Shape sent in analyze => Infering done ( We could track it since we are using a meaningful sequence of messages)
* User parallelism ! Important needs solution asap 
* Scalability : 
  * Neural Networks : 2 options 
    * Simply manually start X Neural Network from the orchestrator( python docker run ) ( Maybe rabbit queue won't cause us any problem)
    * HAProxy
  * Inference : docker-compose scalability Scale(N) hoping rabbitmq queue won't cause any problem 
# Update
* Starting two or more Neural Networks connected to the same queue result in multiple NN resolution .
  (Let's see is we can configure the rbmq queue to have many consumers ) 
  

