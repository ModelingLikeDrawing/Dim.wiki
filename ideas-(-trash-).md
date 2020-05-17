## check all messages on RabbitMQ 
### To be sure that we have the exact number on different queues and to know when the test is done ( capture = analyse < the inference takes more time that the NN> ) 

## we added Record 
### les temps d'envoie:  navigateur -> NN -> inference -> nafigateur 

## Premier diagrame ( Le phénomene de plateau)

## Containers CPU and MEM stats  ( pour voir qui utilise le plus de ressources )

# Passage sur AWS
## Automatisation du lancement des machines sur aws 
### Avec une commande
1. on cree la machine 
2. on upload les docker images depuis ecr 
3. on lance l'application ( docker-compose up )
4. on launch nos tests ( selenium )
5. on extrait notre data 
6. une fois le test est terminé on upload le tout sur s3 
7. on terminate la machine

## Interpretation de la data 
### phenomene de plateau ( l'inference repete la meme chose en boucle)
### temps de reponse ( dt-NN , DT-INF)
### consomation de resource ( NN / INF / Naviagateur )

## Passage en cas reel 
### separer server / client 
### une grande machine pour le server et des micro machine pour les clients 
 



 
 