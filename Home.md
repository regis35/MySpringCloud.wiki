# Test des lib Spring Cloud

## Mise en place de l'environnement

Ajouter les lignes suivantes dans le hosts :

`127.0.0.1	localhost
127.0.0.1 	eureka1
127.0.0.1	eureka2`

## Service de registation (Eureka)

Registry n°1 -> [http://eureka1:8761](http://eureka1:8761)

Registry n°2 -> [http://eureka1:8762](http://eureka1:8762)

## Service A

Service A (instance n°1) -> [http://localhost:8081/info](http://localhost:8081/info)

Service A (instance n°2) -> [http://localhost:8082/info](http://localhost:8082/info)

Service A (instance n°3) -> [http://localhost:8083/info](http://localhost:8083/info)


## Service B

Service B -> [http://localhost:8100/info](http://localhost:8100/info)

Expose les resources : 
* [http://localhost:8100/servicesA](http://localhost:8100/servicesA) -> donne la liste de toutes les instances de service A
* [http://localhost:8100/serviceA](http://localhost:8100/serviceA) -> appel le service A (loadBalancing)

* [http://localhost:8100/myVar](http://localhost:8100/myVar) -> affiche la variable myVarInGit qui est contenu dans gitHub


## Service Config

Récupérer pour le service B la variable `myVarInGit` contenu dans le repo de gitHub : [MySpringCloud](https://github.com/regis35/MySpringCloud)

* [http://localhost:8888/ServiceB/default](http://localhost:8888/ServiceB/default) pointe sur le fichier [ServiceB.properties](https://github.com/regis35/MySpringCloud/blob/master/ServiceB.properties)
* [http://localhost:8888/ServiceB/test](http://localhost:8888/ServiceB/test) pointe sur le fichier [ServiceB-test.properties](https://github.com/regis35/MySpringCloud/blob/master/ServiceB-test.properties)

## Service Gateway

La gateway expose les uri suivantes : 
* [http://localhost/servicea/info](http://localhost/servicea/info)
* [http://eureka1](http://eureka1:8761)
* [http://eureka2](http://eureka2:8762)



![test](https://github.com/regis35/MySpringCloud/blob/master/MyMicroservicesPlatform/wiki/1-freepik.jpg)


