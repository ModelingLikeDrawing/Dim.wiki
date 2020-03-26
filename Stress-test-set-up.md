# Stress tests

Stress testing our application, which is running locally on our computer using "docker-compose" technology, in order to determine the robustness, availability and observe it's behavior.
* Will our application behave exactly how we expected ? 
* How to insure the monitoring part ?
* Collect the metrics. 

# Use case
* How long does it take to set up ?
* What environment is needed to run these Use cases ? 

## 1 Room N users
**N** users join **one** room  and each one of them starts drawing shapes.

## N Room N users
**N** users create and join the room and start drawing.

## Results
* The scripts to insure the stress tests are written in JavaScript. 
* It took one week for the scripts to be operational.

## Positive consequences
* Both of the stress tests work perfectly. 
//ici faut mettre du code peut-etre

## Negative consequences
### Latency issues:
* when the traffic is too high, the system takes too long to respond or even crash. 
### No load balancing:
* Only one neural network is working for each model.
