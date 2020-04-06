# Load balancing
At this level we can launch our scripts to stress test our system, but we have noticed that for the first use case ( 1 Room & N users ) we had some issues :
* When you have a large number of users who are drawing in room "X", the users in another room "Y", have to wait that the NN finish the query of the room"X" to start recognition.
  

## Considered Options
When a user starts drawing :
1. * Launch a **certain number of Neural Network containers** and load balance between them ( round robin ).
2. * Launch for every room its **own Neural Network container**.

## Decision Outcome

Chosen option: "[option 2]", because [justification. e.g., only option, which meets k.o. criterion decision driver | which resolves force force | … | comes out best (see below)].

## Options detailed description

### Launch a **certain number of Neural Network containers** :

[example | description | pointer to more information | …] 

* Good, because [argument a]
* Good, because [argument b]
* Bad, because [argument c]
* … <!-- numbers of pros and cons can vary -->

### Positive Consequences

* [e.g., improvement of quality attribute satisfaction, follow-up decisions required, …]
* …

### Negative Consequences 

* [e.g., compromising quality attribute, follow-up decisions required, …]
* …

### [option 1]

[example | description | pointer to more information | …] 

* Good, because [argument a]
* Good, because [argument b]
* Bad, because [argument c]
* … <!-- numbers of pros and cons can vary -->

### Positive Consequences

* [e.g., improvement of quality attribute satisfaction, follow-up decisions required, …]
* …

### Negative Consequences 

* [e.g., compromising quality attribute, follow-up decisions required, …]
* …

## Links <!-- optional -->

* [Link type] [Link to ADR] <!-- example: Refined by [ADR-0005](0005-example.md) -->
* … <!-- numbers of links can vary -->
